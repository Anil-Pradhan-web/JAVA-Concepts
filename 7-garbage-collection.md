# Garbage Collection (GC) in Java — Fresher Interview Notes

GC freshers ke liye bonus-plus-core topic hai — interview mein jab interviewer Heap/Stack ya `finalize()` poochta hai, agla sawal seedha **Garbage Collection** se aata hai. Heavy JVM tuning ki zaroorat nahi hai; ye core concepts aur terminology crisp honi chahiye.

---

## 1. Garbage Collection Kya Hai & Kyun Chahiye?

**Garbage Collection** JVM ka automatic memory management process hai jo **Heap memory** se aise objects delete (reclaim) karta hai jo ab program ke liye **unreachable** (unused) hain — taaki memory free rahe aur `OutOfMemoryError` na aaye.

- **C / C++ mein:** Developer ko khud `malloc()`/`new` aur `free()`/`delete` manage karna padta tha → bhool jaao toh **memory leak**, galat delete karo toh **dangling pointer / crash**.
- **Java mein:** Developer sirf `new` karta hai; cleanup **GC daemon thread** automatically sambhalta hai.
- **Note:** GC sirf **Heap memory** (objects) pe kaam karta hai. **Stack** frames method khatam hote hi automatically LIFO order mein pop/free ho jaate hain.

---

## 2. Object Kab "Eligible for GC" Hota Hai?

GC ka golden rule: **Object ko delete kiya jaata hai jab us tak kisi bhi GC Root se pahunchne ka koi live reference path na bache (unreachable).**

*(GC Roots ke examples: active thread ke Stack pe local variables, `static` variables, active threads, JNI references.)*

### 4 Common Ways an Object Becomes Eligible for GC

1. **Reference ko `null` set karna:**
   ```java
   Student s = new Student();
   s = null; // Student object ab unreachable -> eligible for GC
   ```
2. **Reference ko dusre object pe reassign karna:**
   ```java
   Student s1 = new Student();
   Student s2 = new Student();
   s1 = s2; // pehla wala Student object ab koi point nahi kar raha -> eligible
   ```
3. **Method ke andar bana object (scope khatam):**
   ```java
   void create() {
       Student s = new Student(); // Heap mein bana
   } // method return hote hi stack ref 's' gayab -> object eligible!
   ```
4. **Island of Isolation (Classic interview favorite!):**
   ```java
   class Node { Node next; }

   Node a = new Node();
   Node b = new Node();
   a.next = b;
   b.next = a; // dono ek dusre ko point kar rahe hain

   a = null;
   b = null;   // bahar se koi GC Root dono tak nahi pahunch sakta -> BOTH eligible!
   ```
   *(Yahi wajah hai ki Java **reachability analysis** use karta hai, simple reference counting nahi — reference counting circular references pe fail ho jaata!)*

---

## 3. Heap Generations & Minor vs Major/Full GC

Most Java objects **"die young"** (e.g., temporary strings, iterators, request DTOs — isi ko *Weak Generational Hypothesis* kehte hain). Isliye GC conceptually Heap ko generations mein divide karta hai:

```text
+-------------------------------------------------------+
|                      JAVA HEAP                        |
|  +---------------------------+  +------------------+  |
|  |     Young Generation      |  | Old / Tenured    |  |
|  |  +--------+ +----+ +----+ |  | Generation       |  |
|  |  |  Eden  | | S0 | | S1 | |  | (Long-lived      |  |
|  |  +--------+ +----+ +----+ |  |  objects)        |  |
|  +---------------------------+  +------------------+  |
+-------------------------------------------------------+
```

1. **Eden Space:** Saare naye objects (`new`) sabse pehle Eden mein allocate hote hain.
2. **Survivor Spaces (`S0` / From & `S1` / To):** Jab Eden bharta hai, **Minor GC** chalta hai → zinda (live) objects `Eden` se `S0`/`S1` mein copy hote hain aur unki "age" badhti jaati hai.
3. **Old (Tenured) Generation:** Jo objects multiple Minor GC survive kar jaate hain (age threshold cross), unhe Old Gen mein **promote** kar diya jaata hai. Jab Old Gen bharta hai, **Major / Full GC** chalta hai.

| GC Type | Kahan chalta hai? | Speed / Pause |
|---|---|---|
| **Minor GC** | Young Generation | Bahut fast, frequent, chhota pause. |
| **Major / Full GC** | Old Generation / poora Heap | Slow, heavy **Stop-the-World (STW)** pause (application threads temporarily ruk jaate hain). |

---

## 4. GC Internally Kaise Kaam Karta Hai? (Mark–Sweep–Compact)

Conceptually 3 steps:
1. **Mark:** GC Roots se start karke saare reachable (live) objects ko traverse aur mark karta hai.
2. **Sweep:** Unmarked (dead/unreachable) objects ki memory free karta hai.
3. **Compact (optional step):** Remaining live objects ko ek saath side mein shift karta hai taaki **memory fragmentation** na rahe aur naye objects fast allocate ho sakein.

*(Young Gen mein copying approach use hoti hai: live objects ko khali Survivor space mein copy karke pura Eden ek saath clear kar dete hain.)*

---

## 5. Types of Garbage Collectors (Basic Idea — Fresher Level)

| Collector | Short Description |
|---|---|
| **Serial GC** | Single thread; small apps / single-core setups ke liye. |
| **Parallel GC** | Multiple GC threads; high throughput focus (JDK 8 ka default tha). |
| **G1 GC (Garbage-First)** | **JDK 9+ ka default GC (JEP 248)** (`-XX:+UseG1GC`). Heap ko fixed-size **regions** mein divide karta hai aur sabse zyada garbage wale regions pehle collect karta hai — **latency (pause time) aur throughput dono balance** karta hai. |
| **ZGC** | Ultra-low latency collector (huge heaps pe bhi millisecond-level pauses). *(Sirf naam + 1-line idea kaafi hai fresher ke liye.)* |

---

## 6. `System.gc()` aur `finalize()` ke Classic Traps

### Kya `System.gc()` call karne se GC turant chalta hai?
- **NAHI!** `System.gc()` (ya `Runtime.getRuntime().gc()`) sirf JVM ko ek **request / suggestion** bhejta hai. JVM completely ignore bhi kar sakta hai. GC kab chalega, ye hum **guarantee** nahi kar sakte.

### `finalize()` ka status
- Purane Java mein object reclaim hone se pehle `Object.finalize()` call ho sakta tha — kabhi guaranteed nahi tha, slow tha, aur security/resurrection bugs create karta tha.
- **Java 9 mein deprecated** aur **Java 18 (JEP 421) mein deprecated for removal** mark ho chuka hai.
- Real code mein resources close karne ke liye hamesha **`try-with-resources` (`AutoCloseable`)** use karo (ya safety-net ke liye `java.lang.ref.Cleaner`).

---

## 7. "Agar Java mein GC hai, toh kya Memory Leak ho sakta hai?"

**YES!** Bahut popular interview question!

GC sirf **unreachable** objects hataata hai. Agar tumne kisi object ka reference galti se hold kar rakha hai (even though wo ab kaam ka nahi), toh GC usse **live** samjhega aur kabhi delete nahi karega → heap bharta jaayega → `OutOfMemoryError`.

**Common causes of memory leaks in Java:**
- **`static` collections** (jaise `static List<User> cache`) jo sirf grow hote rahein aur kabhi clear na hon.
- **Unclosed resources** (streams, DB connections, sockets — `try-with-resources` miss karna).
- **Improper `equals()`/`hashCode()`** in `HashMap`/`HashSet` keys → duplicate logically-equal keys accumulate hoti rehti hain.
- **Event listeners / callbacks** register karke deregister na karna.
- **`ThreadLocal` variables** ko thread pools mein `remove()` na karna.

---

## Quick Fresher Rapid-Fire Revision
- **Object eligible ≠ immediately deleted.** GC apne schedule pe chalata hai.
- **Island of isolation** GC ho sakta hai? — **Haan**, kyunki Java reachability analysis use karta hai.
- **Modern Java default GC?** — **G1 GC** (JDK 9+).
- **`System.gc()` guarantee karta hai?** — **Nahi**, sirf hint hai.
- **GC kahan run hota hai?** — **Heap** pe (Stack auto-managed hai).
- **Can Java have memory leaks?** — **Haan**, jab unnecessary objects still reachable hon.
- **`finalize()` vs `try-with-resources`?** — `finalize()` deprecated for removal hai; `try-with-resources` use karo.
