# Frequently Asked Questions

Common questions and answers about using AutoCloser.

## General Usage

### Q: What is the difference between AutoCloser and try-with-resources?

**A:** AutoCloser is designed for managing **multiple** resources that need to be closed together, while try-with-resources is best for individual resources. AutoCloser eliminates the need for nested try-with-resources blocks:

```java
// Without AutoCloser - nested try-with-resources
try (FileInputStream fis = new FileInputStream("input.txt")) {
    try (InputStreamReader isr = new InputStreamReader(fis)) {
        try (BufferedReader reader = new BufferedReader(isr)) {
            // Use reader...
        }
    }
}

// With AutoCloser - clean and simple
try (AutoCloser closer = new AutoCloser()) {
    FileInputStream fis = closer.register(new FileInputStream("input.txt"));
    InputStreamReader isr = closer.register(new InputStreamReader(fis));
    BufferedReader reader = closer.register(new BufferedReader(isr));
    // Use reader...
}
```

### Q: How does AutoCloser compare to Guava's Closer?

**A:** AutoCloser is the `AutoCloseable` analog to Guava's `Closer`. Key differences:

| Feature | AutoCloser | Guava Closer |
|---------|------------|--------------|
| Interface | `AutoCloseable` | `Closeable` only |
| Dependencies | None | Requires Guava |
| Try-with-resources | ✅ Native support | ❌ Not AutoCloseable |
| Exception handling | Suppressed exceptions | Suppressed exceptions |
| Lifecycle management | ✅ Prevents post-close registration | ❌ No lifecycle checks |

### Q: What happens if I register a null resource?

**A:** Registering `null` is safe and has no effect. The `register()` method returns `null` and no resource is added to the closer:

```java
AutoCloser closer = new AutoCloser();
InputStream stream = null;
InputStream result = closer.register(stream); // Returns null, no-op
```

### Q: Can I register the same resource multiple times?

**A:** Yes, but the resource will be closed multiple times. This is usually not what you want:

```java
AutoCloser closer = new AutoCloser();
FileInputStream stream = new FileInputStream("file.txt");
closer.register(stream);
closer.register(stream); // Same resource registered twice

closer.close(); // stream.close() called twice
```

Most `AutoCloseable` implementations handle multiple close calls gracefully, but it's better to register each resource only once.

## Exception Handling

### Q: What happens when multiple resources throw exceptions during closing?

**A:** AutoCloser uses Java's suppressed exception mechanism. The first exception encountered becomes the main exception, and subsequent exceptions are added as suppressed:

```java
// If three resources throw exceptions during close:
try {
    closer.close();
} catch (Exception e) {
    // e is the first exception encountered
    Throwable[] suppressed = e.getSuppressed();
    // suppressed contains the other exceptions
}
```

### Q: How does the rethrow method work?

**A:** The `rethrow()` method preserves the original exception type and adds any close exceptions as suppressed:

```java
AutoCloser closer = new AutoCloser();
try {
    // Some operation
    throw new RuntimeException("Original error");
} catch (Exception e) {
    throw closer.rethrow(e); // Returns RuntimeException with close exceptions suppressed
} finally {
    closer.close();
}
```

### Q: When should I use rethrow vs regular exception handling?

**A:** Use `rethrow()` when you want to preserve the original exception while ensuring resources are closed:

```java
// Use rethrow() when you want to preserve the original exception
catch (Exception e) {
    throw closer.rethrow(e); // Original exception preserved
} finally {
    closer.close();
}

// Use regular handling when close exceptions are more important
catch (Exception e) {
    closer.close(); // Close exceptions might replace original
    throw e;
}
```

## Resource Management

### Q: In what order are resources closed?

**A:** Resources are closed in **LIFO** (Last In, First Out) order - the reverse of registration order:

```java
AutoCloser closer = new AutoCloser();
Resource first = closer.register(new Resource("first"));   // Closed 3rd
Resource second = closer.register(new Resource("second")); // Closed 2nd  
Resource third = closer.register(new Resource("third"));   // Closed 1st
```

This ensures that dependent resources are closed in the correct order.

### Q: Can I register resources after closing?

**A:** No. Once an `AutoCloser` is closed, attempting to register new resources throws `IllegalStateException`:

```java
AutoCloser closer = new AutoCloser();
closer.close(); // AutoCloser is now closed

// This throws IllegalStateException
closer.register(new FileInputStream("file.txt")); // ❌ Exception!
```

### Q: Is AutoCloser thread-safe?

**A:** No, AutoCloser is **not** thread-safe. It's designed for single-threaded use within a single method or try block:

```java
// ❌ Don't do this - not thread-safe
AutoCloser closer = new AutoCloser();
ExecutorService executor = Executors.newFixedThreadPool(2);

executor.submit(() -> closer.register(new Resource())); // ❌ Race condition
executor.submit(() -> closer.register(new Resource())); // ❌ Race condition
```

If you need thread-safe resource management, use separate `AutoCloser` instances per thread.

## Performance and Best Practices

### Q: Is there any performance overhead?

**A:** AutoCloser has minimal performance overhead:
- Resource registration: O(1) - simple stack push
- Resource closing: O(n) - must close all registered resources
- Memory usage: Proportional to number of registered resources

For typical use cases, the overhead is negligible compared to the I/O operations you're likely performing.

### Q: What are the best practices for using AutoCloser?

**A:** Follow these best practices:

1. **Use try-with-resources when possible:**
   ```java
   try (AutoCloser closer = new AutoCloser()) {
       // Register and use resources
   } // Automatic cleanup
   ```

2. **Register resources immediately after creation:**
   ```java
   try (AutoCloser closer = new AutoCloser()) {
       FileInputStream fis = closer.register(new FileInputStream("file.txt")); // Immediate registration
       // Use fis...
   }
   ```

3. **Don't register resources that don't need closing:**
   ```java
   // ❌ Don't register things like ByteArrayInputStream that don't need closing
   ByteArrayInputStream bais = closer.register(new ByteArrayInputStream(data));
   
   // ✅ Only register resources that actually need cleanup
   FileInputStream fis = closer.register(new FileInputStream("file.txt"));
   ```

4. **Use rethrow for exception preservation:**
   ```java
   try {
       // Work...
   } catch (Exception e) {
       throw closer.rethrow(e); // Preserves original exception
   } finally {
       closer.close();
   }
   ```

### Q: Should I close resources manually if I'm using AutoCloser?

**A:** No, let AutoCloser handle the closing. Manual closing can lead to resources being closed twice:

```java
try (AutoCloser closer = new AutoCloser()) {
    FileInputStream fis = closer.register(new FileInputStream("file.txt"));
    
    // ❌ Don't do this - will be closed twice
    fis.close(); 
    
    // ✅ Let AutoCloser handle it automatically
} // AutoCloser closes fis here (second time)
```

## Integration Questions

### Q: Can I use AutoCloser with dependency injection frameworks?

**A:** Yes, but be careful about resource lifecycle. AutoCloser is best used for short-lived, method-scoped resources rather than application-scoped beans:

```java
@Service
public class FileProcessingService {
    
    public void processFile(String filename) {
        try (AutoCloser closer = new AutoCloser()) {
            FileInputStream fis = closer.register(new FileInputStream(filename));
            // Process file...
        } // Resources cleaned up automatically
    }
}
```

### Q: How does AutoCloser work with testing frameworks?

**A:** AutoCloser works well in tests. You can create mock resources for testing:

```java
@Test
void testResourceManagement() throws Exception {
    List<String> closeOrder = new ArrayList<>();
    
    try (AutoCloser closer = new AutoCloser()) {
        closer.register(mockResource("first", closeOrder));
        closer.register(mockResource("second", closeOrder));
    }
    
    assertEquals(Arrays.asList("second", "first"), closeOrder); // LIFO order
}

AutoCloseable mockResource(String name, List<String> closeOrder) {
    return () -> closeOrder.add(name);
}
```

### Q: Can I use AutoCloser with Java 9+ modules?

**A:** Yes, AutoCloser has no module dependencies. Add it to your module-info.java:

```java
module your.module {
    requires software.leonov.io;
    // or just use the classes directly if not modularized
}
```

## Troubleshooting

### Q: Why am I getting IllegalStateException when registering resources?

**A:** This happens when trying to register resources after the AutoCloser has been closed:

```java
AutoCloser closer = new AutoCloser();
closer.close(); // AutoCloser is now closed

// This will throw IllegalStateException: "already closed"
closer.register(new FileInputStream("file.txt"));
```

**Solution:** Only register resources before calling `close()` or exiting the try-with-resources block.

### Q: My resources aren't being closed. What's wrong?

**A:** Common causes:

1. **Not calling close():**
   ```java
   AutoCloser closer = new AutoCloser();
   closer.register(someResource);
   // ❌ Forgot to call closer.close() or use try-with-resources
   ```

2. **Exception prevents reaching close():**
   ```java
   AutoCloser closer = new AutoCloser();
   try {
       closer.register(someResource);
       throw new RuntimeException(); // Exception thrown before close()
   } finally {
       closer.close(); // ✅ Always put close() in finally block
   }
   ```

3. **Using try-with-resources incorrectly:**
   ```java
   AutoCloser closer = new AutoCloser();
   try (SomeResource res = closer.register(new SomeResource())) {
       // ❌ AutoCloser itself is not in try-with-resources
   } // Only res is closed, not other registered resources
   ```

**Solution:** Always use AutoCloser in try-with-resources or ensure `close()` is called in a finally block.

### Q: I'm getting "resource leak" warnings from my IDE. How do I fix them?

**A:** IDEs sometimes can't detect that AutoCloser will close registered resources. You can:

1. **Use try-with-resources (recommended):**
   ```java
   try (AutoCloser closer = new AutoCloser()) {
       FileInputStream fis = closer.register(new FileInputStream("file.txt"));
       // IDE understands AutoCloser will be closed
   }
   ```

2. **Suppress the warning if you're sure the resource is managed:**
   ```java
   @SuppressWarnings("resource")
   FileInputStream fis = closer.register(new FileInputStream("file.txt"));
   ```

3. **Add comments for clarity:**
   ```java
   FileInputStream fis = closer.register(new FileInputStream("file.txt")); // Managed by AutoCloser
   ```