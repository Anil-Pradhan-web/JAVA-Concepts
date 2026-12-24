
## Basics

### 1. What is the difference between JDK, JRE, and JVM?

> "JDK, JRE, and JVM are three important components of Java. **JDK** stands for Java Development Kit, which is used to develop and compile Java programs. **JRE** stands for Java Runtime Environment, which provides the environment and libraries to run Java applications. **JVM** stands for Java Virtual Machine, which executes Java bytecode. In simple terms, **JDK is for development, JRE is for running, and JVM is for execution.**"

---

### 2. Why is Java considered platform-independent?

> "Java is considered platform-independent because of its **bytecode** and the **'Write Once, Run Anywhere'** concept. When we compile a Java program using `javac`, it does not convert directly into OS-specific machine code; instead, it creates platform-independent bytecode (`.class` file). Any operating system that has a compatible **JVM** installed can execute that same bytecode by translating it into native machine code. However, the **JVM itself is platform-dependent**, because Windows, Linux, and macOS each have their own JVM implementation. In simple terms, **Java bytecode is platform-independent, while the JVM makes it run on different platforms.**"

---

### 7. What is the difference between `==` and `.equals()` in Java?

> "In Java, `==` is an operator while `.equals()` is a method defined in the `Object` class. For primitive types, `==` compares **actual values**, whereas for objects it compares **memory references** to check whether both variables point to the same object in memory. The `.equals()` method is meant to compare the **actual content or logical equality** of two objects, as overridden in classes like `String` and `Integer`. By default, `Object`'s `.equals()` behaves like `==`, so for custom classes we must override it if we want content comparison. In simple terms, **`==` checks reference equality for objects, while `.equals()` checks content equality.**"

---

## OOPs

### 3. Explain the four pillars of OOP with real-world examples.

> "The four pillars of OOP are **Encapsulation**, **Inheritance**, **Polymorphism**, and **Abstraction**.
>
> - **Encapsulation** means bundling data and methods together and hiding internal fields using `private` access with `public` getters and setters — like a **bank account or ATM**, where you cannot directly edit your balance and must use `withdraw` or `deposit` methods.
> - **Inheritance** means a child class reuses properties and methods of a parent class using `extends` — like **Car and Bike** inheriting `brand` and `speed` from `Vehicle`.
> - **Polymorphism** means one action behaving differently in different situations — such as a single **payment button** supporting UPI, card, or wallet — achieved through method overloading and overriding.
> - **Abstraction** means hiding internal complexity and showing only essential features — like **driving a car** using the steering wheel and pedals without knowing how the engine works inside."

---

### 4. What is the difference between method overloading and method overriding?

> "Method overloading and method overriding are the two ways to achieve polymorphism in Java. **Method overloading** happens within the **same class** when multiple methods have the same name but **different parameter lists**, and it is resolved at compile time, so it is called **compile-time polymorphism**. **Method overriding** happens in a **parent-child relationship** when a subclass redefines a parent method with the **exact same name and parameters**, and it is resolved at runtime based on the actual object type, so it is called **runtime polymorphism**. Also, `private`, `static`, and `final` methods can be overloaded, but they cannot be overridden. In simple terms, **overloading changes the parameters in the same class, while overriding changes the implementation in a subclass.**"

---

### 5. What is the difference between an abstract class and an interface?

> "An abstract class and an interface are both used to achieve abstraction, but they serve slightly different purposes. An **abstract class** can have both abstract and concrete methods, instance variables, constructors, and any access modifier, and a class can extend **only one** abstract class. An **interface** defines a contract of behavior where variables are `public static final` constants by default, methods are `public abstract` (plus `default` and `static` methods since Java 8, and `private` helper methods since Java 9), it has no constructors, and a class can implement **multiple** interfaces. In simple terms, **use an abstract class for an 'is-a' relationship with shared state or code, and use an interface for a 'can-do' capability or multiple inheritance of type.**"

---

### 6. Why does Java not support multiple inheritance through classes?

> "Java does not support multiple inheritance through classes mainly to avoid ambiguity, commonly known as the **Diamond Problem**. If a class `D` extends both `B` and `C`, and both `B` and `C` override a method from parent class `A` with different implementations, the compiler will not know whether `D` should inherit `B`'s version or `C`'s version. It also adds complexity with constructor chaining and duplicate parent fields. To keep the language simple and safe, Java uses **interfaces** instead, allowing a class to implement multiple interfaces; and if two interfaces have the same `default` method in Java 8 or later, the implementing class must explicitly override it to resolve the conflict."

---

## Strings

### 8. Why are `String` objects immutable in Java?

> "`String` objects are immutable in Java, meaning once a `String` is created, its value cannot be changed; any modification creates a new `String` object. The main reason is the **String Constant Pool**, where multiple references share the same string literal to save memory, and immutability prevents one reference from corrupting the value for others. It also provides **security** for sensitive values like URLs, file paths, and class names, makes Strings automatically **thread-safe** without synchronization, and allows **`hashCode` caching** for fast `HashMap` lookups. Java enforces this by marking the `String` class `final` and keeping its internal backing array `private` and `final` without exposing any setter methods."

---

### 9. Differentiate between `String`, `StringBuilder`, and `StringBuffer`.

> "`String`, `StringBuilder`, and `StringBuffer` are all used to work with text in Java, but they differ in mutability, thread safety, and performance. **`String`** is **immutable**, so every modification creates a new object, making it thread-safe but slow for repeated changes like inside loops. **`StringBuilder`** is **mutable** and **not thread-safe**, so it has no synchronization overhead and is the **fastest** option for single-threaded string manipulation. **`StringBuffer`** is also **mutable**, and its methods are **synchronized**, making it thread-safe but slightly slower than `StringBuilder`. In simple terms, **use `String` for fixed values, `StringBuilder` for fast single-threaded updates, and `StringBuffer` when multiple threads modify the same string.**"

---

## Exception Handling

### 10. What is the difference between `final`, `finally`, and `finalize()`?

> "`final` is a **keyword**, `finally` is a **block**, and `finalize()` is a **method**, so they serve completely different roles.
>
> - The **`final`** keyword makes a variable constant, prevents a method from being overridden, or stops a class from being inherited.
> - The **`finally`** block is used with `try-catch` to run cleanup code, such as closing resources, and it executes almost always whether an exception occurs or not.
> - **`finalize()`** is an older method of the `Object` class that the Garbage Collector could invoke before reclaiming an object, but it was unpredictable and is **deprecated for removal since Java 18**, so modern Java recommends **`try-with-resources`** or **`Cleaner`** instead."

---

### 11. What is the difference between checked and unchecked exceptions?

> "**Checked exceptions** are checked by the compiler at **compile time**, while **unchecked exceptions** occur at **runtime** and are not enforced by the compiler. Checked exceptions are subclasses of `Exception` excluding `RuntimeException`, such as `IOException` and `SQLException`; they usually represent recoverable external issues and must be handled with `try-catch` or declared using `throws`. Unchecked exceptions are subclasses of `RuntimeException`, such as `NullPointerException`, `ArithmeticException`, and `ArrayIndexOutOfBoundsException`; they usually indicate programming bugs or logic errors. In simple terms, **checked exceptions force you to handle or declare them before compiling, while unchecked exceptions show up when the program runs.**"

---

### 12. What is the difference between `throw` and `throws`?

> "Both `throw` and `throws` are used in exception handling, but at different places and for different purposes. The **`throw`** keyword is used **inside a method body** to explicitly throw a single exception object when a specific error condition occurs, for example `throw new IllegalArgumentException()`. The **`throws`** keyword is used in the **method signature** to declare one or more exception classes that the method might pass back to its caller, for example `throws IOException, SQLException`. In simple terms, **`throw` actually raises an exception, while `throws` only warns the caller about possible exceptions.**"

---

## Collections

### 13. What is the difference between `ArrayList` and `LinkedList`?

> "`ArrayList` and `LinkedList` both implement the `List` interface, preserve insertion order, and allow duplicates, but they use different internal data structures. **`ArrayList`** is backed by a **dynamic array**, so it gives fast **`O(1)`** random access by index and lower memory overhead, while inserting or deleting in the middle is **`O(n)`** because elements must be shifted. **`LinkedList`** is backed by a **doubly-linked list**, so each node stores extra pointers for `prev` and `next` nodes; random access by index is **`O(n)`**, while insertion and deletion at the ends or via an already-positioned iterator are **`O(1)`**. In simple terms, **`ArrayList` is better for frequent reading and general use, while `LinkedList` helps with frequent head/tail queue operations or iterator-based removals.**"

---

### 14. How does `HashMap` work internally in Java?

> "`HashMap` internally stores key-value pairs in an **array of buckets**, with a default initial capacity of **16** and a load factor of **0.75**, meaning it resizes and doubles its capacity once the **13th entry** is added. When we call `put(key, value)`, `HashMap` computes the key's `hashCode()`, mixes the hash, and finds the bucket index using `(capacity - 1) & hash`; a `null` key always goes to **bucket 0**. If the bucket is empty, the entry is stored there; if another entry already exists in that bucket, that is a **collision**, and `HashMap` compares keys using hash and `.equals()` — updating the value if the key matches or chaining the new node otherwise. Since **Java 8**, if a bucket grows to **8 or more nodes** and the table capacity is at least **64**, that linked list converts into a **Red-Black Tree** to improve worst-case lookup from **`O(n)`** to **`O(log n)`**."

---

## Multithreading

### 15. What is the difference between a process and a thread, and how do you create a thread in Java?

> "A **process** is an independent running program with its own separate memory space and resources, whereas a **thread** is a lightweight unit of execution inside a process. Multiple threads within the same process **share the Heap memory** but have their own **Call Stack**, which makes communication faster and context switching cheaper than between processes.
>
> In Java, there are two main ways to create a thread:
> 1. Extending the **`Thread`** class and overriding its `run()` method.
> 2. Implementing the **`Runnable`** interface (often with a lambda expression) and passing it to a `Thread` object.
>
> In both cases, we call **`start()`** — not `run()` directly — to launch execution on a new thread; and if we need a return value, we can use **`Callable`** with an **`ExecutorService`**. Implementing `Runnable` is usually preferred because Java allows extending only one class."
