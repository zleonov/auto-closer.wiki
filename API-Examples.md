# API Examples

Comprehensive examples demonstrating all AutoCloser functionality.

## AutoCloser Class

### Basic Registration and Closing

```java
import software.leonov.io.AutoCloser;

// Register and automatically close resources
try (final AutoCloser closer = new AutoCloser()) {
    final FileInputStream input = closer.register(new FileInputStream("input.txt"));
    final FileOutputStream output = closer.register(new FileOutputStream("output.txt"));
    
    // Resources automatically closed in reverse order when exiting try block
}
```

### Manual Closing

```java
final AutoCloser closer = new AutoCloser();
final FileInputStream input = closer.register(new FileInputStream("data.txt"));
final FileOutputStream output = closer.register(new FileOutputStream("out.txt"));

// Manually close all registered resources
closer.close(); // Closes output first, then input
```

### Multiple Close Calls

```java
final AutoCloser closer = new AutoCloser();
closer.register(new FileInputStream("file.txt"));

closer.close(); // First close - resources are closed
closer.close(); // Second close - safe, no-op
```

### Null Resource Registration

```java
final AutoCloser closer = new AutoCloser();
final InputStream stream = null;

final InputStream result = closer.register(stream); // Returns null, no effect
// result is null, no resources added to closer
```

## Exception Handling Examples

### Single Resource Exception

```java
final AutoCloser closer = new AutoCloser();
closer.register(new MockCloseable(() -> {
    throw new IOException("Close failed");
}));

// Exception is propagated when closing
assertThrows(IOException.class, closer::close);
```

### Multiple Resource Exceptions

```java
final AutoCloser closer = new AutoCloser();

// Register resources that will throw exceptions when closed
closer.register(new MockCloseable(() -> {
    throw new IOException("First exception");
}));
closer.register(new MockCloseable(() -> {
    throw new RuntimeException("Second exception");  
}));
closer.register(new MockCloseable(() -> {
    throw new IllegalStateException("Third exception");
}));

try {
    closer.close();
} catch (Exception e) {
    // Main exception is the first one encountered (third resource, closed first)
    assertEquals("Third exception", e.getMessage());
    
    // Other exceptions are suppressed
    Throwable[] suppressed = e.getSuppressed();
    assertEquals(2, suppressed.length);
    assertEquals("Second exception", suppressed[0].getMessage());
    assertEquals("First exception", suppressed[1].getMessage());
}
```

## Rethrow Utility Examples

### Preserving Original Exceptions

```java
final AutoCloser closer = new AutoCloser();
closer.register(new MockCloseable(() -> {
    throw new IOException("Close exception");
}));

try {
    // Some operation that throws
    throw new RuntimeException("Original exception");
} catch (Exception e) {
    try {
        throw closer.rethrow(e); // Preserves original exception
    } finally {
        closer.close(); // Close exception becomes suppressed
    }
}
```

### Exception Type Preservation

```java
final AutoCloser closer = new AutoCloser();

// RuntimeException preserved as RuntimeException
final RuntimeException runtimeEx = new RuntimeException("Runtime error");
final RuntimeException rethrown1 = assertThrows(RuntimeException.class, () -> {
    throw closer.rethrow(runtimeEx);
});
assertSame(runtimeEx, rethrown1);

// Checked Exception preserved as Exception  
final Exception checkedException = new Exception("Checked error");
final Exception rethrown2 = assertThrows(Exception.class, () -> {
    throw closer.rethrow(checkedException);
});
assertSame(checkedException, rethrown2);

// Error preserved as Error
final Error error = new Error("System error");
final Error rethrown3 = assertThrows(Error.class, () -> {
    throw closer.rethrow(error);
});
assertSame(error, rethrown3);
```

### Custom Throwable Wrapping

```java
final AutoCloser closer = new AutoCloser();

// Custom Throwable wrapped in RuntimeException
final Throwable custom = new Throwable("Custom throwable");
final RuntimeException wrapped = assertThrows(RuntimeException.class, () -> {
    throw closer.rethrow(custom);
});
assertSame(custom, wrapped.getCause());
```

## Lifecycle Management Examples

### Post-Close Registration Prevention

```java
final AutoCloser closer = new AutoCloser();
final MockCloseable resource1 = new MockCloseable();

closer.register(resource1);
closer.close(); // AutoCloser is now closed

// Attempting to register after close throws exception
final IllegalStateException exception = assertThrows(IllegalStateException.class, () -> {
    closer.register(new MockCloseable());
});
assertEquals("already closed", exception.getMessage());
```

### Try-with-resources Lifecycle

```java
AutoCloser closer = new AutoCloser();

try (final AutoCloser c = closer) {
    c.register(new MockCloseable());
} // AutoCloser automatically closed here

// Registration after try-with-resources block fails
assertThrows(IllegalStateException.class, () -> {
    closer.register(new MockCloseable());
});
```

## LIFO Closing Order Examples

### Demonstrating Reverse Order

```java
final AutoCloser closer = new AutoCloser();
final List<Integer> closeOrder = new ArrayList<>();

// Register resources with tracking
final MockCloseable first = MockCloseable.onClose(() -> closeOrder.add(1));
final MockCloseable second = MockCloseable.onClose(() -> closeOrder.add(2));
final MockCloseable third = MockCloseable.onClose(() -> closeOrder.add(3));

closer.register(first);   // Will be closed last
closer.register(second);  // Will be closed second
closer.register(third);   // Will be closed first

closer.close();

// Verify LIFO order: [3, 2, 1]
assertEquals(Arrays.asList(3, 2, 1), closeOrder);
```

## AutoCloseables Utility Examples

### Quiet Close with Custom Handler

```java
import software.leonov.io.AutoCloseables;

final MockCloseable resource = MockCloseable.onClose(() -> {
    throw new IOException("Close failed");
});

// Custom exception handling
AutoCloseables.closeQuietly(resource, throwable -> {
    System.err.println("Close failed: " + throwable.getMessage());
    // Log to file, send alert, etc.
});
```

### Adding Suppressed Exceptions

```java
final RuntimeException primaryException = new RuntimeException("Main error");
final MockCloseable resource = MockCloseable.onClose(() -> {
    throw new IOException("Close error");
});

// Add close exception as suppressed to primary exception
AutoCloseables.closeQuietly(resource, primaryException);

// Verify suppressed exception was added
final Throwable[] suppressed = primaryException.getSuppressed();
assertEquals(1, suppressed.length);
assertEquals("Close error", suppressed[0].getMessage());
```

## Advanced Patterns

### Database Connection Management

```java
try (final AutoCloser closer = new AutoCloser()) {
    final Connection conn = closer.register(DriverManager.getConnection(url, user, pass));
    final PreparedStatement stmt = closer.register(conn.prepareStatement(sql));
    final ResultSet rs = closer.register(stmt.executeQuery());
    
    while (rs.next()) {
        // Process results...
    }
} // ResultSet, PreparedStatement, Connection closed in reverse order
```

### Network Resource Management

```java
try (final AutoCloser closer = new AutoCloser()) {
    final ServerSocket server = closer.register(new ServerSocket(8080));
    final Socket client = closer.register(server.accept());
    final PrintWriter out = closer.register(new PrintWriter(client.getOutputStream()));
    final BufferedReader in = closer.register(new BufferedReader(new InputStreamReader(client.getInputStream())));
    
    // Handle client communication...
} // All network resources properly closed
```

### File Processing Pipeline

```java
try (final AutoCloser closer = new AutoCloser()) {
    final FileInputStream fis = closer.register(new FileInputStream("input.zip"));
    final ZipInputStream zis = closer.register(new ZipInputStream(fis));
    final InputStreamReader isr = closer.register(new InputStreamReader(zis));
    final BufferedReader reader = closer.register(new BufferedReader(isr));
    
    final FileOutputStream fos = closer.register(new FileOutputStream("output.txt"));
    final PrintWriter writer = closer.register(new PrintWriter(fos));
    
    ZipEntry entry;
    while ((entry = zis.getNextEntry()) != null) {
        // Process each entry...
        String line;
        while ((line = reader.readLine()) != null) {
            writer.println(line.toUpperCase());
        }
    }
} // All streams closed in proper order
```

### Custom AutoCloseable Resources

```java
// Custom resource implementing AutoCloseable
class CustomResource implements AutoCloseable {
    private final String name;
    private boolean closed = false;
    
    public CustomResource(String name) {
        this.name = name;
    }
    
    public void doWork() {
        if (closed) throw new IllegalStateException("Resource is closed");
        System.out.println("Working with " + name);
    }
    
    @Override
    public void close() throws Exception {
        if (!closed) {
            System.out.println("Closing " + name);
            closed = true;
        }
    }
}

// Usage with AutoCloser
try (final AutoCloser closer = new AutoCloser()) {
    final CustomResource res1 = closer.register(new CustomResource("Resource1"));
    final CustomResource res2 = closer.register(new CustomResource("Resource2"));
    
    res1.doWork();
    res2.doWork();
} // Resources closed in reverse order: Resource2, then Resource1
```

## Testing Patterns

### Mock Resource for Testing

```java
// Helper class for testing (similar to what's used in AutoCloser tests)
public class MockCloseable implements AutoCloseable {
    private boolean closed = false;
    private final CheckedRunnable closeAction;
    
    private MockCloseable(CheckedRunnable closeAction) {
        this.closeAction = closeAction;
    }
    
    public static MockCloseable onClose(CheckedRunnable action) {
        return new MockCloseable(action);
    }
    
    public boolean isClosed() {
        return closed;
    }
    
    @Override
    public void close() throws Exception {
        closed = true;
        if (closeAction != null) {
            closeAction.run();
        }
    }
    
    @FunctionalInterface
    interface CheckedRunnable {
        void run() throws Exception;
    }
}

// Usage in tests
@Test
void testResourceClosing() throws Exception {
    final AutoCloser closer = new AutoCloser();
    final MockCloseable resource = MockCloseable.onClose(() -> {
        System.out.println("Resource closed");
    });
    
    closer.register(resource);
    closer.close();
    
    assertTrue(resource.isClosed());
}
```