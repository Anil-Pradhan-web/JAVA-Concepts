# Java Basics — Fresher Interview Notes

Ye saare foundational concepts hain jinse almost har Java interview start hota hai. Interviewer check karta hai ki tum sirf syntax yaad karke aaye ho ya actually samajhte ho code behind the scenes kaise chalta hai.

---

## 1. JDK vs JRE vs JVM

Teeno nested boxes ki tarah hote hain:

```text
+-----------------------------------------------------+
|  JDK (Java Development Kit)                         |
|  = JRE + Dev Tools (javac, javadoc, jdb, jar, ...)  |
|                                                     |
|  +-----------------------------------------------+  |
|  |  JRE (Java Runtime Environment)               |  |
|  |  = JVM + Core Libraries (rt.jar / modules)    |  |
|  |                                               |  |
|  |  +-----------------------------------------+  |  |
|  |  |  JVM (Java Virtual Machine)             |  |  |
|  |  |  Bytecode (.class) execute karta hai    |  |  |
|  |  +-----------------------------------------+  |  |
|  +-----------------------------------------------+  |
+-----------------------------------------------------+
```

| Term | Kya hai? | Kab chahiye? |
|---|---|---|
| **JVM** | Virtual machine jo `.class` (bytecode) ko load, verify aur execute karta hai. Memory (Heap/Stack) aur GC bhi yahi manage karta hai. | Har Java program run karne ke liye (internal part). |
| **JRE** | JVM + standard Java libraries (jaise `java.lang`, `java.util`) — sirf program **run** karne ke liye. | End-user ko code run karne ke liye (JDK 8 tak separate milta tha). |
| **JDK** | JRE + development tools (`javac` compiler, debugger, profiler, `jar`). | Developers ko code **write + compile + run** karne ke liye. |

**Interview points:**
- **JVM platform-dependent hota hai**, kyunki Windows, Linux aur macOS ke liye alag JVM binaries hoti hain. Bytecode platform-independent hota hai.
- **JDK 11 se alag standalone JRE download nahi aata.** Oracle/OpenJDK sirf JDK dete hain; agar minimal runtime image chahiye toh `jlink` tool se bana sakte ho.
- Interview mein bolna: *"JDK is for development, JRE is for running, and JVM is the engine that actually executes bytecode."*

---

## 2. Platform Independence (WORA)

Java ka famous rule hai: **WORA — Write Once, Run Anywhere.**

C/C++ mein compiler seedha OS-specific machine code (`.exe` etc.) banata hai, jo dusre OS pe nahi chalta. Java mein beech mein **Bytecode** aata hai:

```text
Hello.java  --[javac]-->  Hello.class (Bytecode)
                                |
              +-----------------+-----------------+
              |                 |                 |
         Windows JVM        Linux JVM         macOS JVM
              |                 |                 |
        Windows Machine   Linux Machine     macOS Machine
            Code              Code              Code
```

- Tum `Hello.java` ek baar compile karte ho → `Hello.class` (bytecode) banta hai.
- Ye bytecode kisi specific CPU/OS ka nahi hota; JVM usse apne host OS ke native machine code mein convert (interpret + **JIT compile**) karta hai.
- **Common trap question:** *"Is Java 100% platform independent?"*
  - Answer: Java **code/bytecode** platform-independent hai, lekin **JVM platform-dependent** hai. Saath hi agar koi OS-specific native library (`JNI`) use ho rahi ho, toh wo part platform-dependent ho jaata hai.

---

## 3. Stack vs Heap Memory

Jab Java program run hota hai, JVM memory ko main do runtime areas mein divide karke samjha jaata hai: **Stack** aur **Heap** (plus Metaspace for class metadata/static info in Java 8+).

```text
       STACK (per thread)                    HEAP (shared across threads)
+------------------------------+      +------------------------------------+
| main() frame                 |      |                                    |
|   int x = 10                 |      |   Student@1a2b { name = "Anil" }   |
|   Student s = 1a2b  ---------+----->|                                    |
+------------------------------+      |   String "Anil" (SCP inside Heap)  |
| printName() frame            |      +------------------------------------+
|   String n = ...             |
+------------------------------+
```

| Feature | Stack Memory | Heap Memory |
|---|---|---|
| **Kya store hota hai?** | Method call frames, local primitive variables (`int`, `boolean`), aur object **references** (addresses). | Saare **objects** (`new Student()`), arrays, aur instance variables. |
| **Lifetime** | LIFO order; method khatam hote hi uska frame automatically pop/free ho jaata hai. | Jab tak object reachable hai tab tak zinda; unreachable hone pe **Garbage Collector** clean karta hai. |
| **Sharing / Thread-safety** | Har thread ka apna alag Stack hota hai → **thread-safe**. | Saare threads ek hi Heap share karte hain → thread-safe **nahi** (synchronization chahiye). |
| **Speed & Size** | Bahut fast, size chhota (fixed/limited). | Stack se slow (GC overhead + pointer chase), size bada. |
| **Full hone pe Error** | `StackOverflowError` (jaise infinite recursion). | `OutOfMemoryError: Java heap space`. |

**Quick intuition:** `Student s = new Student();`
- `s` (reference variable) agar method ke andar likha hai → **Stack** mein.
- `new Student()` (actual object + uske fields) → **Heap** mein.

---

## 4. `==` vs `.equals()`

Fresher interviews ka top favourite question.

- **`==` (Operator):**
  - Primitives (`int`, `char`, `double`) ke liye **actual value** compare karta hai.
  - Objects (reference types) ke liye **memory reference / address** compare karta hai (kya dono same object ko point kar rahe hain?).
- **`.equals()` (Method of `Object` class):**
  - Object ka **content / logical equality** compare karne ke liye use hota hai — *provided class ne `.equals()` override kiya ho*.
  - Default `Object.equals()` internally `this == obj` hi karta hai! `String`, `Integer`, `List`, etc. ne ise override kiya hua hai.

```java
String a = new String("java");
String b = new String("java");

System.out.println(a == b);       // false (Heap mein do alag objects)
System.out.println(a.equals(b));  // true  (String ne content compare karne ke liye override kiya)

String c = "java";
String d = "java";
System.out.println(c == d);       // true  (dono SCP ke same literal ko point kar rahe)
```

**Tricky fresher questions:**
1. **Custom class ke liye `.equals()` override nahi kiya toh?**
   ```java
   Student s1 = new Student(1, "Anil");
   Student s2 = new Student(1, "Anil");
   s1.equals(s2); // false! Kyunki Object class ka default equals() == hi karta hai.
   ```
2. **Integer caching trap:**
   ```java
   Integer x = 100, y = 100;
   Integer p = 200, q = 200;
   System.out.println(x == y); // true  (-128 to 127 cached rehta hai)
   System.out.println(p == q); // false (cache ke bahar naye objects bante hain)
   ```
   Lesson: wrapper classes (`Integer`, `Long`, etc.) aur `String` ko hamesha `.equals()` se compare karo, `==` se nahi!
3. **Null-safe check:** `str.equals("admin")` agar `str == null` hua toh `NullPointerException` dega. Safe way: `"admin".equals(str)` → `false`.

---

## 5. Keywords: `static`, `final`, `this`, `super`

### `static` — "Class ko belong karta hai, object ko nahi"
- **Static variable:** Saare objects ke beech ek hi shared copy hoti hai (e.g., `static String college = "IIT"`). Class load hote hi memory milti hai (object banana zaroori nahi).
- **Static method:** Class name se seedha call hota hai (`Math.max(2, 5)`). Iske andar **instance variables** ya `this` / `super` directly access **nahi** kar sakte, kyunki static context mein koi specific object exist nahi karta.
- **Static block:** Class load hone par ek baar execute hota hai (pehle `main()` se bhi pehle). Static initialization ke liye useful.
- **Static nested class:** Outer class ke object ke bina create ho sakti hai.
- **Bonus trap:** Static methods **override nahi hote**, **hide** hote hain (compile-time reference type ke basis pe call hote hain).

### `final` — "Ab change nahi hoga"
| Kahan lagaya? | Matlab |
|---|---|
| **Variable** | Value sirf **ek baar** assign hogi (constant). *Trap:* `final List<String> list = new ArrayList<>();` mein `list` ko naya object reassign nahi kar sakte, par `list.add("hi")` chalega! |
| **Method** | Subclass is method ko **override nahi** kar sakti. |
| **Class** | Koi bhi class ise **extend (inherit) nahi** kar sakti (e.g., `String`, `Integer`). |

*(Note: Constructor `final` nahi ho sakta, aur abstract class/method ke saath `final` invalid hai — contradiction.)*

### `this` — "Current object ka reference"
1. Local variable aur instance variable ka naam same hone par conflict resolve karta hai: `this.name = name;`
2. Current class ke dusre method ko call karne ke liye (implicitly bhi hota hai).
3. **Constructor chaining (`this()`):** Same class ke dusre constructor ko call karta hai. **Rule:** `this()` constructor ki **first statement** honi chahiye.
4. Current object ko kisi method/constructor mein argument ke taur pe pass karne ya return karne ke liye.

### `super` — "Immediate parent class ka reference"
1. Parent class ka hidden variable access karne ke liye: `super.count`.
2. Overridden parent method call karne ke liye: `super.display()`.
3. Parent class ka constructor call karne ke liye: `super(args)`. **Rule:** Ye bhi constructor ki **first statement** honi chahiye.

**Ek tricky combo rule:**
- Ek constructor ke andar `this()` aur `super()` **dono ek saath nahi** aa sakte, kyunki dono ko first line pe hona mandatory hai!
- Agar tum khud `super()` ya `this()` nahi likhte, Java compiler constructor ki pehli line mein automatically no-arg `super();` insert kar deta hai.

```java
class Parent {
    int x = 10;
    Parent(int x) { this.x = x; }
    void show() { System.out.println("Parent: " + x); }
}

class Child extends Parent {
    int x = 20;

    Child() {
        this(30); // same class ka parameterized constructor (1st line)
    }

    Child(int x) {
        super(x); // parent constructor (1st line)
    }

    void display() {
        System.out.println("Local/Child x: " + this.x);  // 20
        System.out.println("Parent x: " + super.x);      // 30
        super.show();                                    // Parent: 30
    }
}
```

---

