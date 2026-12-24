# Strings in Java — Fresher Interview Notes

Strings Java mein har project aur har coding round mein use hote hain. Interviewers mostly is baat pe focus karte hain ki tumhe **memory model (SCP)** aur **mutability trade-offs** samajh aate hain ya nahi.

---

## 1. String Immutable Kyun Hai?

**Immutable** matlab: ek baar `String` object ban gaya, toh uski internal value **kabhi change nahi** ho sakti.

```java
String s = "Hello";
s.concat(" World");
System.out.println(s); // "Hello" (original change nahi hua!)

s = s.concat(" World");
System.out.println(s); // "Hello World" (s ab naye String object ko point kar raha hai)
```

*Dhyan do:* Variable `s` reassign ho gaya — par purana `"Hello"` object wahi ka wahi (unchanged) raha!

### 5 Main Reasons Why `String` Is Immutable in Java

1. **String Constant Pool (Memory Saving):**
   Agar 10 variables `"India"` literal use karein, Java un sabko **ek hi pooled object** share karwa deta hai. Agar `String` mutable hota aur ek reference ne `"India"` ko `"Bharat"` kar diya hota, toh baaki 9 jagah silently corrupt ho jaata!
2. **Security:**
   Database URLs, usernames, file paths, network hosts, aur class names (`Class.forName(...)`) sab `String` hote hain. Agar mutable hota toh check hone ke baad koi dusra thread usse modify karke unauthorized access le sakta tha.
3. **Thread-Safety (Free of Cost):**
   Immutable object ko multiple threads bina `synchronized` ke safely share aur read kar sakte hain — koi race condition nahi.
4. **HashCode Caching (Fast `HashMap` / `HashSet`):**
   `String` apna `hashCode()` calculate karke cache kar leta hai. Value kabhi change nahi hoti, isliye `HashMap` keys ke liye `String` bahut fast aur safe hota hai (bucket kabhi lose nahi hota).
5. **Class Loading Safety:**
   ClassLoader class names as `String` pass karta hai — immutability guarantee karti hai ki load hone wali class wahi hai jo request ki gayi thi.

**How does Java keep `String` immutable?**
- `String` class **`final`** hai (koi subclass override karke behavior break nahi kar sakti).
- Internal value array **`private final`** hai (Java 8 tak `char[]`, **Java 9+ Compact Strings / JEP 254** se `byte[]` + coder flag — Latin-1 characters sirf 1 byte/char lete hain, baaki UTF-16).
- Koi setter/mutator method expose nahi hai; `substring()`, `replace()`, `toUpperCase()` hamesha **naya String** return karte hain.

**Quick fresher bonus question:** *"Passwords ke liye `String` ki jagah `char[]` kyun prefer karte hain?"*
- Answer: `String` SCP/Heap mein GC hone tak pada rehta hai (memory dump mein leak ho sakta hai). `char[]` ko use karne ke baad manually `'\0'` se overwrite (wipe) kar sakte ho!

---

## 2. String Constant Pool (SCP)

String Constant Pool (SCP) **Heap memory ke andar** ek special memory area hai *(Java 7 se pehle PermGen mein tha, Java 7+ se Heap mein move ho gaya taaki GC unused interned strings ko clean kar sake)*.

```text
   STACK                          HEAP
+---------+     +--------------------------------------+
| s1 -----+---->|       String Constant Pool (SCP)     |
| s2 -----+---->|        +------------------+          |
+---------+     |        |     "hello"      |          |
                |        +------------------+          |
                |                  ^                   |
                |                  | (reused if needed)|
| s3 -----+---->|   new String("hello")  [Heap obj]    |
+---------+     +--------------------------------------+
```

```java
String s1 = "hello";              // SCP mein "hello" banega
String s2 = "hello";              // SCP mein already hai -> reuse (no new object)
String s3 = new String("hello");  // Heap mein naya object (plus SCP check)

System.out.println(s1 == s2);      // true  (same SCP reference)
System.out.println(s1 == s3);      // false (SCP vs normal Heap object)
System.out.println(s1.equals(s3)); // true  (same content)
```

### Classic Interview Output Question: Kitne Objects Bane?
```java
String a = new String("java");
```
- **2 objects** (agar `"java"` pehle se SCP mein nahi tha):
  1. `"java"` literal **SCP** mein.
  2. `new String("java")` **Heap** mein.
- **1 object** (agar `"java"` pehle se SCP mein present tha): sirf Heap wala naya object.

### `intern()` method
`s3.intern()` SCP mein check karta hai: agar same content wala String already pool mein hai toh uska **SCP reference** return karta hai; nahi hai toh pool mein add karke return karta hai.
```java
String s1 = "hello";
String s3 = new String("hello");
String s4 = s3.intern();

System.out.println(s1 == s4); // true!
```

### Compile-time vs Runtime Concatenation Trap
```java
String a = "ja" + "va";      // compile-time constant -> "java" (SCP)
String b = "java";           // SCP
System.out.println(a == b);  // true!

String x = "ja";
String c = x + "va";         // runtime concatenation -> naya Heap object!
System.out.println(b == c);  // false!
```

---

## 3. `String` vs `StringBuilder` vs `StringBuffer`

| Feature | `String` | `StringBuilder` | `StringBuffer` |
|---|---|---|---|
| **Mutability** | Immutable | Mutable | Mutable |
| **Thread-Safety** | Thread-safe (kyunki immutable) | **Not** thread-safe | **Thread-safe** (`synchronized` methods) |
| **Performance** | Slow (for repeated modifications — har baar naya object) | **Fastest** (no lock overhead) | Slower than `StringBuilder` (synchronization overhead) |
| **Storage Area** | SCP (literals) / Heap (`new`) | Heap | Heap |
| **Introduced** | Java 1.0 | Java 1.5 | Java 1.0 |
| **Kab use karein?** | Fixed text, constants, map keys, config values. | Single-threaded loops, dynamic string building. | Multiple threads ek hi mutable string modify kar rahe hon (rare today). |

### Loop Concatenation Trap (Bahut common interview point!)
```java
// BAD: har iteration mein naya String object banega -> O(n^2) time & extra GC pressure!
String res = "";
for (int i = 0; i < 1000; i++) {
    res = res + i;
}

// GOOD: ek hi buffer modify hota hai -> O(n) amortized!
StringBuilder sb = new StringBuilder();
for (int i = 0; i < 1000; i++) {
    sb.append(i);
}
String finalRes = sb.toString();
```

**Note:** `StringBuilder` aur `StringBuffer` `.equals()` override **nahi** karte!
```java
new StringBuilder("abc").equals(new StringBuilder("abc")); // false! (reference check)
// Content compare karne ke liye: sb1.toString().equals(sb2.toString())
```
