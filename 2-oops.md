# OOPs in Java — Sabse Important Interview Topic

Freshers ke liye Core Java interview ka **50% weightage** akele OOPs se aa jaata hai. Sirf definition bolna kaafi nahi — interviewer expect karta hai ki tum **real-life example + chhota code logic + why it matters** teeno bata pao.

---

## 1. The 4 Pillars of OOPs

### A. Encapsulation — *Data hiding + controlled access*
Data (fields) ko ek capsule (class) ke andar bundle karna aur unhe `private` rakh kar sirf `public` getters/setters se control mein access dena.

- **Real-life example:** **ATM / Bank Account.** Tum direct bank ke database mein jaake `balance = 1000000` nahi kar sakte. Tum sirf `withdraw()` ya `deposit()` method use kar sakte ho, jo pehle PIN aur valid amount check karta hai.
- **Benefit:** Validation laga sakte ho, internal representation kabhi bhi change kar sakte ho bina bahar ka code tode, aur read-only/write-only fields bana sakte ho.

```java
class BankAccount {
    private double balance; // direct access blocked

    public double getBalance() {
        return balance;
    }

    public void deposit(double amount) {
        if (amount > 0) {
            balance += amount;
        }
    }
}
```

### B. Inheritance — *IS-A relationship & code reuse*
Ek child class (subclass) parent class (superclass) ke properties aur methods inherit karti hai using `extends`.

- **Real-life example:** **Vehicle → Car / Bike.** Har Car aur Bike mein `brand`, `speed`, `start()` common hain; Car mein extra `airConditioner` ho sakta hai.
- **Benefit:** Code duplication kam hota hai aur runtime polymorphism possible hota hai.
- **Java rule:** Har class (directly ya indirectly) **`java.lang.Object`** class ko extend karti hai — isliye `toString()`, `equals()`, `hashCode()` har object ke paas milte hain.
- **What is NOT inherited?** `private` members (accessible nahi hote directly) aur **constructors** (call kiye ja sakte hain via `super()`, inherit nahi hote).
- **Note:** Java supports **Single, Multilevel, Hierarchical** inheritance via classes. **Multiple & Hybrid** class inheritance supported nahi hai (interfaces se achieve karte hain).

### C. Polymorphism — *One name, many forms*
Same method/action alag-alag context mein alag behaviour de sakta hai.

- **Real-life example:** **Ek person** office mein Employee hai, ghar pe Son/Daughter, aur cricket field pe Bowler — insaan ek, roles alag. Ya **UPI Pay button**: PhonePe, GPay, Paytm — action ek ("pay"), internal handling alag.
- **Two types in Java:**
  1. **Compile-time Polymorphism (Static Binding):** Method **Overloading** — compiler decide karta hai kaunsa method call hoga arguments dekh kar.
  2. **Runtime Polymorphism (Dynamic Binding / Dynamic Method Dispatch):** Method **Overriding** — JVM runtime pe actual **object type** dekh kar decide karta hai kaunsa method chalega.

```java
class Payment {
    void pay() { System.out.println("Generic payment"); }
}
class UpiPayment extends Payment {
    @Override
    void pay() { System.out.println("Paying via UPI"); }
}
class CardPayment extends Payment {
    @Override
    void pay() { System.out.println("Paying via Card"); }
}

Payment p = new UpiPayment(); // parent ref, child object (upcasting)
p.pay(); // "Paying via UPI" (decided at runtime!)
```

### D. Abstraction — *Hide complexity, show only essentials*
User ko sirf **kya** karna hai wo dikhana, **kaise** ho raha hai uski internal complexity chhupa dena.

- **Real-life example:** **Car drive karna.** Tumhe sirf accelerator, brake, steering pata hona chahiye — engine ke andar fuel injection aur combustion kaise ho raha hai wo jaanna zaroori nahi.
- **Java mein kaise achieve karte hain?**
  - **Abstract Class** (0% to 100% abstraction)
  - **Interface** (contract/pure capability — Java 8 ke baad `default`/`static` methods aur Java 9 mein `private` methods bhi allow ho gaye).

### Classic Interview Confusion: Abstraction vs Encapsulation
| Abstraction | Encapsulation |
|---|---|
| **Design level** concept ("kya dikhana hai"). | **Implementation level** concept ("data kaise protect karna hai"). |
| Complexity hide karta hai using abstract class / interface. | Data/state hide karta hai using `private` + getters/setters. |
| Example: `List` interface — tum `.add()` use karte ho bina array resizing jaane. | Example: `BankAccount` ka `private balance`. |

---

## 2. Method Overloading vs Method Overriding

| Feature | Method Overloading | Method Overriding |
|---|---|---|
| **Polymorphism Type** | Compile-time (static binding) | Runtime (dynamic binding) |
| **Kahan hota hai?** | Same class mein (ya subclass mein naye params ke saath). | Parent–Child (inheritance) relationship mein. |
| **Method Name** | Same | Same |
| **Parameters** | **Must be different** (number, type, ya order). | **Must be exact same.** |
| **Return Type** | Sirf return type change karke overload **nahi** kar sakte (compile error). | Same ya **covariant** (child return type allowed, e.g., Parent returns `Animal`, Child returns `Dog`). |
| **Access Modifier** | Koi restriction nahi. | More restrictive **nahi** kar sakte (`public` ko `protected` nahi bana sakte). |
| **Checked Exceptions** | Koi restriction nahi. | Naya ya broader checked exception throw **nahi** kar sakte (same, narrower, ya none chalega). |
| **`private` / `static` / `final`** | Overload kar sakte ho. | **Override nahi kar sakte.** (`static` ke case mein **method hiding** hota hai.) |
| **`@Override` annotation** | Use nahi hota. | Recommend kiya jaata hai — typo pe compile-time error pakad leta hai. |

**Tricky interview questions:**
1. **Can we overload `main()`?** — **Haan!** Par JVM hamesha sirf `public static void main(String[] args)` ko hi entry point maanta hai.
2. **Can we override a `static` method?** — **Nahi.** Agar child same signature ka static method likhe toh wo **method hiding** hai — compile-time **reference type** ke basis pe call hota hai, object type pe nahi!
   ```java
   class A { static void hi() { System.out.println("A"); } }
   class B extends A { static void hi() { System.out.println("B"); } }
   A obj = new B();
   obj.hi(); // "A" (NOT "B"!)
   ```
3. **Method Overloading + Type Promotion trap:** `int` exact match na mile toh compiler widened type (`long`, `float`, `double`) dhoondhta hai, phir autoboxing (`Integer`), phir varargs (`int...`).

---

## 3. Abstract Class vs Interface

| Feature | Abstract Class | Interface |
|---|---|---|
| **Purpose / Relation** | **IS-A** relationship + common base state/code (`Dog extends Animal`). | **CAN-DO** capability / contract (`Bird implements Flyable`). |
| **Inheritance** | Class sirf **1** abstract class extend kar sakti hai. | Class **multiple** interfaces implement kar sakti hai. |
| **Variables** | Normal, `static`, `final`, non-final, koi bhi access modifier. | By default **`public static final`** (constants only). |
| **Methods** | Abstract + concrete (normal) methods dono. | By default `public abstract`. **Java 8+:** `default` aur `static` methods allowed. **Java 9+:** `private` helper methods allowed. |
| **Constructors** | **Haan, hota hai!** (Direct `new` se instantiate nahi hota, par child class ke `super()` ke through call hota hai.) | **Nahi** hota. |
| **Access Modifiers** | `private`, `protected`, default, `public` sab allowed. | Methods mostly `public` (Java 9+ `private` helpers allowed). |
| **Speed** | Slightly faster (historically). | Minimal difference in modern JVMs (interface dispatch). |

**Kab kya choose karein? (Interview golden line)**
- Use **Abstract Class** jab related classes ke beech **shared state (fields), constructors, ya common implementation** share karna ho (e.g., `AbstractShape` with `color` field).
- Use **Interface** jab unrelated classes ko ek **common behavior/contract** dena ho ya multiple inheritance chahiye (e.g., `Comparable`, `Serializable`, `Runnable`, `List`).

**Common trap:** *"Kya abstract class mein 0 abstract methods ho sakte hain?"* — **Haan!** Aisi class ko instantiate karne se rokne ke liye `abstract` mark kiya ja sakta hai.
*"Kya abstract class ke paas constructor hota hai agar uska object nahi ban sakta?"* — **Haan**, kyunki jab child class ka object banta hai, parent abstract class ke fields initialize karne ke liye `super()` call hota hai.

---

## 4. Constructors

Constructor ek special block hai jo **object create hone par (`new`) automatically call hota hai** — iska kaam object ko **initialize** karna hota hai.

**Basic rules:**
- Naam **exact same** as class name.
- Koi **return type nahi** hota — `void` bhi nahi! (Agar `void` laga diya toh wo normal method ban jaayega, constructor nahi.)
- `static`, `final`, `abstract` nahi ho sakta.
- Access modifiers (`public`, `private`, `protected`, default) allowed hain (`private` constructor **Singleton** pattern aur utility classes like `Math` mein use hota hai).

**Types of Constructors:**
1. **Default Constructor:** Agar class mein tum koi constructor na likho, compiler khud ek no-arg constructor daal deta hai (`Student() {}`).
   - **Trap:** Jaise hi tumne **koi bhi** parameterized constructor likha, compiler default no-arg constructor **nahi** deta! `new Student()` phir compile error dega.
2. **No-Arg Constructor:** Tum khud bina parameters wala constructor likhte ho.
3. **Parameterized Constructor:** Object creation ke time hi custom values pass karne ke liye.
4. **Copy Constructor (manual in Java):** C++ ki tarah built-in copy constructor Java mein nahi hota, par tum ek constructor likh sakte ho jo same class ka object argument le:
   ```java
   class Student {
       String name;
       Student(String name) { this.name = name; }
       Student(Student other) { this.name = other.name; } // copy constructor
   }
   ```

**Constructor Chaining:**
- Same class ke dusre constructor ko call karo: `this(...)`
- Parent class ke constructor ko call karo: `super(...)`
- **Order of execution:** Parent constructor pehle chalta hai, phir child constructor!
  ```text
  new Child() --> Child() calls super() --> Parent() finishes --> Child() body runs
  ```

---

## 5. Multiple Inheritance Java mein kyun nahi hota? (via Classes)

Multiple inheritance matlab ek class **do parent classes** ko simultaneously extend kare: `class C extends A, B`. Java ne classes ke liye ye disallow kiya hai.

### Main Reason: The Diamond Problem (Ambiguity)

```text
          A   (has method show())
        /   \
       B     C   (dono ne show() override kiya)
        \   /
          D      (ab D.show() mein B wala chale ya C wala?!)
```

Agar `D` class `B` aur `C` dono ko extend kare, aur dono ke paas alag implementation ka `show()` method ho, toh compiler aur JVM ko pata hi nahi chalega ki `new D().show()` par **`B.show()`** chalana hai ya **`C.show()`**. Saath hi constructor chaining aur duplicate parent fields (state ambiguity) bhi design ko messy aur bug-prone bana dete hain.

### Java ka Solution: Interfaces!
Java mein ek class **multiple interfaces** implement kar sakti hai: `class SmartPhone implements Camera, MusicPlayer`.

- **Java 8 se pehle:** Interfaces mein sirf abstract methods hote the (koi body nahi), toh koi conflict hi nahi tha — implementing class khud body deti thi.
- **Java 8 ke baad (important interview follow-up!):** Interfaces mein **`default` methods** aa gaye. Ab agar do interfaces `A` aur `B` dono mein same `default void show()` ho aur class `D implements A, B` kare, toh **compile error** aata hai!
  - Fix: `D` ko `show()` **khud override** karna padta hai (aur chaahe toh `A.super.show()` ya `B.super.show()` call kar sakta hai).

```java
interface A { default void show() { System.out.println("From A"); } }
interface B { default void show() { System.out.println("From B"); } }

class D implements A, B {
    @Override
    public void show() {
        A.super.show(); // explicitly choose A (ya apna logic likho)
    }
}
```

**Interview summary line:** *"Java doesn't support multiple inheritance with classes to avoid ambiguity (Diamond Problem) and state/constructor complexity, while keeping the language simple. It achieves multiple inheritance of type/behavior cleanly using interfaces."*

---

## Quick Extra OOPs Concepts Jo Interviewer Pooch Sakta Hai
- **IS-A vs HAS-A:** Inheritance = IS-A (`Dog extends Animal`). Composition/Aggregation = HAS-A (`Car` has an `Engine`). Industry mein *"Favor composition over inheritance"* follow hota hai kyunki tight coupling kam hoti hai.
- **Coupling & Cohesion:** Low coupling (classes kam dependent) aur high cohesion (ek class ek hi clear kaam kare) — good design.
- **Upcasting vs Downcasting:**
  - `Animal a = new Dog();` → Upcasting (safe, implicit).
  - `Dog d = (Dog) a;` → Downcasting (explicit; agar `a` actually `Dog` nahi tha toh runtime pe `ClassCastException`! Isliye `instanceof` se check karo).
