# Java Features 1–25

## Java 1.0 (Jan, 1996), 1.1 (Feb, 1997)

### Key Ideas

- Object-oriented programming with **classes** and **interfaces**
- Automatic memory management (**Garbage Collection**)
- Exceptions and `try`/`catch`
- Basic multi-threading (`Thread`, `Runnable`)
- Inner classes and improved event model (Java 1.1)

### Example: Simple Class, Interface, and Exception Handling

```java
// Java 1-style Hello World with interface & implementation
interface Greeter {
    void greet(String name);
}

class ConsoleGreeter implements Greeter {
    @Override
    public void greet(String name) {
        System.out.println("Hello, " + name);
    }
}

public class HelloJava1 {
    public static void main(String[] args) {
        Greeter greeter = new ConsoleGreeter();
        try {
            greeter.greet("World");
        } catch (Exception e) {
            System.out.println("Something went wrong: " + e.getMessage());
        }
    }
}
```

### Example: Basic Thread (Java 1-era)

```java
public class BasicThreadExample {
    public static void main(String[] args) {
        Runnable task = new Runnable() {
            @Override
            public void run() {
                System.out.println("Running on: " + Thread.currentThread().getName());
            }
        };

        Thread t = new Thread(task);
        t.start();
    }
}
```

---

## Java 2 (1.2) (Dec, 1998)

### Key Features

- **Java Collections Framework**: `List`, `Set`, `Map`, `Collections` utility class
- New collection implementations: `ArrayList`, `HashMap`, `HashSet`, etc.

### Example: Using the Collections Framework

```java
import java.util.ArrayList;
import java.util.Collections;
import java.util.HashMap;
import java.util.List;
import java.util.Map;

public class Java12CollectionsExample {
    public static void main(String[] args) {
        List<String> names = new ArrayList<String>();
        names.add("Zara");
        names.add("Ali");
        names.add("Omar");

        Collections.sort(names);
        System.out.println("Sorted names: " + names);

        Map<String, Integer> ages = new HashMap<String, Integer>();
        ages.put("Zara", 25);
        ages.put("Ali", 30);

        System.out.println("Zara's age: " + ages.get("Zara"));
    }
}
```

---

## Java 3 (1.3)  (May, 2000)

Java 1.3 was mostly about performance (HotSpot as default VM), but it also added useful utility classes like `java.util.Timer`.

### Example: Using `Timer` and `TimerTask`

```java
import java.util.Timer;
import java.util.TimerTask;

public class Java13TimerExample {
    public static void main(String[] args) {
        Timer timer = new Timer("MyTimer");

        TimerTask task = new TimerTask() {
            @Override
            public void run() {
                System.out.println("Timer task executed on: " + Thread.currentThread().getName());
            }
        };

        // Schedule task after 1 second delay
        timer.schedule(task, 1000L);

        System.out.println("Task scheduled...");
    }
}
```

---

## Java 4 (1.4)  (Feb, 2002)

### Key Features

- `assert` keyword
- New IO (`java.nio`): buffers, channels
- Regular expressions (`java.util.regex`)
- Logging (`java.util.logging`)

### Example: Using `assert`

```java
public class Java14AssertExample {
    public static void main(String[] args) {
        int x = 5;
        assert x > 0 : "x must be positive";  // enable with: java -ea Java14AssertExample
        System.out.println("Assertion passed, x = " + x);
    }
}
```

### Example: Regex in Java 1.4

```java
import java.util.regex.Matcher;
import java.util.regex.Pattern;

public class Java14RegexExample {
    public static void main(String[] args) {
        String email = "user@example.com";
        Pattern pattern = Pattern.compile("^[\\w._%+-]+@[\\w.-]+\\.[A-Za-z]{2,6}$");
        Matcher matcher = pattern.matcher(email);

        if (matcher.matches()) {
            System.out.println("Valid email");
        } else {
            System.out.println("Invalid email");
        }
    }
}
```

### Example: Simple NIO File Read (1.4-style)

```java
import java.io.RandomAccessFile;
import java.nio.ByteBuffer;
import java.nio.channels.FileChannel;

public class Java14NioExample {
    public static void main(String[] args) throws Exception {
        RandomAccessFile file = new RandomAccessFile("data.txt", "r");
        FileChannel channel = file.getChannel();

        ByteBuffer buffer = ByteBuffer.allocate(48);
        int bytesRead = channel.read(buffer);
        while (bytesRead != -1) {
            buffer.flip();
            while (buffer.hasRemaining()) {
                System.out.print((char) buffer.get());
            }
            buffer.clear();
            bytesRead = channel.read(buffer);
        }
        file.close();
    }
}
```

---

## Java 5 (1.5) (Sep, 2004)

### Key Features

- **Generics** (`List<String>`)
- **Enhanced for-loop** (`for (String s : list)`)
- **Autoboxing/Unboxing** (`Integer i = 5;`)
- **Varargs** (`void log(String... msgs)`)
- **Enums**
- **Annotations** (`@Override`, custom annotations)
- Concurrency utilities (`java.util.concurrent`)

### Example: Generics, Enhanced For, Autoboxing, Varargs

```java
import java.util.ArrayList;
import java.util.List;

public class Java5GenericsExample {
    public static void main(String[] args) {
        // Generics + autoboxing
        List<Integer> numbers = new ArrayList<Integer>();
        numbers.add(1);   // autoboxing int -> Integer
        numbers.add(2);
        numbers.add(3);

        int sum = 0;
        for (int n : numbers) {  // enhanced for-loop
            sum += n;            // unboxing Integer -> int
        }

        log("Numbers: " + numbers, "Sum: " + sum);
    }

    // Varargs method
    static void log(String... messages) {
        for (String msg : messages) {
            System.out.println(msg);
        }
    }
}
```

### Example: Enums and Annotations

```java
enum Day {
    MONDAY, TUESDAY, WEDNESDAY, THURSDAY, FRIDAY, SATURDAY, SUNDAY
}

@interface Info {
    String author();
    String created();
}

public class Java5EnumAnnotationExample {

    @Info(author = "Rasn", created = "2025-11-15")
    public static void printDay(Day day) {
        System.out.println("Today is: " + day);
    }

    public static void main(String[] args) {
        printDay(Day.MONDAY);
    }
}
```

---

## Java 6  (Dec, 2014)

### Key Features

- **Scripting API** (`javax.script`) – run JavaScript (Rhino) or other script engines
- Improvements in Swing, Web Services, JAXB, etc.
- Compiler API, `NavigableMap`, `Deque` extensions

### Example: Scripting API (JavaScript via `ScriptEngineManager`)

```java
import javax.script.ScriptEngine;
import javax.script.ScriptEngineManager;

public class Java6ScriptingExample {
    public static void main(String[] args) throws Exception {
        ScriptEngineManager manager = new ScriptEngineManager();
        ScriptEngine engine = manager.getEngineByName("JavaScript");

        if (engine == null) {
            System.out.println("No JavaScript engine found in this JDK.");
            return;
        }

        engine.put("x", 10);
        engine.put("y", 20);
        Object result = engine.eval("x + y");
        System.out.println("Result from script: " + result);
    }
}
```

---

## Java 7  (Jul, 2011)

### Key Features

- **Try-with-resources** (`try (Resource r = ...) {}`)
- **Multi-catch** (`catch (IOException | SQLException e)`)
- **Diamond operator** (`new ArrayList<>()`)
- **Strings in `switch`**
- Numeric literals with underscores (`1_000_000`)
- NIO.2 (`java.nio.file` – `Files`, `Paths`)

### Example: Try-with-resources, Diamond Operator, Multi-catch

```java
import java.io.BufferedReader;
import java.io.FileReader;
import java.io.IOException;
import java.util.ArrayList;
import java.util.List;

public class Java7TryWithResourcesExample {
    public static void main(String[] args) {
        List<String> lines = new ArrayList<>(); // diamond operator

        try (BufferedReader reader = new BufferedReader(new FileReader("data.txt"))) {
            String line;
            while ((line = reader.readLine()) != null) {
                lines.add(line);
            }
        } catch (IOException e) { // multi-catch possible with more exceptions
            e.printStackTrace();
        }

        System.out.println("Lines: " + lines);
    }
}
```

### Example: Strings in `switch` and Underscore Literals

```java
public class Java7StringSwitchExample {
    public static void main(String[] args) {
        String role = "ADMIN";

        switch (role) {
            case "ADMIN":
                System.out.println("Has full access");
                break;
            case "USER":
                System.out.println("Has limited access");
                break;
            default:
                System.out.println("Unknown role");
        }

        int oneMillion = 1_000_000;
        System.out.println("One million = " + oneMillion);
    }
}
```

### Example: NIO.2 Files API

```java
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.nio.file.Paths;
import java.util.List;

public class Java7Nio2Example {
    public static void main(String[] args) throws IOException {
        Path path = Paths.get("data.txt");

        if (Files.exists(path)) {
            List<String> lines = Files.readAllLines(path);
            System.out.println("Read " + lines.size() + " lines");
        } else {
            Files.write(path, "Hello from Java 7 NIO.2".getBytes());
            System.out.println("File created and written");
        }
    }
}
```

---

## Java 8 (Mar, 2014)

Java 8 was a massive release and you can find a list of all features at the Oracle website. There are two main feature sets to highlight:

### 1. Lambdas.

Before Java 8, whenever you wanted to instantiate, for example, a new `Runnable`, you had to write an anonymous inner class like so:

```java
Runnable runnable = new Runnable() {
    @Override
    public void run() {
        System.out.println("Hello world !");
    }
};
```

With lambdas, the same code looks like this:

```java
Runnable runnable = () -> System.out.println("Hello world two!");
```

### 2. Method References.

Shorthand for lambdas.
Types:
- Static reference
- Instance reference
- Constructor reference

Example:

```java
List<String> list = Arrays.asList("a", "b", "c");
list.forEach(System.out::println);  // Method reference
```

### 3. Collections & Streams

In Java 8 you also got functional-style operations for collections, also known as the **Stream API**.

Example:

```java
List<String> list = Arrays.asList("franz", "ferdinand", "fiel", "vom", "pferd");
```

Pre-Java 8 you basically had to write `for`-loops to do something with that list.

With the Streams API, you can do the following:

```java
list.stream()
    .filter(name -> name.startsWith("f"))
    .map(String::toUpperCase)
    .sorted()
    .forEach(System.out::println);
```

### 4. Functional Interfaces
Any interface with only one abstract method (SAM).
Examples: `Runnable`, `Callable`, `Comparator`, plus new ones like `Function`, `Predicate`.

Example:

```java
@FunctionalInterface
interface Calculator {
    int calculate(int a, int b);
}

Calculator add = (a, b) -> a + b;
System.out.println(add.calculate(3, 5)); // 8
```

### 5. Default & Static Methods in Interfaces
Allows adding method implementations in interfaces.

Example:

```java
interface Vehicle {
    default void start() {
        System.out.println("Starting...");
    }
    static void info() {
        System.out.println("Vehicle info");
    }
}

class Car implements Vehicle {}
```

### 6. Optional<T> — Avoid NullPointerException
A container object to represent a value OR no value.

Example:

```java
Optional<String> name = Optional.ofNullable(null);
System.out.println(name.orElse("No name"));
```

### 7. New Date & Time API (java.time)
Immutable, safe, modern replacement for java.util.Date.

Example:

```java
LocalDate today = LocalDate.now();
LocalDate tomorrow = today.plusDays(1);
LocalDate birthday = LocalDate.of(1995, 5, 10);

System.out.println(today);
System.out.println(tomorrow);
System.out.println(birthday);
```

### 8. CompletableFuture
Asynchronous programming without threads complexity.

Example:

```java
CompletableFuture.supplyAsync(() -> "Hello")
                 .thenAccept(System.out::println);
```

### 9. Base64 Encoding/Decoding
Built-in Base64 utility.

Example:

```java
String encoded = Base64.getEncoder().encodeToString("Hello".getBytes());
String decoded = new String(Base64.getDecoder().decode(encoded));

System.out.println(encoded);
System.out.println(decoded);
```

---

## Java 9 (Sep, 2017)

Java 9 was also a fairly big release, with a couple of additions.

### Collections

Collections got a couple of new helper methods, to easily construct `List`s, `Set`s and `Map`s:

```java
List<String> list = List.of("one", "two", "three");
Set<String> set = Set.of("one", "two", "three");
Map<String, String> map = Map.of("foo", "one", "bar", "two");
```

### Streams

Streams got a couple of additions, in the form of `takeWhile`, `dropWhile`, and overloaded `iterate` methods:

```java
Stream<String> stream = Stream.iterate("", s -> s + "s")
    .takeWhile(s -> s.length() < 10);
```

### Optionals

Optionals got the sorely missed `ifPresentOrElse` method:

```java
user.ifPresentOrElse(this::displayAccount, this::displayLogin);
```

### Interfaces

Interfaces got private methods:

```java
public interface MyInterface {

    private static void myPrivateMethod() {
        System.out.println("Yay, I am private!");
    }
}
```

### Other Language Features

And a couple of other improvements, like:

- Improved try-with-resources statement  
- Diamond operator extensions  

### JShell

Finally, Java got a shell where you can try out simple commands and get immediate results:

```text
% jshell
|  Welcome to JShell -- Version 9
|  For an introduction type: /help intro

jshell> int x = 10
x ==> 10
```

### HTTP Client

Java 9 brought the initial **preview** version of a new `HttpClient`. Up until then, Java’s built-in HTTP support was rather low-level, and you had to fall back on using third-party libraries like Apache HttpClient or OkHttp.

With Java 9, Java got its own, modern client – although in preview mode, which means subject to change in later Java versions.

### Project Jigsaw: Java Modules and Multi-Release JAR Files

Java 9 got the **Jigsaw Module System**, which somewhat resembles the good old OSGI specification. It is not in the scope of this guide to go into full detail on Jigsaw, but have a look at the previous links to learn more.

**Multi-Release JAR files** made it possible to have one `.jar` file which contains different classes for different JVM versions. So your program can behave differently / have different classes used when run on Java 8 vs. Java 10, for example.

### If You Want More Java 9 Practice

Again, this is just a quick overview of Java 9 features and if you want more thorough explanations and exercises, have a look at a Java 9 core features course.

---

## Java 10 (Mar, 2018)

There have been a few changes in Java 10, like Garbage Collection, etc. But the only real change you as a developer will likely see is the introduction of the `var` keyword, also called **local-variable type inference**.

### Local-Variable Type Inference: `var` Keyword

```java
// Pre-Java 10
String myName = "Marco";

// With Java 10
var myName = "Marco";
```

Feels JavaScript-y, doesn’t it? It is still strongly typed, though, and **only applies to variables inside methods**.

---

## Java 11 (Sep, 2018)

Java 11 was also a somewhat smaller release, from a developer perspective.

### Strings & Files

Strings and `Files` got a couple new methods (not all listed here):

```java
"Marco".isBlank();
"Mar
co".lines();
"Marco  ".strip();

Path path = Files.writeString(
    Files.createTempFile("helloworld", ".txt"), 
    "Hi, my name is!"
);
String s = Files.readString(path);
```

### Run Source Files

Starting with Java 10, you can run Java source files without having to compile them first – a step towards scripting:

```bash
java MyScript.java
```

### Local-Variable Type Inference (`var`) for Lambda Parameters

The header says it all:

```java
(var firstName, var lastName) -> firstName + lastName
```

### HttpClient

The `HttpClient` from Java 9 in its final, non-preview version.

```java
HttpClient client = HttpClient.newHttpClient();

HttpRequest request = HttpRequest.newBuilder()
        .uri(URI.create("https://example.com"))
        .build();

HttpResponse<String> response =
        client.send(request, HttpResponse.BodyHandlers.ofString());

System.out.println(response.body());
```

### Other Stuff

- Flight Recorder  
- No-Op Garbage Collector  
- Nashorn JavaScript Engine deprecated, etc.

---

## Java 12 (Mar, 2019)

Java 12 got a couple new features and clean-ups, but the only ones worth mentioning here are:

- Unicode 11 support  
- Preview of the new **switch expression** (covered in the next section)

---

## Java 13 (Sep, 2019)

You can find a complete feature list elsewhere, but essentially you are getting:

- Unicode 12.1 support  
- Two new or improved preview features (subject to change in the future)

### Switch Expression (Preview)

Switch expressions can now return a value. And you can use a lambda-style syntax for your expressions, without the fall-through / `break` issues.

Old switch statements:

```java
switch(status) {
  case SUBSCRIBER:
    // code block
    break;
  case FREE_TRIAL:
    // code block
    break;
  default:
    // code block
}
```

With Java 13, switch statements can look like this:

```java
boolean result = switch (status) {
    case SUBSCRIBER -> true;
    case FREE_TRIAL -> false;
    default -> throw new IllegalArgumentException("something is murky!");
};
```

### Multiline Strings (Preview)

You can finally do this in Java:

```java
String htmlBeforeJava13 = "<html>\n" +
              "    <body>\n" +
              "        <p>Hello, world</p>\n" +
              "    </body>\n" +
              "</html>\n";

String htmlWithJava13 = """
              <html>
                  <body>
                      <p>Hello, world</p>
                  </body>
              </html>
              """;
```

---

## Java 14 (Mar, 2020)

### Switch Expression (Standard)

The switch expressions that were preview in versions 12 and 13 are now **standardized**:

```java
int numLetters = switch (day) {
    case MONDAY, FRIDAY, SUNDAY -> 6;
    case TUESDAY                -> 7;
    default      -> {
      String s = day.toString();
      int result = s.length();
      yield result;
    }
};
```

### Records (Preview)

There are now **record classes**, which help alleviate the pain of writing a lot of boilerplate in Java.

Pre-Java 14 class:

```java
final class Point {
    public final int x;
    public final int y;

    public Point(int x, int y) {
        this.x = x;
        this.y = y;
    }
    // state-based implementations of equals, hashCode, toString
    // nothing else
}
```

With records:

```java
record Point(int x, int y) { }
```

Again, this is a preview feature and subject to change in future releases.

### Helpful NullPointerExceptions

Finally, `NullPointerException`s describe exactly which variable was null:

```text
author.age = 35;
---
Exception in thread "main" java.lang.NullPointerException:
     Cannot assign field "age" because "author" is null
```

### Pattern Matching for `instanceof` (Preview)

Previously you had to cast inside an `instanceof`:

```java
if (obj instanceof String) {
    String s = (String) obj;
    // use s
}
```

Now:

```java
if (obj instanceof String s) {
    System.out.println(s.contains("hello"));
}
```

### Packaging Tool (Incubator)

There’s an incubating `jpackage` tool, which allows packaging your Java application into platform-specific packages, including all necessary dependencies:

- Linux: `deb` and `rpm`  
- macOS: `pkg` and `dmg`  
- Windows: `msi` and `exe`  

### Garbage Collectors

- Concurrent Mark Sweep (CMS) Garbage Collector removed  
- Experimental **Z Garbage Collector (ZGC)** added  

---

## Java 15 (Sep, 2020)

### Text Blocks / Multiline Strings

Introduced as an experimental feature in Java 13, multiline strings are now production-ready:

```java
String text = """
                Lorem ipsum dolor sit amet, consectetur adipiscing
                elit, sed do eiusmod tempor incididunt ut labore 
                et dolore magna aliqua.                
                """;
```

### Sealed Classes (Preview)

If you ever wanted to have an even closer grip on who is allowed to subclass your classes, there’s now the **sealed** feature:

```java
public abstract sealed class Shape
    permits Circle, Rectangle, Square {...}
```

This means that while the class is public, the only classes allowed to subclass `Shape` are `Circle`, `Rectangle` and `Square`.

### Records & Pattern Matching

The **Records** and **Pattern Matching** features from Java 14 are still in preview and not yet finalized.

### Nashorn JavaScript Engine

After having been deprecated in Java 11, the Nashorn JavaScript Engine was finally removed in JDK 15.

### ZGC: Production Ready

The Z Garbage Collector is no longer marked experimental; it’s now production-ready.

---

## Java 16 (Mar, 2021)

### Pattern Matching for `instanceof`

Instead of:

```java
if (obj instanceof String) {
    String s = (String) obj;
    // e.g. s.substring(1)
}
```

You can now do this:

```java
if (obj instanceof String s) {
    // Let pattern matching do the work!
    // ... s.substring(1)
}
```

### Unix-Domain Socket Channels

You can now connect to Unix domain sockets (also supported by macOS and Windows 10+):

```java
socket.connect(UnixDomainSocketAddress.of(
        "/var/run/postgresql/.s.PGSQL.5432"));
```

### Foreign Linker API (Preview)

A planned replacement for JNI (Java Native Interface), allowing you to bind to native libraries (think C).

### Records & Pattern Matching

Both features are now **production-ready**, and not marked in preview anymore.

### Sealed Classes

Sealed Classes (from Java 15) are still in preview.

---

## Java 17 (Sep, 2021)

Java 17 is the new **long-term support (LTS)** release of Java, after Java 11.

### Pattern Matching for `switch` (Preview)

Already available in many other languages:

```java
public String test(Object obj) {
    return switch(obj) {
        case Integer i -> "An integer";
        case String s  -> "A string";
        case Cat c     -> "A Cat";
        default        -> "I don't know what it is";
    };
}
```

Now you can pass `Object`s to `switch` expressions and check for a particular type.

### Sealed Classes (Finalized)

A feature that was delivered in Java 15 as a preview is now **finalized**.

Recap: If you ever wanted to have an even closer grip on who is allowed to subclass your classes, there’s now the sealed feature:

```java
public abstract sealed class Shape
    permits Circle, Rectangle, Square {...}
```

This means that while the class is public, the only classes allowed to subclass `Shape` are `Circle`, `Rectangle` and `Square`.

### Foreign Function & Memory API (Incubator)

A replacement for the Java Native Interface (JNI). It allows you to call native functions and access memory outside the JVM. Think C calls for now, but with plans for supporting additional languages (like C++, Fortran) over time.

### Deprecating the Security Manager

Since Java 1.0, there had been a Security Manager. It’s now deprecated and will be removed in a future version.

---

## Java 18 (Mar, 2022)

### UTF-8 by Default

If you tried reading files without specifying an explicit character encoding, the operating system encoding was used in previous Java versions (e.g. UTF-8 on Linux and macOS, and Windows-1252 on Windows). With Java 18 this changed to **UTF-8 by default**.

### Simple Web Server

Java 18 now comes with a rudimentary HTTP server that you can start with:

```bash
jwebserver
```

Learn more about its features in the official documentation.

### Other Not-So-Exciting Stuff / Incubating Features

For a full list and overview, check out a dedicated article covering Java 18 features.

---

## Java 19 (Sep, 2022)

Java 19 added a couple of exciting features, like:

- Virtual Threads  
- New Foreign Function & Memory API  
- Structured Concurrency  
- Vector API  

However, they are all in **preview mode**, thus subject to change across the next releases.

If you want to read up on these features and what’s to come, check out detailed Java 19 feature articles.

---

## Java 20 (Mar, 2023)

Apart from some smaller features, Java 20 mainly iterated on previously introduced preview features:

- Scoped Values  
- Record Patterns  
- Pattern Matching for `switch`  
- Foreign Function & Memory API  
- Virtual Threads  
- Structured Concurrency  

All of them are work-in-progress and haven’t been finalized yet.

If you want to read up on these features and what’s to come, check out more in-depth Java 20 feature articles.

---

## Java 21 (Sep, 2023)

### 1. Virtual Threads (Final) — Project Loom

The biggest feature of Java 21.
- Millions of lightweight threads
- Faster concurrency
- Clean code without thread pools
- Ideal for Servers / Spring Boot / Reactive alternatives

#### 1.1 Platform Threads

- Mapped **1:1 to an underlying OS thread**.
- Blocking operations (for example `Thread.sleep`, network or database calls) **block the OS thread**.
- The **operating system scheduler** is responsible for managing and switching between threads.
- This leads to **relatively heavy context switching** and limits how many concurrent threads are practical.

#### 1.2 Virtual Threads

- Implemented as **JVM-managed lightweight threads**, multiplexed onto a much smaller pool of OS threads (often called *carrier threads*).
- When a virtual thread performs a blocking operation:
  - The **JVM parks (suspends) the virtual thread**.
  - The **carrier OS thread is freed** to run other virtual threads.
- This design means:
  - Blocking operations are **cheap** from a resource perspective.
  - The JVM, not the OS, manages most of the scheduling.
  - It is practical to have **hundreds of thousands or even millions** of concurrent virtual threads for IO-bound workloads.


| **Feature**           | **Platform Thread (Old)**         | **Virtual Thread (New)**              |
|-----------------------|-----------------------------------|---------------------------------------|
| **Backed by**         | OS thread                         | JVM-managed lightweight thread        |
| **Cost**              | Heavy (≈2 MB stack)               | Ultra-light (≈few KB)                 |
| **Max count**         | Few thousand                      | Millions                              |
| **Scheduling**        | OS scheduler                      | JVM scheduling (fibers)               |
| **Blocking calls**    | Expensive, blocks OS thread       | Cheap, JVM parks and resumes          |
| **Primary use case**  | CPU-intensive tasks               | IO-intensive / high-concurrency tasks |
| **Creation time**     | Slow                              | Very fast                             |
| **Memory overhead**   | High                              | Very low                              |
| **Ideal for**         | Parallel computation              | Servers, APIs, DB calls               |


Example:

```java
// 1- with Thread class
Thread vThread = Thread.startVirtualThread(() -> {
    System.out.println("Virtual Thread: " + Thread.currentThread());
});

// 2- with ExecutorService 
ExecutorService executor = Executors.newVirtualThreadPerTaskExecutor();

try (executor) {
    Future<String> result = executor.submit(() -> {
        Thread.sleep(1000);
        return "Hello from virtual thread!";
    });

    System.out.println(result.get());
}
```

### 2. Pattern Matching for switch (Final)

Supports:
- Type patterns
- Guard clauses
- Exhaustiveness checks
- Better, safer switch logic

Example:

```java
static String format(Object obj) {
    return switch (obj) {
        case Integer i  -> "int: " + i;
        case String s && s.length() < 5 -> "short string";
        case String s -> "string: " + s;
        case null -> "null";
        default -> "unknown";
    };
}
```

### 3. Record Patterns (Final)

Allows matching fields inside records.

Example:

```java
record Point(int x, int y) {}

static void print(Point p) {
    switch (p) {
        case Point(int x, int y) -> System.out.println(x + ", " + y);
    }
}
```

### 4. Sequenced Collections (Final)

New API for consistent ordering across collections.

New interfaces:
- SequencedCollection
- SequencedSet
- SequencedMap

Example:

```java
SequencedMap<Integer, String> map = new LinkedHashMap<>();
map.putFirst(1, "A");
map.putLast(2, "B");

System.out.println(map.firstEntry());
System.out.println(map.lastEntry());
```

---

## Java 22 (Mar, 2024)

### 1. Unnamed Variables & Patterns (JEP 456 – Preview)

Use `_` to ignore values you don’t care about in patterns.

```java
record Point(int x, int y) {}

public class UnnamedPatternsExample {
    public static void main(String[] args) {
        Object obj = new Point(10, 20);

        if (obj instanceof Point(_, int y)) { // ignore x
            System.out.println("y = " + y);
        }
    }
}
```

### 2. Launch Multi-File Source Programs (JEP 458)

No code change, but you can run multiple files without `javac`.

```java
// File: Main.java
public class Main {
    public static void main(String[] args) {
        System.out.println("Hello from multi-file source!");
        Helper.printMessage();
    }
}

// File: Helper.java
public class Helper {
    static void printMessage() {
        System.out.println("Helper called");
    }
}
```

Run directly:

```bash
java Main.java Helper.java
```

### 3. Foreign Function & Memory API – Final (JEP 454)

Call native code and manage off-heap memory without JNI.

```java
import java.lang.foreign.*;
import java.lang.invoke.MethodHandle;

public class FFMExample {
    public static void main(String[] args) throws Throwable {
        Linker linker = Linker.nativeLinker();
        SymbolLookup stdlib = Linker.nativeLinker().defaultLookup();

        // Example: C strlen function (signature size_t strlen(const char*))
        // NOTE: Actual FFM API details may differ depending on your JDK build.
    }
}
```

### 4. Flexible Constructor Bodies (JEP 447 – Preview)

Allow some logic before `super(...)` / `this(...)` in constructors (with constraints).

```java
class Person {
    private final String name;

    Person(String name) {
        this.name = name;
    }
}

class Employee extends Person {
    private final int id;

    Employee(String name, int id) {
        // Java 22 Preview: basic validation before super
        if (name == null || name.isBlank()) {
            throw new IllegalArgumentException("Name required");
        }
        super(name);    // still enforced early
        this.id = id;
    }
}
```

### 5. Stream Gatherers (JEP 461 – Preview)

Custom intermediate operations for streams, e.g. sliding windows.

```java
import java.util.stream.Gatherers;
import java.util.stream.Stream;

public class GatherersExample {
    public static void main(String[] args) {
        var result = Stream.of(1, 2, 3, 4, 5)
                .gather(Gatherers.windowFixed(3))
                .toList();

        System.out.println(result); // [[1,2,3], [2,3,4], [3,4,5]]
    }
}
```

### 6. Class-File API (JEP 457 – Preview)

Programmatically read/modify `.class` files (simplified sketch):

```java
import java.lang.classfile.ClassFile;

public class ClassFileExample {
    public static void main(String[] args) throws Exception {
        byte[] bytes = java.nio.file.Files.readAllBytes(java.nio.file.Path.of("MyClass.class"));
        var cf = ClassFile.of().parse(bytes);
        System.out.println("Class name: " + cf.thisClass().name());
    }
}
```

### 7. Structured Concurrency – 2nd Preview (JEP 462)

Manage multiple tasks as a unit.

```java
import java.util.concurrent.StructuredTaskScope;

public class StructuredConcurrencyExample {
    public static void main(String[] args) throws Exception {
        try (var scope = new StructuredTaskScope.ShutdownOnFailure()) {
            var futureA = scope.fork(() -> fetch("A"));
            var futureB = scope.fork(() -> fetch("B"));

            scope.join();             // wait for both
            scope.throwIfFailed();    // propagate error if any

            String result = futureA.resultNow() + futureB.resultNow();
            System.out.println(result);
        }
    }

    static String fetch(String label) throws InterruptedException {
        Thread.sleep(200);
        return "Result-" + label;
    }
}
```

### 8. Scoped Values – 2nd Preview (JEP 464)

Better alternative to `ThreadLocal` for per-call context.

```java
import jdk.incubator.concurrent.ScopedValue;

public class ScopedValuesExample {
    static final ScopedValue<String> USER = ScopedValue.newInstance();

    public static void main(String[] args) {
        ScopedValue.runWhere(USER, "Sara", () -> {
            System.out.println("User = " + USER.get());
        });
    }
}
```

### 9. String Templates – 2nd Preview (JEP 459)

Safer string interpolation.

```java
import static java.lang.StringTemplate.STR;

public class StringTemplatesExample {
    public static void main(String[] args) {
        int x = 10, y = 20;
        String msg = STR."x = \{x}, y = \{y}, sum = \{x + y}";
        System.out.println(msg);
    }
}
```

### 10. Implicitly Declared Classes & Instance `main` – 2nd Preview (JEP 463)

Minimal source form:

```java
// File: Hello.java  (no explicit class)
void main() {
    System.out.println("Hello from compact main!");
}
```

Run:

```bash
java --enable-preview Hello.java
```

---

## Java 23 (Sep, 2024)

### 1. Markdown Documentation Comments (JEP 467)

Use Markdown in documentation comments:

```java
/// # Calculator
/// Adds two integers.
/// 
/// * `a` - first operand
/// * `b` - second operand
int add(int a, int b) {
    return a + b;
}
```

### 2. Module Import Declarations – Preview (JEP 476)

Import an entire module (syntax as per preview):

```java
// import module com.example.mylib;

import module com.example.mylib;

void main() {
    // Directly use exported types from com.example.mylib
}
```

### 3. Primitive Types in Patterns / `instanceof` / `switch` – Preview (JEP 455)

Pattern matching on primitives:

```java
public class PrimitivePatternExample {
    public static void main(String[] args) {
        Object obj = 42;

        switch (obj) {
            case int i when i > 0 -> System.out.println("Positive int: " + i);
            case int i            -> System.out.println("Non-negative int: " + i);
            case long l           -> System.out.println("Long: " + l);
            default               -> System.out.println("Other");
        }
    }
}
```

### 4. Implicit Classes & Instance Main – 3rd Preview (JEP 477)

Same idea as Java 22 but refined:

```java
void main() {
    System.out.println("Java 23 compact main");
}
```

### 5. Flexible Constructor Bodies – 2nd Preview (JEP 482)

More flexibility with validation:

```java
class Account {
    private final String id;

    Account(String id) {
        this.id = id;
    }
}

class BankAccount extends Account {
    private final int balance;

    BankAccount(String id, int balance) {
        // validate args before calling super (under preview rules)
        if (balance < 0) {
            throw new IllegalArgumentException("Negative balance");
        }
        super(id);
        this.balance = balance;
    }
}
```

*(Exact rules about what is allowed before `super(...)` are defined by the JEP.)*


### 6. Structured Concurrency & Scoped Values – 3rd Preview (JEP 480, 481)

Same usage as shown under Java 22, but with more polished APIs; you keep using `StructuredTaskScope` and `ScopedValue` patterns.


### 7. Stream Gatherers – 2nd Preview (JEP 473)

Same pattern as Java 22 gatherers example, with refined API.


### 8. Class-File API – 2nd Preview (JEP 466)

Same idea as Java 22 snippet, but with updated API surface.


## Java 24 (Mar, 2025)

### 1. Stream Gatherers – Final (JEP 485)

Same gatherer usage, now stable:

```java
import java.util.stream.Gatherers;
import java.util.stream.Stream;

public class GatherersFinalExample {
    public static void main(String[] args) {
        var avgBy3 = Stream.of(10, 20, 30, 40, 50)
                .gather(Gatherers.windowFixed(3))
                .map(window -> window.stream().mapToInt(Integer::intValue).average().orElse(0))
                .toList();

        System.out.println(avgBy3);
    }
}
```

### 2. Synchronize Virtual Threads Without Pinning (JEP 491)

You still write normal `synchronized` code; the improvement is in the JVM:

```java
public class VTNoPinExample {
    private final Object lock = new Object();

    public static void main(String[] args) throws Exception {
        var example = new VTNoPinExample();
        try (var executor = java.util.concurrent.Executors.newVirtualThreadPerTaskExecutor()) {
            for (int i = 0; i < 100; i++) {
                executor.submit(example::doWork);
            }
        }
    }

    void doWork() {
        synchronized (lock) {
            // Simulate blocking IO or sleep
            try {
                Thread.sleep(100); // virtual threads can unmount without pinning
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        }
    }
}
```

### 3. Ahead-of-Time Class Loading & Linking (JEP 483)

Mostly JVM flags (no direct API). You’d run with special options, e.g.:

```bash
java -XX:+EnableAOTCache -jar myapp.jar
```

*(Exact flags depend on the final JEP implementation.)*


### 4. Key Derivation Function API – Preview (JEP 478)

High-level KDF for passwords/keys (simplified sketch):

```java
import javax.crypto.KDF;
import javax.crypto.SecretKey;

public class KDFExample {
    public static void main(String[] args) throws Exception {
        var spec = KDF.PBKDF2
                .builder()
                .withPassword("secret-password".toCharArray())
                .withSalt("fixed-salt".getBytes())
                .withIterationCount(100_000)
                .withKeyLength(256)
                .build();

        SecretKey key = KDF.getInstance("PBKDF2").deriveKey(spec);
        System.out.println("Derived key algorithm: " + key.getAlgorithm());
    }
}
```

*(Exact class names/methods depend on final API.)*


### 5. Compact Object Headers / Generational Shenandoah / ZGC tweaks

These are GC / runtime improvements, enabled with JVM flags, not Java code. Example:

```bash
java -XX:+UnlockExperimentalVMOptions -XX:+UseShenandoahGC -XX:ShenandoahGCMode=generational -jar myapp.jar
```

---

## Java 25 (Sep, 2025)

### 1. Scoped Values – Final (JEP 506)

Same conceptual usage as earlier previews, but now **stable**:

```java
import jdk.incubator.concurrent.ScopedValue; // or final package once stable

public class ScopedValuesFinalExample {
    static final ScopedValue<String> REQUEST_ID = ScopedValue.newInstance();

    public static void main(String[] args) {
        ScopedValue.runWhere(REQUEST_ID, "req-123", () -> {
            log("Start");
            process();
            log("End");
        });
    }

    static void process() {
        log("Processing...");
    }

    static void log(String msg) {
        System.out.println("[" + REQUEST_ID.get() + "] " + msg);
    }
}
```

### 2. Module Import Declarations – Final (JEP 511)

Same as preview but now stable:

```java
// import module com.example.math;

import module com.example.math;

void main() {
    // Use exported types from com.example.math directly
}
```

### 3. Compact Source Files & Instance Main – Final (JEP 512)

Minimal Java program in LTS:

```java
// File: Hello25.java
void main() {
    System.out.println("Hello from Java 25 compact source file!");
}
```

Run:

```bash
java Hello25.java
```

### 4. Flexible Constructor Bodies – Final (JEP 513)

Same usage pattern as previews, but now stable and safe:

```java
class Order {
    private final String id;

    Order(String id) {
        this.id = id;
    }
}

class OnlineOrder extends Order {
    private final String customerEmail;

    OnlineOrder(String id, String email) {
        // validate before super(...)
        if (email == null || !email.contains("@")) {
            throw new IllegalArgumentException("Invalid email");
        }
        super(id);
        this.customerEmail = email;
    }
}
```

### 5. Primitive Types in Patterns – 3rd Preview (JEP 507)

More polished version of primitive pattern matching:

```java
public class PrimitiveSwitchExample {
    public static void main(String[] args) {
        Object obj = -5;

        String result = switch (obj) {
            case int i when i < 0 -> "Negative int";
            case int i            -> "Non-negative int";
            case long l           -> "Long";
            default               -> "Other";
        };

        System.out.println(result);
    }
}
```

### 6. Stable Values – Preview (JEP 502)

Conceptually similar to publishing immutable snapshots for concurrency; exact API is heavily JEP-specific and aimed at advanced use cases, so no stable snippet yet.

### 7. PEM Encodings of Crypto Objects – Preview (JEP 470)

Generic example of parsing PEM (Java 25 JEP adds helpers):

```java
import java.security.KeyFactory;
import java.security.spec.X509EncodedKeySpec;
import java.util.Base64;

public class PEMExample {
    public static void main(String[] args) throws Exception {
        String pem = "-----BEGIN PUBLIC KEY-----
" +
                     "MIIBIjANBgkqh...
" +
                     "-----END PUBLIC KEY-----";

        String base64 = pem
                .replace("-----BEGIN PUBLIC KEY-----", "")
                .replace("-----END PUBLIC KEY-----", "")
                .replaceAll("\s", "");

        byte[] decoded = Base64.getDecoder().decode(base64);
        var spec = new X509EncodedKeySpec(decoded);
        var kf = KeyFactory.getInstance("RSA");
        var publicKey = kf.generatePublic(spec);

        System.out.println("Key algorithm: " + publicKey.getAlgorithm());
    }
}
```

### 8. Key Derivation Function API – Final (JEP 510)

Same pattern as Java 24 preview, but now stable:

```java
import javax.crypto.KDF;
import javax.crypto.SecretKey;

public class KDFFinalExample {
    public static void main(String[] args) throws Exception {
        var spec = KDF.PBKDF2
                .builder()
                .withPassword("super-secret".toCharArray())
                .withSalt("salt".getBytes())
                .withIterationCount(200_000)
                .withKeyLength(256)
                .build();

        SecretKey key = KDF.getInstance("PBKDF2").deriveKey(spec);
        System.out.println("Key format: " + key.getFormat());
    }
}
```

### 9. Compact Object Headers

```java
class User {
    int id;
    boolean active;
}

// berfore v 25
// Header: 12–16 bytes
// Fields: 5 bytes (aligned to 8)
// Total: ~24 bytes per object

// after v 25
// Header: 8 bytes
// Fields: 5 bytes (aligned to 8)
// Total: ~16 bytes per object
```

---

## Notes

- **Preview features** require `--enable-preview` at compile and run time:

```bash
javac --enable-preview --release 22 MyClass.java
java --enable-preview MyClass
```

- **Experimental / GC features** require JVM flags like:

```bash
java -XX:+UnlockExperimentalVMOptions -XX:+UseZGC -jar app.jar
```

---
