# AutoCloser

A Java utility for managing multiple AutoCloseable resources with proper exception handling.

## Overview

AutoCloser simplifies resource management in Java by collecting multiple `AutoCloseable` resources and closing them all when the AutoCloser itself is closed. It handles exceptions properly using suppressed exception semantics and closes resources in reverse order (LIFO).

This library is the `AutoCloseable` analog to Guava's `Closer` class and eliminates the need for nested try-with-resources blocks.

## Key Features

- **LIFO Resource Closing**: Resources are closed in reverse order of registration (Last In, First Out)
- **Exception Handling**: Proper exception suppression when multiple resources throw during close
- **Lifecycle Management**: Prevents registration of new resources after closing
- **Try-with-resources Support**: Works seamlessly with try-with-resources statements
- **Thread-safe**: Safe for single-threaded use (not designed for concurrent access)
- **Rethrow Utility**: Preserves original exceptions while suppressing close exceptions

## Project Specifications

- **Language**: Java 8+
- **Dependencies**: None (pure Java)
- **Testing**: JUnit 5
- **Build System**: Maven
- **License**: Apache License 2.0

## Core Classes

### AutoCloser
The main utility class for collecting and managing AutoCloseable resources:
- Registers resources for automatic closing
- Closes resources in LIFO order
- Handles exceptions with proper suppression
- Supports try-with-resources pattern
- Includes rethrow utility for exception preservation

### AutoCloseables
Utility class providing static methods for quiet resource closing:
- Close with custom exception handling
- Close and add exceptions as suppressed to existing throwables

## Quick Example

```java
try (final AutoCloser closer = new AutoCloser()) {
    final FileInputStream input = closer.register(new FileInputStream("input.txt"));
    final FileOutputStream output = closer.register(new FileOutputStream("output.txt"));
    
    // Use resources...
} // All resources automatically closed in reverse order
```

## Documentation

- **[Quick Start](Quick-Start)** - Installation and basic usage examples
- **[API Examples](API-Examples)** - Comprehensive code examples and patterns
- **[FAQ](FAQ)** - Common questions and troubleshooting

## GitHub Repository

- **Source**: [https://github.com/zleonov/auto-closer](https://github.com/zleonov/auto-closer)
- **Issues**: [Report bugs and feature requests](https://github.com/zleonov/auto-closer/issues)
- **Releases**: [Download releases](https://github.com/zleonov/auto-closer/releases)