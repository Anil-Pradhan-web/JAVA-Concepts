# Access Modifiers in Java — Fresher Interview Notes

Chhota topic hai, par interviews mein table aur **`protected` wala twist** almost confirm poocha jaata hai. Ek baar table pakka kar liya toh free marks hain!

---

## 1. Access Modifiers Visibility Table

| Modifier | Same Class | Same Package (Subclass) | Same Package (Non-Subclass) | Diff Package (Subclass) | Diff Package (Non-Subclass) |
|---|:---:|:---:|:---:|:---:|:---:|
| **`public`** | Yes | Yes | Yes | Yes | Yes |
| **`protected`** | Yes | Yes | Yes | **Yes\*** | No |
| **`default`** *(package-private)* | Yes | Yes | Yes | No | No |
| **`private`** | Yes | No | No | No | No |

**Strictest → Most open order:**
```text
private  <  default (no keyword)  <  protected  <  public
```

*(Note: **`default` naam ka koi access modifier keyword nahi hota** — jab tum kuch nahi likhte tab wo package-private / default access hota hai. Java 8 ka `default` keyword sirf interface ke concrete methods ke liye hota hai!)*

---

## 2. Har Modifier ka Quick Use

- **`private`:** Sirf same class ke andar accessible. **Encapsulation** ka base — fields ko `private` rakho; helper methods jo bahar nahi dikhane, unhe `private` rakho. Constructors ko `private` banakar Singleton / utility class banate hain.
- **`default` (package-private):** Sirf same package ke classes use kar sakte hain. Package ke internal implementation details ke liye.
- **`protected`:** Same package mein sabko + alag package ki sirf **subclass** ko accessible (inheritance ke through).
- **`public`:** Kahin se bhi accessible — public API methods, `main()`, constants.

---

## 3. Top Interview Traps (Zaroor Yaad Rakhna!)

### Trap 1: `protected` in a Different Package (`Yes*` ka matlab)
Different package ki subclass mein `protected` member **sirf subclass ke reference (ya direct inheritance)** ke through access ho sakta hai — **parent ke reference ke through nahi!**

```java
// Package p1
package p1;
public class Parent {
    protected int x = 10;
}

// Package p2
package p2;
import p1.Parent;

public class Child extends Parent {
    void test() {
        System.out.println(x);         // OK (inherited)

        Child c = new Child();
        System.out.println(c.x);       // OK (child reference)

        Parent p = new Parent();
        System.out.println(p.x);       // COMPILE ERROR!

        Parent p2 = new Child();
        System.out.println(p2.x);      // COMPILE ERROR! (reference type Parent hai!)
    }
}
```

### Trap 2: Top-Level Classes pe Kaunse Modifiers Allowed Hain?
- Top-level class sirf **`public`** ya **`default`** (package-private) ho sakti hai.
- Top-level class **`private`** ya **`protected`** **nahi** ho sakti (compile error!). *(Inner/nested classes `private` ya `protected` ho sakti hain.)*
- Ek `.java` file mein max **1 `public` top-level class** ho sakti hai, aur file ka naam usi class ke exact naam ka hona chahiye.

### Trap 3: Method Overriding aur Visibility
Child class overridden method ka access modifier **zyada restrictive nahi** kar sakti — same ya wider rakhna padega:
- Parent `protected` → Child `protected` or `public` (**OK**).
- Parent `public` → Child `protected` or `default` (**Compile Error!**).
- Reason: Polymorphism mein `Parent p = new Child(); p.method();` agar Parent pe allowed tha toh Child pe achanak block nahi ho sakta (Liskov Substitution intuition).

### Trap 4: Local Variables
Method ke andar ke local variables pe **koi bhi access modifier** (`public`, `private`, `protected`) nahi lag sakta — unka scope sirf us method/block tak hota hai. (Sirf `final` chal sakta hai.)

### Trap 5: Interfaces
- Interface ke fields implicitly **`public static final`** hote hain.
- Interface ke abstract/`default`/`static` methods implicitly **`public`** hote hain (Java 9+ mein helper `private` methods allowed hain).
