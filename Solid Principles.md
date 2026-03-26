# SOLID Principles in Object-Oriented Design (with Java Examples)

This README explains the **SOLID** principles of object-oriented design with clear definitions, notes, and Java code snippets.

SOLID stands for:

- **S** – Single Responsibility Principle (SRP)
- **O** – Open/Closed Principle (OCP)
- **L** – Liskov Substitution Principle (LSP)
- **I** – Interface Segregation Principle (ISP)
- **D** – Dependency Inversion Principle (DIP)

---

## 1. Single Responsibility Principle (SRP)

> **A class should have only one reason to change.**

A class should do **one thing** and do it well.  
If a class is handling business logic, formatting, and persistence, it has too many responsibilities.

### ❌ Bad Example (Too many responsibilities)

```java
public class InvoiceService {

    public void calculateTotal(Invoice invoice) {
        // business logic
    }

    public void printInvoice(Invoice invoice) {
        // printing logic (formatting, etc.)
    }

    public void saveToDatabase(Invoice invoice) {
        // persistence logic
    }
}
```

### ✅ Good Example (Split responsibilities)

```java
public class InvoiceCalculator {
    public void calculateTotal(Invoice invoice) {
        // business logic only
    }
}

public class InvoicePrinter {
    public void print(Invoice invoice) {
        // formatting & printing only
    }
}

public class InvoiceRepository {
    public void save(Invoice invoice) {
        // persistence only
    }
}
```

Each class has a **single responsibility** and a **single reason to change**.

---

## 2. Open/Closed Principle (OCP)

> **Software entities should be open for extension, but closed for modification.**

You should be able to add new behavior **without changing existing code**, usually via abstraction and polymorphism.

### ❌ Bad Example (Using `if` / `switch` everywhere)

```java
public class DiscountService {

    public double applyDiscount(String customerType, double amount) {
        if ("REGULAR".equals(customerType)) {
            return amount * 0.95;
        } else if ("VIP".equals(customerType)) {
            return amount * 0.90;
        } else if ("STUDENT".equals(customerType)) {
            return amount * 0.85;
        }
        return amount;
    }
}
```

Every new customer type requires **modifying** this method.

### ✅ Good Example (Polymorphism)

```java
public interface DiscountPolicy {
    double apply(double amount);
}

public class RegularDiscount implements DiscountPolicy {
    public double apply(double amount) {
        return amount * 0.95;
    }
}

public class VipDiscount implements DiscountPolicy {
    public double apply(double amount) {
        return amount * 0.90;
    }
}

public class StudentDiscount implements DiscountPolicy {
    public double apply(double amount) {
        return amount * 0.85;
    }
}

public class DiscountService {

    private final DiscountPolicy discountPolicy;

    public DiscountService(DiscountPolicy discountPolicy) {
        this.discountPolicy = discountPolicy;
    }

    public double applyDiscount(double amount) {
        return discountPolicy.apply(amount);
    }
}
```

To add a new discount type, just create a new implementation of `DiscountPolicy` – **no modification** to `DiscountService`.

---

## 3. Liskov Substitution Principle (LSP)

> **Objects of a superclass should be replaceable with objects of a subclass without breaking the system.**

If `B` is a subclass of `A`, then you should be able to use a `B` wherever an `A` is expected, without surprises.

### ✅ Formal idea

If `S` is a subtype of `T`, then any property proved about objects of type `T` should hold for objects of type `S`.

---

### 🔴 Classic Problem: Rectangle & Square (Violation of LSP)

At first, it sounds correct to say that **Square is a Rectangle**. But watch what happens in code.

#### ❌ Wrong Design – Square extends Rectangle

```java
public class Rectangle {
    protected int width;
    protected int height;

    public void setWidth(int width) {
        this.width = width;
    }

    public void setHeight(int height) {
        this.height = height;
    }

    public int getArea() {
        return width * height;
    }
}

public class Square extends Rectangle {

    @Override
    public void setWidth(int width) {
        this.width = width;
        this.height = width; // force equal sides
    }

    @Override
    public void setHeight(int height) {
        this.width = height;
        this.height = height; // force equal sides
    }
}
```

Now consider a method that expects a `Rectangle`:

```java
public class AreaCalculator {

    public static void resizeRectangle(Rectangle r) {
        r.setWidth(4);
        r.setHeight(5);
        // We expect area = 4 * 5 = 20
        System.out.println("Expected area = 20, actual = " + r.getArea());
    }

    public static void main(String[] args) {
        Rectangle rect = new Rectangle();
        resizeRectangle(rect);

        Rectangle squareAsRect = new Square();
        resizeRectangle(squareAsRect); // LSP breaks here!
    }
}
```

**Problem:**  
When `Square` is passed as a `Rectangle`, the logic breaks:

- `setWidth(4)` sets `width = 4`, `height = 4`
- `setHeight(5)` sets `width = 5`, `height = 5`
- Area becomes `25`, not `20`.

So, `Square` **cannot safely substitute** `Rectangle`. This violates LSP.

---

### ✅ Better Design – Use a Common Interface / Abstract Type

Instead of forcing a wrong inheritance relationship, use a shared abstraction.

```java
public interface Shape {
    int getArea();
}
```

#### Rectangle implementation

```java
public class Rectangle implements Shape {
    private int width;
    private int height;

    public Rectangle(int width, int height) {
        this.width = width;
        this.height = height;
    }

    public void setWidth(int width) {
        this.width = width;
    }

    public void setHeight(int height) {
        this.height = height;
    }

    @Override
    public int getArea() {
        return width * height;
    }
}
```

#### Square implementation

```java
public class Square implements Shape {
    private int side;

    public Square(int side) {
        this.side = side;
    }

    public void setSide(int side) {
        this.side = side;
    }

    @Override
    public int getArea() {
        return side * side;
    }
}
```

Now a method can safely use `Shape`:

```java
public class ShapeAreaPrinter {

    public static void printArea(Shape shape) {
        System.out.println("Area = " + shape.getArea());
    }

    public static void main(String[] args) {
        Shape rect = new Rectangle(4, 5);
        Shape square = new Square(5);

        printArea(rect);     // OK
        printArea(square);   // OK
    }
}
```

We **removed the incorrect inheritance** and replaced it with **correct substitution via an interface**.  
Now both `Rectangle` and `Square` behave correctly when used as `Shape`.

---

## 4. Interface Segregation Principle (ISP)

> **Clients should not be forced to depend on interfaces they do not use.**

Large, “fat” interfaces make implementations depend on methods they don’t need.

### ❌ Bad Example (Fat interface)

```java
public interface Worker {
    void work();
    void eat();
}
```

Robots don’t eat, but if they implement `Worker`, they must.

```java
public class HumanWorker implements Worker {
    public void work() {
        System.out.println("Human working...");
    }
    public void eat() {
        System.out.println("Human eating...");
    }
}

public class RobotWorker implements Worker {
    public void work() {
        System.out.println("Robot working...");
    }
    public void eat() {
        // What now? Robot doesn't eat.
        throw new UnsupportedOperationException("Robots don't eat!");
    }
}
```

### ✅ Good Example (Split interfaces)

```java
public interface Workable {
    void work();
}

public interface Eatable {
    void eat();
}

public class HumanWorker implements Workable, Eatable {
    public void work() {
        System.out.println("Human working...");
    }
    public void eat() {
        System.out.println("Human eating...");
    }
}

public class RobotWorker implements Workable {
    public void work() {
        System.out.println("Robot working...");
    }
}
```

Clients can depend on **only what they need**.

---

## 5. Dependency Inversion Principle (DIP)

> **High-level modules should not depend on low-level modules. Both should depend on abstractions.**  
> **Abstractions should not depend on details. Details should depend on abstractions.**

In practice:  
- Depend on **interfaces**, not concrete classes.  
- Use **constructor injection** or similar patterns.

### ❌ Bad Example (High-level directly depends on low-level)

```java
public class MySqlDatabase {
    public void save(String data) {
        System.out.println("Saving to MySQL: " + data);
    }
}

public class ReportService {
    private final MySqlDatabase database = new MySqlDatabase();

    public void generateReport(String report) {
        // generate...
        database.save(report); // tightly coupled to MySqlDatabase
    }
}
```

You cannot easily switch to another database.

### ✅ Good Example (Depend on abstraction)

```java
public interface Database {
    void save(String data);
}

public class MySqlDatabase implements Database {
    public void save(String data) {
        System.out.println("Saving to MySQL: " + data);
    }
}

public class PostgresDatabase implements Database {
    public void save(String data) {
        System.out.println("Saving to PostgreSQL: " + data);
    }
}

public class ReportService {
    private final Database database;

    // Inject dependency via constructor
    public ReportService(Database database) {
        this.database = database;
    }

    public void generateReport(String report) {
        // generate...
        database.save(report);
    }
}
```

Usage:

```java
public class Main {
    public static void main(String[] args) {
        Database db = new MySqlDatabase(); // or new PostgresDatabase();
        ReportService service = new ReportService(db);
        service.generateReport("Daily report");
    }
}
```

The **high-level** `ReportService` only knows about `Database` (an abstraction), not the concrete details.

---

## Summary

- **SRP** – One class, one responsibility.
- **OCP** – Extend behavior via new classes, don’t modify existing ones.
- **LSP** – Subtypes must be usable in place of their supertypes without breaking behavior.
- **ISP** – Prefer many small, specific interfaces over large, general ones.
- **DIP** – High-level modules depend on abstractions, not concrete implementations.

These principles lead to:

- Easier refactoring
- More testable code
- Better maintainability
- Cleaner architecture

