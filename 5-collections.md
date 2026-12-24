# Collections Framework (Core) — Fresher Interview Notes

DSA + Java interviews mein Collections har baar pucha jaata hai. Interviewer mostly check karta hai ki tum **sahi data structure choose** kar sakte ho ya nahi, aur **`HashMap` internally kaise kaam karta hai**.

Quick hierarchy (note: **`Map`, `Collection` interface ko extend nahi karta!**):

```text
         Iterable
            |
        Collection                          Map (separate hierarchy!)
       /    |     \                        /     |          \
     List  Set   Queue                 HashMap LinkedHashMap TreeMap
     /  \    \
ArrayList LinkedList  HashSet / LinkedHashSet / TreeSet
```

---

## 1. `ArrayList` vs `LinkedList`

| Feature | `ArrayList` | `LinkedList` |
|---|---|---|
| **Internal Structure** | Dynamic array (contiguous memory). | Doubly-linked list (nodes with `prev`, `data`, `next`). |
| **Random Access (`get(i)`)** | **$O(1)$** (direct index math). | **$O(n)$** (traversal from head/tail). |
| **Insert / Delete at end** | **$O(1)$ amortized** (occasionally resize). | **$O(1)$** |
| **Insert / Delete at beginning/middle** | **$O(n)$** (elements shift karne padte hain). | **$O(1)$** *agar pointer/iterator already wahan ho*; index se dhoondhne pe **$O(n)$**! |
| **Memory Overhead** | Low (sirf array slots, thoda extra capacity). | High (har node mein 2 extra pointers `prev` & `next`). |
| **Interfaces** | Implements `List`, `RandomAccess`. | Implements `List`, `Deque` (can act as Queue/Stack too). |
| **Thread-safe?** | No | No |

**Fresher myth-buster:**
- Bahut log bolte hain *"inserts ke liye LinkedList hamesha fast hai."*
- Reality: **`add(index, val)`** mein `LinkedList` ko pehle `index` tak traverse karna padta hai ($O(n)$). Aur modern CPUs ke cache locality ki wajah se **90% real-world cases mein `ArrayList` default choice** hota hai. `LinkedList` tab choose karo jab frequent head/tail queue/deque operations ya iterator-based mid-removals chahiye hon.

*(Note: `ArrayList` resize hone par normally capacity ~1.5x grow karta hai.)*

---

## 2. `List` vs `Set` vs `Map`

| Feature | `List` | `Set` | `Map` |
|---|---|---|---|
| **Stores** | Single elements | Single elements | **Key–Value pairs** |
| **Duplicates** | **Allowed** | **Not allowed** | Duplicate **keys not allowed** (new value overwrites old); duplicate **values allowed** |
| **Order** | **Insertion order** maintained | Depends on implementation | Depends on implementation |
| **Index access** | **Yes** (`get(index)`) | **No** | Access by **key** (`get(key)`) |
| **Nulls** | Multiple `null` allowed | `HashSet`: 1 `null`; `TreeSet`: no `null` (sorting) | `HashMap`: 1 `null` key + multiple `null` values; `TreeMap`: no `null` key |
| **Common Classes** | `ArrayList`, `LinkedList`, `Vector` | `HashSet`, `LinkedHashSet`, `TreeSet` | `HashMap`, `LinkedHashMap`, `TreeMap`, `Hashtable` |

**Quick ordering trick (yaad rakhne ke liye):**
- **`Hash*`** (`HashSet`, `HashMap`) → No guaranteed order, fastest ($O(1)$ avg).
- **`LinkedHash*`** (`LinkedHashSet`, `LinkedHashMap`) → **Insertion order** maintained.
- **`Tree*`** (`TreeSet`, `TreeMap`) → **Sorted order** ($O(\log n)$, Red-Black Tree).

*(Bonus note: `HashSet` internally ek `HashMap` hi use karta hai — elements ko keys ke taur pe aur ek dummy constant object ko value ke taur pe store karta hai!)*

---

## 3. `HashMap` ka Basic Working (Most Asked!)

`HashMap` internally ek **array of buckets** (`Node<K,V>[] table`) use karta hai. Default settings:
- **Initial capacity:** `16` buckets (indices `0` to `15`)
- **Default load factor:** `0.75f`
- **Resize threshold:** `16 * 0.75 = 12` (13th entry aane par capacity double ho jaati hai → `32`, aur saare entries rehash hote hain).

### `put(key, value)` Step-by-Step

```text
key = "apple", value = 100
          |
          v
  1. hashCode() -> hash mixing
          |
          v
  2. index = (capacity - 1) & hash   (e.g., index = 3)
          |
          v
  Bucket Array (table)
  [0] -> null
  [1] -> null
  [2] -> null
  [3] -> [hash | "apple" | 100 | next] ---> [hash | "mango" | 50 | null]  <-- Collision!
  ...
  [15]-> null
```

1. Agar `key == null`, hamesha **bucket `0`** mein jaata hai (sirf 1 null key allowed).
2. `key.hashCode()` call hota hai, phir `HashMap` ek extra hash mixing karta hai taaki upper bits bhi index calculation mein help karein.
3. Bucket index calculate hota hai: `index = (n - 1) & hash` (faster equivalent of `hash % n` kyunki capacity hamesha power of 2 hoti hai).
4. **Case A — Bucket khali hai:** Seedha naya `Node` wahan store kar do.
5. **Case B — Bucket mein already node(s) hain (Collision!):**
   - Chain mein har node check hoti hai: pehle `hash` aur `==` / `key.equals(existingKey)` check.
   - **Agar key already exist karti hai:** Purani **value overwrite** ho jaati hai (duplicate key nahi banti).
   - **Agar key alag hai:** Naya node bucket ke list mein attach ho jaata hai (separate chaining).

### Java 8 Collision Improvement (Treeification)
- Java 8 se pehle har collision bucket ek **Linked List** rehta tha → bahut zyada collisions hone par worst-case lookup **$O(n)$**.
- **Java 8+:** Agar ek hi bucket mein nodes **`TREEIFY_THRESHOLD` (8)** ya usse zyada ho jaayein **AND** total table capacity kam se kam **`MIN_TREEIFY_CAPACITY` (64)** ho, toh wo bucket Linked List se **Red-Black Tree** mein convert ho jaata hai!
  - Worst-case lookup: **$O(n) \rightarrow O(\log n)$**.
  - *(Agar capacity `< 64` hai toh treeify karne ki jagah `HashMap` table ko resize/double kar deta hai.)*
  - Nodes kam hoke **6** ya usse niche aane par wapas Linked List ban jaata hai (untreeify).

### `get(key)` Step-by-Step
1. `key` ka hash & bucket index nikalo.
2. Us bucket ke node(s) ko compare karo (`hash` + `.equals()`).
3. Match mile toh `value` return karo, nahi mile toh `null`.

### CRITICAL Interview Rule: `equals()` & `hashCode()` Contract
Agar custom class ko `HashMap` key (ya `HashSet` element) bana rahe ho, toh **`equals()` aur `hashCode()` dono override karo!**
- Rule 1: Agar `a.equals(b)` is **`true`**, toh `a.hashCode() == b.hashCode()` **MUST be `true`**.
- Rule 2: Agar `a.hashCode() == b.hashCode()`, toh `a.equals(b)` **true hona zaroori nahi** (isi ko **hash collision** bolte hain).
- **Agar sirf `equals()` override kiya aur `hashCode()` nahi:** Do logically equal objects alag-alag buckets mein chale jaayenge → `map.get(newKey)` **`null`** de dega aur `HashSet` duplicates allow kar dega!

*(Quick check: `HashMap` vs `Hashtable` — `HashMap` non-synchronized, allows 1 `null` key & multiple `null` values, modern. `Hashtable` synchronized/legacy, no `null` key or value. Multithreading mein `ConcurrentHashMap` use karo, `Hashtable` nahi!)*

---

## 4. `Comparable` vs `Comparator` (Sorting Custom Objects)

Dono interfaces objects ko sort karne ke liye use hote hain (`Collections.sort()` / `List.sort()` / `TreeSet` / `TreeMap`).

| Feature | `Comparable` | `Comparator` |
|---|---|---|
| **Sorting type** | **Natural / default** ordering (single sequence). | **Custom / multiple** orderings (by name, by age, by salary, etc.). |
| **Package** | `java.lang` | `java.util` |
| **Method** | `compareTo(T o)` — **1 parameter** (`this` vs `o`). | `compare(T o1, T o2)` — **2 parameters**. |
| **Original class modify?** | **Haan** — class ko `implements Comparable<T>` karna padta hai. | **Nahi** — bahar se alag comparator/lambda pass kar sakte ho (useful jab class third-party ho). |

```java
class Student implements Comparable<Student> {
    int id;
    String name;

    Student(int id, String name) {
        this.id = id;
        this.name = name;
    }

    // Natural order: by id ascending
    @Override
    public int compareTo(Student other) {
        return Integer.compare(this.id, other.id); // subtraction (this.id - other.id) se overflow risk rehta hai!
    }
}

// Custom order using Comparator (Java 8 lambda / method ref)
list.sort(Comparator.comparing(s -> s.name));
// Ya descending by id:
list.sort((a, b) -> Integer.compare(b.id, a.id));
```

**Simple analogy:**
- `Comparable` = Student ko khud pata hai kaise line mein lagna hai (default roll number order).
- `Comparator` = Teacher alag rules se line lagwa raha hai (kabhi height wise, kabhi name wise).

**Tip:** Return value convention yaad rakhna:
- `< 0` → pehla object pehle aayega
- `0` → dono equal
- `> 0` → dusra object pehle aayega
