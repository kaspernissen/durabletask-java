# Trace Context Propagation for Workflow Activities

## Overview

This document describes the changes made to durabletask-java to enable trace context propagation from Dapr consumer spans to Java workflow activity execution, allowing HTTP client spans to appear in distributed traces.

## Problem Statement

The durabletask-go backend was extracting trace context from Dapr's consumer spans and embedding it in the `ActivityRequest` protobuf, but the Java client was not:

1. Extracting the trace context from the protobuf
2. Making the trace context current during activity execution
3. This meant HTTP calls made by activities were not instrumented with the correct parent span

## Solution

Extract the W3C Trace Context from `ActivityRequest.ParentTraceContext` and make it current during activity execution using try-with-resources scope management.

## Changes Made

### File: `client/build.gradle`

#### Added OpenTelemetry Dependencies

Added OTel API dependencies (lines 38-41) for trace context parsing and propagation:

```gradle
// OpenTelemetry Context API for thread pool context propagation
implementation "io.opentelemetry:opentelemetry-context:1.32.0"
implementation "io.opentelemetry:opentelemetry-api:1.32.0"
implementation "io.opentelemetry:opentelemetry-context:1.32.0"
```

**Key Changes:**
- Changed from `compileOnly` to `implementation` for runtime availability
- Added `opentelemetry-api` for W3CTraceContextPropagator

### File: `client/src/main/java/io/dapr/durabletask/DurableTaskGrpcWorker.java`

#### 1. Added Required Imports

Added OpenTelemetry imports (lines 7-13):

```java
import io.opentelemetry.context.Context;
import io.opentelemetry.api.trace.Span;
import io.opentelemetry.api.trace.SpanContext;
import io.opentelemetry.api.trace.TraceFlags;
import io.opentelemetry.api.trace.TraceState;
import io.opentelemetry.api.trace.propagation.W3CTraceContextPropagator;
import io.opentelemetry.context.propagation.TextMapGetter;
```

Added Map imports (lines 23-25):

```java
import java.util.*;
import java.util.Map;
import java.util.HashMap;
```

#### 2. Added Trace Context Extraction Method

Added `extractTraceContext()` method (lines 332-382) to parse W3C Trace Context from protobuf:

```java
private Context extractTraceContext(ActivityRequest activityRequest) {
    if (!activityRequest.hasParentTraceContext()) {
        logger.log(Level.FINE, "No parent trace context in activity request");
        return Context.current();
    }

    TraceContext traceContext = activityRequest.getParentTraceContext();
    String traceparent = traceContext.getTraceParent();

    if (traceparent == null || traceparent.isEmpty()) {
        logger.log(Level.FINE, "Empty traceparent in activity request");
        return Context.current();
    }

    logger.log(Level.INFO,
            String.format("Extracting trace context from ActivityRequest: traceparent=%s", traceparent));

    // Use W3CTraceContextPropagator to extract the trace context
    Map<String, String> carrier = new HashMap<>();
    carrier.put("traceparent", traceparent);
    if (traceContext.hasTraceState()) {
        carrier.put("tracestate", traceContext.getTraceState().getValue());
    }

    TextMapGetter<Map<String, String>> getter = new TextMapGetter<Map<String, String>>() {
        @Override
        public Iterable<String> keys(Map<String, String> carrier) {
            return carrier.keySet();
        }

        @Override
        public String get(Map<String, String> carrier, String key) {
            return carrier.get(key);
        }
    };

    Context extractedContext = W3CTraceContextPropagator.getInstance()
            .extract(Context.current(), carrier, getter);

    logger.log(Level.INFO,
            String.format("Extracted trace context: %s", extractedContext));

    return extractedContext;
}
```

**Key Points:**
- Uses standard `W3CTraceContextPropagator` for parsing
- Creates a carrier Map with traceparent and optional tracestate
- Uses TextMapGetter for extraction protocol
- Returns OpenTelemetry Context object

#### 3. Modified Activity Execution

Updated activity execution flow (lines 206-266) to make trace context current:

```java
// Extract trace context from the ActivityRequest and set it as current
Context traceContext = extractTraceContext(activityRequest);

// The workerPool is wrapped with Context.taskWrapping() so the trace context
// will be automatically propagated to the worker thread
this.workerPool.submit(() -> {
    // Make the extracted trace context current so the OTel Java agent can instrument HTTP calls
    try (io.opentelemetry.context.Scope scope = traceContext.makeCurrent()) {
        logger.log(Level.INFO,
                String.format("Executing activity: %s in worker thread with trace context: %s",
                    activityRequest.getName(),
                    Context.current()));
        String output = null;
        TaskFailureDetails failureDetails = null;
        try {
            // Execute the activity - HTTP calls will now be instrumented with the correct trace context
            output = taskActivityExecutor.execute(
                    activityRequest.getName(),
                    activityRequest.getInput().getValue(),
                    activityRequest.getTaskExecutionId(),
                    activityRequest.getTaskId());
        } catch (Throwable e) {
            // ... error handling
        }
        // ... response handling
    } // end try-with-resources scope
});
```

**Key Points:**
- Extract trace context BEFORE submitting to worker pool
- Use try-with-resources with `makeCurrent()` to set context scope
- Context is automatically restored when scope closes
- HTTP calls made during `taskActivityExecutor.execute()` are now instrumented

## Architecture

```
Java Client
  └─ Receives ActivityRequest from GetWorkItems stream
       └─ extractTraceContext(activityRequest)
            └─ Get traceparent from ActivityRequest.ParentTraceContext
                 └─ W3CTraceContextPropagator.extract()
                      └─ Returns OpenTelemetry Context
                           └─ traceContext.makeCurrent() in try-with-resources
                                └─ Execute activity
                                     └─ HTTP calls instrumented by OTel Java agent
```

## Why This Approach Works

1. **W3C Trace Context Propagation**: Uses the standard W3CTraceContextPropagator which correctly parses the traceparent header format: `00-{traceId}-{spanId}-{traceFlags}`

2. **Scope Management**: The try-with-resources pattern ensures the trace context is:
   - Made current before activity execution
   - Automatically restored after activity execution
   - Thread-safe and exception-safe

3. **OTel Java Agent Integration**: When trace context is current, the OpenTelemetry Java agent automatically:
   - Instruments HTTP client calls (OkHttp, Apache HttpClient, etc.)
   - Creates child spans with correct parent relationship
   - Propagates trace context to downstream services

4. **Context.taskWrapping()**: The worker pool is wrapped with `Context.taskWrapping()` (line 139) which ensures the context is propagated across thread boundaries.

## Testing

To verify trace context extraction is working:

```bash
kubectl logs -l app=pizza-store-service -c pizza-store-service | grep "Extracting trace context"
```

Expected output:
```
Extracting trace context from ActivityRequest: traceparent=00-c57c8abc4c298ffd0b9f28e3c7f61a66-b849bd4a0181444d-01
Extracted trace context: PropagatedSpan{ImmutableSpanContext{traceId=c57c8abc4c298ffd0b9f28e3c7f61a66, spanId=b849bd4a0181444d, traceFlags=01...}}
```

To verify HTTP client spans are appearing:

```bash
# Check Jaeger UI for HTTP spans under activity spans
# Example: http://localhost:16686/trace/{traceId}
```

Expected trace structure:
```
POST /order (HTTP server span)
  └─ activity||com.salaboy.pizza.store.workflow.PlaceOrderToKitchen (consumer span)
       └─ PUT /prepare (HTTP client span) ← This span now appears!
            └─ CallLocal/kitchen-service/prepare (Dapr span)
```

## Build Instructions

```bash
# Build with Java 11
cd client
export JAVA_HOME=~/.sdkman/candidates/java/11.0.27-tem
export PATH=$JAVA_HOME/bin:$PATH
./gradlew build publishToMavenLocal -x test
```

## Version

- Updated version: `1.5.13-SNAPSHOT`
- OpenTelemetry version: `1.32.0`

## Dependencies

The client now requires these runtime dependencies:
- `io.opentelemetry:opentelemetry-context:1.32.0`
- `io.opentelemetry:opentelemetry-api:1.32.0`

## Compatibility

- Requires durabletask-go with trace context injection
- Requires Dapr with workflow activity consumer span creation
- Requires OpenTelemetry Java agent for HTTP client instrumentation
- Java 11 or later

## References

- W3C Trace Context: https://www.w3.org/TR/trace-context/
- OpenTelemetry Java SDK: https://opentelemetry.io/docs/languages/java/
- OpenTelemetry Context Propagation: https://opentelemetry.io/docs/languages/java/instrumentation/#context-propagation
