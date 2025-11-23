# Build Instructions for durabletask-java

## Overview

This document provides step-by-step instructions for building durabletask-java with trace context propagation changes.

## Prerequisites

- Java 11 (required for build)
- Gradle 7.x or later (wrapper included)
- SDKMAN (recommended for Java version management)

## Build Steps

### 1. Navigate to the Repository

```bash
cd /Users/kaspernissen/dash0/dapr/newnewclone/durabletask-java
```

### 2. Verify Changes

Check that the trace context extraction changes are present:

```bash
git status
```

Expected modified files:
- `client/build.gradle`
- `client/src/main/java/io/dapr/durabletask/DurableTaskGrpcWorker.java`

### 3. Set Java Version

The build requires Java 11. If you have multiple Java versions:

#### Using SDKMAN (Recommended)

```bash
# Install Java 11 if not present
sdk install java 11.0.27-tem

# Use Java 11
sdk use java 11.0.27-tem

# Verify
java -version
```

Expected output:
```
openjdk version "11.0.27" 2024-10-15
OpenJDK Runtime Environment Temurin-11.0.27+9 (build 11.0.27+9)
OpenJDK 64-Bit Server VM Temurin-11.0.27+9 (build 11.0.27+9, mixed mode)
```

#### Manually Setting JAVA_HOME

```bash
export JAVA_HOME=~/.sdkman/candidates/java/11.0.27-tem
export PATH=$JAVA_HOME/bin:$PATH
java -version
```

### 4. Build the Project

```bash
# Build without tests (faster)
./gradlew build -x test

# Or build with tests
./gradlew build
```

### 5. Publish to Maven Local

This makes the library available for other local projects (like pizza-store):

```bash
./gradlew publishToMavenLocal -x test
```

Expected output:
```
BUILD SUCCESSFUL in 15s
```

This publishes:
- Group: `io.dapr`
- Artifact: `durabletask-client`
- Version: `1.5.13-SNAPSHOT`

### 6. Verify Installation

Check that the artifact was published to Maven local:

```bash
ls -la ~/.m2/repository/io/dapr/durabletask-client/1.5.13-SNAPSHOT/
```

Expected files:
```
durabletask-client-1.5.13-SNAPSHOT.jar
durabletask-client-1.5.13-SNAPSHOT.pom
durabletask-client-1.5.13-SNAPSHOT-sources.jar
durabletask-client-1.5.13-SNAPSHOT-javadoc.jar
```

## Building from Scratch

If you want a completely clean build:

```bash
# Clean all build artifacts
./gradlew clean

# Build and publish
./gradlew clean build publishToMavenLocal -x test
```

## Changes Summary

The build includes:

1. **New Dependencies** (`client/build.gradle`):
   - `io.opentelemetry:opentelemetry-context:1.32.0`
   - `io.opentelemetry:opentelemetry-api:1.32.0`

2. **New Method** (`DurableTaskGrpcWorker.java`):
   - `extractTraceContext()` - Extracts W3C Trace Context from protobuf

3. **Modified Method** (`DurableTaskGrpcWorker.java`):
   - Activity execution now uses `makeCurrent()` with try-with-resources

## Using in Applications

### Maven Projects

Update your `pom.xml`:

```xml
<dependency>
    <groupId>io.dapr</groupId>
    <artifactId>durabletask-client</artifactId>
    <version>1.5.13-SNAPSHOT</version>
</dependency>
```

### Gradle Projects

Update your `build.gradle`:

```gradle
dependencies {
    implementation 'io.dapr:durabletask-client:1.5.13-SNAPSHOT'
}
```

## Troubleshooting

### Error: "Java version 25 is not supported"

You need Java 11. Follow the "Set Java Version" steps above.

### Error: "Could not find OpenTelemetry dependencies"

The OpenTelemetry artifacts should be available in Maven Central. Check your internet connection or Maven settings.

### Error: "BUILD FAILED" with compilation errors

Make sure all changes are present:

```bash
grep -n "extractTraceContext" client/src/main/java/io/dapr/durabletask/DurableTaskGrpcWorker.java
```

Expected output should show the method starting around line 332.

### Gradle Daemon Issues

If you encounter Gradle daemon issues:

```bash
./gradlew --stop
./gradlew clean build publishToMavenLocal -x test
```

## Build Environment Variables

For the complete build process, use:

```bash
cd /Users/kaspernissen/dash0/dapr/newnewclone/durabletask-java
export JAVA_HOME=~/.sdkman/candidates/java/11.0.27-tem
export PATH=$JAVA_HOME/bin:$PATH
./gradlew clean build publishToMavenLocal -x test
```

## Build Output Details

### Successful Build

```
> Task :client:compileJava
> Task :client:processResources
> Task :client:classes
> Task :client:jar
> Task :client:sourcesJar
> Task :client:javadocJar
> Task :client:generatePomFileForMavenJavaPublication
> Task :client:publishMavenJavaPublicationToMavenLocal

BUILD SUCCESSFUL in 15s
12 actionable tasks: 12 executed
```

### Generated Artifacts

The build generates:
- `client/build/libs/durabletask-client-1.5.13-SNAPSHOT.jar` - Main JAR
- `client/build/libs/durabletask-client-1.5.13-SNAPSHOT-sources.jar` - Source JAR
- `client/build/libs/durabletask-client-1.5.13-SNAPSHOT-javadoc.jar` - Javadoc JAR

## Testing the Build

To test that the build works correctly:

```bash
# Run unit tests
./gradlew test

# Run integration tests
./gradlew integrationTest
```

Note: Integration tests require external dependencies (workflow backend).

## Next Steps

After building durabletask-java:

1. Build your application (e.g., pizza-store) that uses durabletask-java
2. Deploy with OpenTelemetry Java agent for auto-instrumentation
3. Verify trace context propagation in logs and traces

## Version Information

- Version: `1.5.13-SNAPSHOT`
- Java compatibility: Java 11+
- OpenTelemetry version: `1.32.0`
- gRPC version: `1.69.0`

## Related Documentation

- `TRACE_CONTEXT_PROPAGATION.md` - Technical details of the implementation
- durabletask-go `TRACE_CONTEXT_PROPAGATION.md` - Backend-side implementation
- Dapr `WORKFLOW_ACTIVITY_TRACING.md` - How Dapr integrates with durabletask-java

## Publishing to Remote Repository

If you want to publish to a remote Maven repository (for team use):

### Configure Repository

Edit `client/build.gradle`:

```gradle
publishing {
    repositories {
        maven {
            name = 'GitHubPackages'
            url = uri("https://maven.pkg.github.com/YOUR_USERNAME/durabletask-java")
            credentials {
                username = project.findProperty("gpr.user") ?: System.getenv("GITHUB_USERNAME")
                password = project.findProperty("gpr.token") ?: System.getenv("GITHUB_TOKEN")
            }
        }
    }
}
```

### Publish

```bash
./gradlew publish
```

## Build Performance

Typical build times:
- Clean build: ~20-30 seconds
- Incremental build: ~5-10 seconds
- With tests: +10-15 seconds

To speed up builds, use:
- `./gradlew build -x test` - Skip tests
- `./gradlew build --parallel` - Parallel execution
- Increase Gradle heap: `export GRADLE_OPTS="-Xmx2g"`
