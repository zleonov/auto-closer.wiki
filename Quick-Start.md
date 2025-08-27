# Quick Start

Get started with AutoCloser in just a few minutes.

## Installation

### Maven

Add the following dependency to your `pom.xml`:

```xml
<dependency>
    <groupId>software.leonov.io</groupId>
    <artifactId>auto-closer</artifactId>
    <version>1.0.0</version>
</dependency>
```

### Gradle

Add the following to your `build.gradle`:

```gradle
implementation 'software.leonov.io:auto-closer:1.0.0'
```

### Direct JAR

Download the latest JAR from the [releases page](https://github.com/zleonov/auto-closer/releases) and add it to your classpath.

## Requirements

- Java 8 or later
- No external dependencies

## Basic Usage

### Try-with-resources Pattern

The most common usage pattern with AutoCloser:

```java
import software.leonov.io.AutoCloser;

try (final AutoCloser closer = new AutoCloser()) {
    final FileInputStream input = closer.register(new FileInputStream("input.txt"));
    final FileOutputStream output = closer.register(new FileOutputStream("output.txt"));
    final BufferedReader reader = closer.register(new BufferedReader(new InputStreamReader(input)));
    
    // Use your resources...
    String line;
    while ((line = reader.readLine()) != null) {
        // Process line...
    }
} // All resources automatically closed in reverse order
```

### Manual Resource Management

For more control over when resources are closed:

```java
final AutoCloser closer = new AutoCloser();
try {
    final Socket socket = closer.register(new Socket("localhost", 8080));
    final PrintWriter out = closer.register(new PrintWriter(socket.getOutputStream()));
    final BufferedReader in = closer.register(new BufferedReader(new InputStreamReader(socket.getInputStream())));
    
    // Use resources...
    out.println("Hello, Server!");
    final String response = in.readLine();
    
} finally {
    closer.close(); // Manually close all resources
}
```

### Exception Handling with Rethrow

Preserve original exceptions while ensuring resources are closed:

```java
final AutoCloser closer = new AutoCloser();
try {
    final FileInputStream input = closer.register(new FileInputStream("data.txt"));
    final ObjectInputStream ois = closer.register(new ObjectInputStream(input));
    
    // Work that might throw exceptions...
    final MyObject obj = (MyObject) ois.readObject();
    if (obj == null) {
        throw new IllegalStateException("Object is null");
    }
    
} catch (final Exception e) {
    throw closer.rethrow(e); // Preserves original exception, suppresses close exceptions
} finally {
    closer.close();
}
```

### Utility Methods for Quiet Closing

Use `AutoCloseables` for individual resource closing:

```java
import software.leonov.io.AutoCloseables;

// Close with custom exception handling
final FileInputStream stream = new FileInputStream("file.txt");
AutoCloseables.closeQuietly(stream, throwable -> {
    logger.warn("Failed to close stream", throwable);
});

// Close and add exception to existing throwable
Exception primaryException = new RuntimeException("Main error");
AutoCloseables.closeQuietly(someResource, primaryException);
```

## Key Concepts

### LIFO Closing Order

Resources are closed in **reverse order** of registration (Last In, First Out):

```java
try (final AutoCloser closer = new AutoCloser()) {
    final Resource first = closer.register(new Resource("first"));    // Closed 3rd
    final Resource second = closer.register(new Resource("second"));  // Closed 2nd  
    final Resource third = closer.register(new Resource("third"));    // Closed 1st
}
```

### Lifecycle Management

Once an AutoCloser is closed, it cannot register new resources:

```java
final AutoCloser closer = new AutoCloser();
closer.register(new FileInputStream("file.txt"));
closer.close();

// This will throw IllegalStateException
closer.register(new FileOutputStream("out.txt")); // ❌ Throws exception
```

### Null Safety

Registering `null` resources is safe and has no effect:

```java
final AutoCloser closer = new AutoCloser();
final Resource resource = null;
final Resource result = closer.register(resource); // Returns null, no effect
```

## Next Steps

- **[API Examples](API-Examples)** - See comprehensive usage examples and advanced patterns
- **[FAQ](FAQ)** - Find answers to common questions and troubleshooting tips
- **[GitHub Repository](https://github.com/zleonov/auto-closer)** - View source code and contribute