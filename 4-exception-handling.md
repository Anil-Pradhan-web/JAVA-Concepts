# Exception Handling in Java — Fresher Interview Notes

Exception handling sirf `try-catch` likhna nahi hai — interviewer jaanna chahta hai ki **error vs exception hierarchy**, **compile-time vs runtime checking**, aur **`finally` ke edge cases** tumhe clear hain ya nahi.

---

## 1. Exception Hierarchy (Visual)

```text
                       Throwable
                      /         \
                  Error        Exception
                 (Serious      /        \
                  JVM issues) /          \
                             /            \
              Checked Exceptions      RuntimeException
              (IOException,           (Unchecked!)
               SQLException,          (NullPointerException,
               ClassNotFoundException) ArithmeticException,
                                       ArrayIndexOutOfBoundsException,
                                       IllegalArgumentException)
```

- **`Error`:** Serious system/JVM-level failures jinko normal code recover nahi kar sakta — e.g., `OutOfMemoryError`, `StackOverflowError`. Inhe generally catch **nahi** karna chahiye.
- **`Exception`:** Application-level problems jo program recover/handle kar sakta hai.

---

## 2. Checked vs Unchecked Exceptions

| Feature | Checked Exception (Compile-time) | Unchecked Exception (Runtime) |
|---|---|---|
| **Compiler check karta hai?** | **Haan!** Handle (`try-catch`) ya declare (`throws`) kiye bina compile nahi hoga. | **Nahi.** Code compile ho jaata hai; runtime pe crash hota hai agar handle na karo. |
| **Parent class** | Direct subclasses of `Exception` (excluding `RuntimeException`). | Subclasses of `RuntimeException` (and `Error`). |
| **Why it happens?** | External/recoverable conditions (file missing, DB down, network issue). | Programming bugs / logic mistakes (null access, divide by 0, bad index). |
| **Examples** | `IOException`, `FileNotFoundException`, `SQLException`, `InterruptedException`, `ClassNotFoundException` | `NullPointerException`, `ArithmeticException`, `ArrayIndexOutOfBoundsException`, `NumberFormatException`, `ClassCastException` |

**Quick rule to remember:**
- `Exception` (but NOT `RuntimeException`) → **Checked**
- `RuntimeException` (and its children) → **Unchecked**

**Interview question:** *"Custom checked vs custom unchecked exception kaise banate hain?"*
- Checked: `class InvalidOrderException extends Exception { ... }`
- Unchecked: `class InvalidOrderException extends RuntimeException { ... }`

---

## 3. `try-catch-finally`

```java
try {
    int result = 10 / 0; // risky code
} catch (ArithmeticException e) {
    System.out.println("Cannot divide by zero: " + e.getMessage());
} catch (Exception e) {
    System.out.println("Fallback handler");
} finally {
    System.out.println("Cleanup runs always!");
}
```

### Key Rules Interviewers Ask
1. **Valid combinations:**
   - `try + catch` (valid)
   - `try + finally` (valid — cleanup hoga, exception upar propagate hoga)
   - `try + catch + finally` (valid)
   - Sirf `try` akela → **compile error!**
2. **Multiple `catch` ordering:** Hamesha **specific (child) pehle**, **general (parent) baad mein**.
   - Agar `catch (Exception e)` pehle likh diya aur `catch (ArithmeticException e)` baad mein → **compile error (unreachable catch block)**.
3. **Multi-catch (Java 7+):** Ek hi block mein unrelated exceptions:
   ```java
   catch (IOException | SQLException e) { ... }
   ```
   *(Parent aur child dono ek multi-catch mein nahi likh sakte — e.g. `Exception | ArithmeticException` invalid hai.)*
4. **Kya `finally` HAMESHA execute hota hai?**
   - Almost always **yes** — chahe exception aaye ya na aaye, chahe `try`/`catch` mein `return` likha ho!
   - **Rare cases jab `finally` nahi chalta:**
     1. `System.exit(0)` call ho gaya ho.
     2. JVM crash / fatal error / power off.
     3. Daemon thread kill ho jaaye / `try` mein infinite loop ho.
5. **Classic `return` in `try` vs `finally` trap:**
   ```java
   static int test() {
       try {
           return 1;
       } finally {
           return 2; // overrides try's return value!
       }
   }
   // Output: 2  (Bad practice — real code mein finally mein return mat likho!)
   ```
   Ek aur twist:
   ```java
   static int test2() {
       int x = 1;
       try {
           return x; // value 1 already capture ho chuki hai!
       } finally {
           x = 2;    // primitive local var change se return value nahi badlegi
       }
   }
   // Output: 1
   ```

### Modern Upgrade: `try-with-resources` (Java 7+)
File, Socket, DB Connection jaise resources close karne ke liye `finally` mein manual `close()` likhne ki zaroorat nahi — class `AutoCloseable` implement karti ho toh automatically close ho jaati hai (even if exception aaye):

```java
try (BufferedReader br = new BufferedReader(new FileReader("data.txt"))) {
    System.out.println(br.readLine());
} catch (IOException e) {
    System.out.println("Error reading file");
}
// br.close() automatically called!
```

---

## 4. `throw` vs `throws`

| Feature | `throw` | `throws` |
|---|---|---|
| **Purpose** | Actually **ek exception object throw** karne ke liye (explicitly). | Method signature mein **declare** karne ke liye ki ye method ye exception(s) throw kar sakta hai (caller ko warn karta hai). |
| **Kahan use hota hai?** | Method **body** ke andar. | Method **signature** ke saath. |
| **Kitne exceptions?** | Ek baar mein **1** exception object (`throw new ...`). | Comma-separated **multiple** exception classes (`throws IOException, SQLException`). |
| **Followed by** | Exception **instance (object)**. | Exception **class name(s)**. |

```java
// throws = declaration in method signature
static void checkAge(int age) throws IllegalArgumentException {
    if (age < 18) {
        // throw = actually throwing the exception object
        throw new IllegalArgumentException("Age must be 18+");
    }
    System.out.println("Eligible");
}
```

**Tip:** `throws` sirf **checked exceptions** ke liye compiler force karta hai; unchecked ke liye optional hai.

---

## 5. `final` vs `finally` vs `finalize()`

Ye sabse classic fresher rapid-fire question hai — crisp aur seedha answer dena:

| Term | Kya hai? | Purpose |
|---|---|---|
| **`final`** | **Keyword** (modifier) | Variable ko constant banata hai, method ko override hone se rokta hai, aur class ko inherit hone se rokta hai. |
| **`finally`** | **Block** (used with `try`) | Cleanup code run karne ke liye (closing streams/connections) — exception aaye ya na aaye, almost always chalta hai. |
| **`finalize()`** | **Method** (in `java.lang.Object`) | Garbage Collector object ko reclaim karne se pehle ise call kar sakta tha — cleanup ke liye purane Java mein use hota tha. |

**Important Modern Java Note (Bonus points in interview!):**
- **`Object.finalize()` ko Java 9 mein deprecated aur Java 18 (JEP 421) mein deprecated for removal mark kar diya gaya hai.**
- Kyun? Unpredictable execution (kab chalega ya chalega bhi ya nahi — koi guarantee nahi), performance slow, security aur object resurrection bugs.
- **Ab kya use karte hain?**
  1. **`try-with-resources`** (`AutoCloseable` / `Closeable`) — preferred!
  2. **`java.lang.ref.Cleaner`** / `PhantomReference` — agar GC-triggered safety-net cleanup sach mein chahiye.

---

## Quick Fresher Interview Qs
- *"Kya `catch` block ke bina `try` chalega?"* — Haan, agar `finally` ya `try-with-resources` ho.
- *"Ek `try` ke saath kitne `catch` aur kitne `finally`?"* — Multiple `catch`, par max **1** `finally`.
- *"`NoClassDefFoundError` vs `ClassNotFoundException`?"* — `ClassNotFoundException` **checked exception** hai (e.g., `Class.forName("...")` ko class nahi mili). `NoClassDefFoundError` **Error** hai (compile time pe class thi, runtime pe classpath se missing hai).
