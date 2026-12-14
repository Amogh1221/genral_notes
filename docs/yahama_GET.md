# Yamaha Motor Solutions India: GET Online Test Revision Sheet

**Test pattern reported by past candidates:** about 70 to 90 MCQs in 80 to 90 minutes, two sections (Aptitude + Technical), easy to medium, usually no negative marking (confirm on the day).
**Time plan:** about 1 minute per question. Skip slow ones, return later, and attempt everything if there is no negative marking.

## Contents
1. [Quantitative Aptitude](#1-quantitative-aptitude)
2. [Logical Reasoning](#2-logical-reasoning)
3. [Verbal Ability](#3-verbal-ability)
4. [C++ and OOP](#4-c-and-oop)
5. [Core Java](#5-core-java)
6. [Output-Prediction Traps (C/C++/Java)](#6-output-prediction-traps)
7. [Coding Programs to Know](#7-coding-programs-to-know)
8. [Data Structures and Algorithms](#8-data-structures-and-algorithms)
9. [SQL](#9-sql)
10. [DBMS Theory](#10-dbms-theory)
11. [Operating Systems](#11-operating-systems)
12. [Computer Networks](#12-computer-networks)
13. [Last-Minute Checklist](#13-last-minute-checklist)

---

# 1. Quantitative Aptitude

## 1.1 Percentages
- x% of y = xy / 100
- Successive change of a% then b%: net = a + b + (ab/100)
- Increase by x% then decrease by x%: net loss = x²/100 %
- Percentage change = (New − Old) / Old × 100
- Fraction to percent: 1/2 = 50%, 1/3 = 33.33%, 1/4 = 25%, 1/5 = 20%, 1/6 = 16.67%, 1/7 = 14.28%, 1/8 = 12.5%, 1/9 = 11.11%, 1/10 = 10%

## 1.2 Profit and Loss
- Profit % = (SP − CP) / CP × 100
- SP = CP × (100 + P%) / 100 (for loss, use 100 − L%)
- Discount = Marked Price − SP; Discount % = Discount / MP × 100
- SP = MP × (100 − D%) / 100
- Two items sold at the same SP, one at x% profit and one at x% loss: always a loss of x²/100 %
- Successive discounts a% and b%: net = a + b − ab/100

## 1.3 Ratio, Proportion, Partnership
- a : b = c : d means ad = bc
- Partnership profit is divided in the ratio of (investment × time)
- Mixtures (alligation): (Cheaper quantity) : (Dearer quantity) = (d − m) : (m − c)

## 1.4 Simple and Compound Interest
- SI = P × R × T / 100
- CI amount A = P (1 + R/100)^T, so CI = A − P
- Difference between CI and SI for 2 years = P (R/100)²
- Half-yearly compounding: use R/2 and 2T

## 1.5 Time and Work
- Work = Rate × Time
- A takes a days, B takes b days, together: ab / (a + b)
- **Example:** 12 and 18 days gives (12 × 18) / 30 = **7.2 days**
- LCM method: take total work = LCM of the days, then find each person's units per day
- Pipes: inlet adds, outlet subtracts
- Men-days: M1 × D1 × H1 / W1 = M2 × D2 × H2 / W2

## 1.6 Time, Speed, Distance
- Speed = Distance / Time
- km/h to m/s: multiply by 5/18. m/s to km/h: multiply by 18/5
- Average speed for equal distances at speeds x and y = 2xy / (x + y)
- Relative speed: opposite directions add, same direction subtract
- Train crossing a pole = Length / Speed
- Train crossing a platform or another train = (L1 + L2) / Relative speed
- Boats: Downstream = u + v, Upstream = u − v (u = boat in still water, v = stream)
- Boat speed = (D + U) / 2, stream speed = (D − U) / 2

## 1.7 Averages and Ages
- Average = Sum / Count
- Replacing a member changes the average by (new − old) / n
- Age problems: write equations in terms of present age and add or subtract the years

## 1.8 Number System
- HCF × LCM = Product of the two numbers
- Divisibility: 2 (last digit even), 3 (digit sum divisible by 3), 4 (last two digits), 5, 6 (2 and 3), 8 (last three digits), 9 (digit sum), 11 (difference of alternate digit sums)
- Unit-digit cycles: 2 → 2,4,8,6; 3 → 3,9,7,1; 7 → 7,9,3,1; 8 → 8,4,2,6. Digits 0, 1, 5 and 6 always repeat.
- Sum of first n natural numbers = n(n + 1)/2; sum of squares = n(n + 1)(2n + 1)/6
- Number of factors: if N = a^p × b^q, factors = (p + 1)(q + 1)

## 1.9 Permutation, Combination, Probability
- nPr = n! / (n − r)!, nCr = n! / (r!(n − r)!)
- Circular arrangement of n objects = (n − 1)!
- Arrangements with repeated items = n! / (p! q! ...)
- Probability = Favourable / Total
- P(A or B) = P(A) + P(B) − P(A and B)
- Two dice: total outcomes = 36. A sum of 7 has 6 outcomes (probability 1/6).
- Cards: 52 in total, 26 red, 26 black, 12 face cards, 4 of each suit's honours

## 1.10 Mensuration
| Shape | Area | Perimeter / Volume |
|---|---|---|
| Rectangle | l × b | 2(l + b) |
| Triangle | ½ × b × h | a + b + c |
| Circle | πr² | 2πr |
| Cube | n/a | Volume a³, surface area 6a² |
| Cuboid | n/a | Volume lbh, surface area 2(lb + bh + hl) |
| Cylinder | Curved surface 2πrh | Volume πr²h |
| Cone | Curved surface πrl | Volume ⅓πr²h |
| Sphere | 4πr² | Volume 4/3 πr³ |

## 1.11 Series and Data Interpretation
- Check the differences, then the ratios, then squares/cubes, then alternating patterns, then primes
- For DI (tables, bar charts, pie charts): use percentage change, ratio and average. Round for speed, since options are usually far apart.

---

# 2. Logical Reasoning

## 2.1 Syllogisms
- All A are B + All B are C → All A are C
- Some A are B + All B are C → Some A are C
- All A are B + Some B are C → **no conclusion**
- No A is B → No B is A (converse holds)
- "Some A are B" implies "Some B are A"
- Two negative premises give no conclusion
- Draw Venn diagrams and test whether the conclusion must hold in every case

## 2.2 Blood Relations
- Draw a family tree. Use + for male and − for female, with = for a married pair.
- Remember: paternal uncle = father's brother; maternal uncle = mother's brother; sister-in-law = brother's wife / spouse's sister

## 2.3 Direction Sense
- Draw the path on paper. Use Pythagoras for the final distance: √(x² + y²).
- A left turn from north is west, and a right turn from north is east.

## 2.4 Coding-Decoding
- Letter shifts (+1, −1, +2 ...), reverse alphabet position (A = 26 ... Z = 1)
- Substitution (word replaced by another word) and number codes

## 2.5 Clocks and Calendars
- Angle between hands = |30H − 5.5M|
- The hands overlap 11 times in 12 hours and are at right angles 22 times in 24 hours
- Odd days: ordinary year = 1, leap year = 2, 100 years = 5, 200 years = 3, 300 years = 1, 400 years = 0
- Leap year: divisible by 4, except century years not divisible by 400

## 2.6 Seating Arrangement and Puzzles
- Draw the layout (row or circle). Place definite information first and keep the "either/or" clues for last.
- In a circle, "facing the centre" means left and right are reversed compared with "facing outside".

## 2.7 Other Common Types
- Odd one out, analogy, ranking and order (total = rank from top + rank from bottom − 1)
- Venn diagrams, statement and assumptions, statement and conclusions, cause and effect

---

# 3. Verbal Ability

- **Subject-verb agreement:** singular subject takes singular verb. "Each", "every", "neither" and "either" take singular verbs.
- **Tenses:** check consistency within a sentence.
- **Articles:** use "a" before a consonant sound, "an" before a vowel sound ("an hour", "a university").
- **Prepositions:** in/on/at for time and place, "different from", "good at", "interested in", "afraid of".
- **Error spotting:** check agreement, tense, preposition, pronoun and article in that order.
- **Synonyms and antonyms:** learn common word pairs and use context.
- **One-word substitution and idioms:** revise a short standard list.
- **Para jumbles:** find the opening sentence, then the logical links (pronouns, "however", "therefore").
- **Reading comprehension:** read the questions first, then skim the passage for the answer. Avoid options with extreme words such as "always" and "never".

---

# 4. C++ and OOP

## 4.1 Four Pillars
| Pillar | Meaning |
|---|---|
| Encapsulation | Binding data and functions in a class and hiding data using access specifiers |
| Abstraction | Showing only essential features (abstract classes, interfaces) |
| Inheritance | A child class reuses members of a parent class |
| Polymorphism | One interface with many forms (compile-time and run-time) |

## 4.2 Class, Object, Access Specifiers
- Class is the blueprint; an object is an instance of it.
- `private` (default in a class), `protected` (class and derived classes), `public` (everywhere).
- In a `struct` the default access is public.

## 4.3 Constructors and Destructors
- Types: default, parameterized, copy constructor.
- A constructor has the same name as the class and no return type. Constructors cannot be virtual.
- The destructor (`~ClassName`) is called automatically when an object is destroyed and cannot be overloaded.
- Constructor call order: base then derived. Destructor order: derived then base.
- **Initializer list** is used for const members, references and base-class constructors.

## 4.4 Polymorphism
- **Compile-time (static):** function overloading, operator overloading.
- **Run-time (dynamic):** function overriding using `virtual` functions.
- **Overloading vs overriding:**

| Overloading | Overriding |
|---|---|
| Same name, different parameters | Same name and same signature |
| Same class | Base and derived classes |
| Resolved at compile time | Resolved at run time with `virtual` |

## 4.5 Virtual Functions
- A virtual function is resolved through the **vtable** and **vptr** at run time.
- A base-class pointer pointing to a derived object calls the derived function if the base function is `virtual`.
- **Pure virtual function:** `virtual void f() = 0;` makes the class **abstract**, so it cannot be instantiated.
- A derived class must override all pure virtual functions, or it also stays abstract.
- Always make a base-class **destructor virtual** when deleting through a base pointer.

```cpp
class Shape {                       // abstract class
public:
    virtual void draw() = 0;        // pure virtual
    virtual ~Shape() {}
};
class Circle : public Shape {
public:
    void draw() override { cout << "Circle\n"; }
};
```

## 4.6 Inheritance
- Types: single, multiple, multilevel, hierarchical, hybrid.
- Private members of the base are never accessible in the derived class directly.
- **Diamond problem:** a class inherits from two classes that share a common base, giving two copies of the base. The fix is **virtual inheritance**: `class B : virtual public A`.
- Java avoids this by not allowing multiple class inheritance (interfaces are allowed).

## 4.7 Other OOP Keywords
- **this pointer:** pointer to the current object, available in non-static member functions.
- **static member:** shared by all objects, and a static function has no `this`.
- **friend function:** a non-member that can access private and protected members. It is not inherited and not mutual.
- **inline:** a request to the compiler to substitute the body at the call site.
- **const:** a const member function cannot modify the object.
- **Containership (composition):** one class contains an object of another (has-a). Inheritance is is-a.
- **Generalisation / specialisation:** moving up or down the inheritance hierarchy.

## 4.8 Shallow Copy vs Deep Copy
| Shallow copy | Deep copy |
|---|---|
| Copies pointer values (both objects share the same memory) | Allocates new memory and copies the data |
| Default copy constructor does this | Requires a user-defined copy constructor |
| Can cause double-free and dangling pointers | Safe |

**Rule of three:** if you define a destructor, copy constructor or copy assignment operator, you probably need all three.

## 4.9 Pointers, References, Memory
| Pointer | Reference |
|---|---|
| Can be NULL and reassigned | Must be initialized and cannot be reseated |
| Needs `*` to dereference | Used like a normal variable |

- `new` / `delete` (call constructors and destructors) vs `malloc` / `free` (raw memory).
- Use `delete[]` for arrays created with `new[]`.
- **Static memory (stack):** automatic variables and function calls, with a fixed size and automatic cleanup.
- **Dynamic memory (heap):** allocated at run time and must be freed manually. Forgetting it causes a **memory leak**.
- A **dangling pointer** points to freed memory. A **null pointer** points to nothing. A **wild pointer** is uninitialized.

## 4.10 Other C++ Topics
- **Templates:** generic functions and classes (`template <typename T>`).
- **Exception handling:** `try`, `throw`, `catch`. Catch derived exceptions before base ones.
- **STL:** `vector`, `list`, `map`, `set`, `stack`, `queue`, `pair`, and algorithms such as `sort`.
- **Namespaces, `::` scope resolution operator, `cin`/`cout`.**
- **Abstract class vs interface:** C++ has no keyword for an interface. An abstract class with only pure virtual functions acts as one.

---

# 5. Core Java

## 5.1 Basics
- **JDK** (development kit) includes **JRE** (runtime) includes **JVM** (executes bytecode). Java is platform-independent because of bytecode.
- Primitive types: byte (1), short (2), int (4), long (8), float (4), double (8), char (2), boolean.
- `main` signature: `public static void main(String[] args)`.
- No pointers. Automatic **garbage collection** frees unused objects.

## 5.2 Strings
- `String` is **immutable** and stored in the String pool when created as a literal.
- `==` compares references; `.equals()` compares content.
- `StringBuilder` (not thread-safe, faster) vs `StringBuffer` (thread-safe, slower).

## 5.3 OOP in Java
- **Abstract class vs interface:**

| Abstract class | Interface |
|---|---|
| Can have constructors, fields, and concrete methods | Methods are abstract by default (default and static methods allowed) |
| A class extends only one | A class can implement many |

- `super` refers to the parent class; `this` to the current object.
- `final` variable (constant), `final` method (cannot override), `final` class (cannot extend).
- `finally` always runs after try/catch (a block). `finalize()` is a method called before garbage collection.
- **Overloading** is resolved at compile time; **overriding** at run time. Static methods are hidden, not overridden.
- Access modifiers: `private`, default (package), `protected`, `public`.

## 5.3 Exceptions
- Hierarchy: `Throwable` → `Error` and `Exception`. `Exception` → checked (IOException, SQLException) and unchecked (`RuntimeException`: NullPointerException, ArrayIndexOutOfBounds).
- `throw` throws an exception object; `throws` declares it in the method signature.

## 5.4 Collections
| Structure | Key points |
|---|---|
| ArrayList | Dynamic array, fast random access, slow insert in the middle |
| LinkedList | Doubly linked, fast insert/delete, slow access |
| HashMap | Key-value, not synchronized, allows one null key |
| Hashtable | Synchronized, no null keys |
| HashSet | No duplicates, no ordering |
| TreeMap / TreeSet | Sorted |

## 5.5 Threads (basics)
- Create using `Thread` class or `Runnable` interface. `start()` launches a new thread; `run()` called directly does not.
- `synchronized` ensures only one thread accesses the code at a time.

## 5.6 C++ vs Java
| C++ | Java |
|---|---|
| Compiled to machine code | Compiled to bytecode, run by JVM |
| Pointers, manual memory | No pointers, garbage collection |
| Multiple inheritance of classes | Interfaces only |
| Operator overloading | Not supported |

---

# 6. Output-Prediction Traps

- **Integer division:** `5 / 2 = 2`, `5 % 2 = 1`, `-5 / 2 = -2`, and `5 / 2.0 = 2.5`.
- **Increment:** `i++` uses then increments, and `++i` increments then uses. `i = i++ + ++i` is undefined behaviour in C/C++.
- **Operator precedence:** `*`, `/`, `%` before `+`, `-`. `&&` before `||`. Assignment is right-to-left.
- **char arithmetic:** `'a' + 1 = 98` (int), and `(char)('a' + 1) = 'b'`.
- **Arrays:** zero-indexed. `arr[i] == *(arr + i)`. An array name is a constant pointer. `sizeof(arr)` gives the total size, but a pointer parameter gives only the pointer size.
- **Pointer arithmetic:** `p + 1` moves by `sizeof(type)` bytes.
- **Strings in C:** end with `'\0'`. `strlen` excludes it and `sizeof` includes it.
- **switch:** without `break`, execution falls through to the next case.
- **static variable:** initialized once and keeps its value across calls.
- **Pass by value vs reference:** a change inside a by-value function does not affect the caller.
- **Short-circuit:** in `a && b`, `b` is skipped if `a` is false. In `a || b`, `b` is skipped if `a` is true.
- **Uninitialized local variables** hold garbage values; globals and statics default to 0.
- **`sizeof`:** `char` 1, `int` 4, `float` 4, `double` 8, pointer 8 (on a 64-bit system).
- **Virtual vs non-virtual call through base pointer:** non-virtual calls the base version, virtual calls the derived version.
- **Java `==` on Strings:** `new String("a") == "a"` is false, but `.equals()` is true.
- **Loops:** check the starting value, the condition, and the update carefully. Many questions rely on off-by-one errors.

---

# 7. Coding Programs to Know

```cpp
// Reverse a string
void rev(string &s) { int i = 0, j = s.size() - 1; while (i < j) swap(s[i++], s[j--]); }

// Palindrome (O(n/2))
bool isPal(const string &s) {
    for (int i = 0, j = s.size() - 1; i < j; i++, j--) if (s[i] != s[j]) return false;
    return true;
}

// Factorial (iterative)
long long fact(int n) { long long f = 1; for (int i = 2; i <= n; i++) f *= i; return f; }

// Fibonacci
void fib(int n) { int a = 0, b = 1; for (int i = 0; i < n; i++) { cout << a << " "; int c = a + b; a = b; b = c; } }

// Swap without a third variable
a = a + b; b = a - b; a = a - b;           // or a ^= b; b ^= a; a ^= b;

// Print 1 to N without a loop (recursion)
void print(int n) { if (n == 0) return; print(n - 1); cout << n << " "; }

// Prime check
bool isPrime(int n) { if (n < 2) return false; for (int i = 2; i * i <= n; i++) if (n % i == 0) return false; return true; }

// GCD (Euclid)
int gcd(int a, int b) { return b == 0 ? a : gcd(b, a % b); }

// Concatenate two strings without + or built-ins
string join(const string &a, const string &b) { string r = a; for (char c : b) r.push_back(c); return r; }

// Second largest in an array (single pass)
int second(int a[], int n) {
    int m1 = INT_MIN, m2 = INT_MIN;
    for (int i = 0; i < n; i++) {
        if (a[i] > m1) { m2 = m1; m1 = a[i]; }
        else if (a[i] > m2 && a[i] != m1) m2 = a[i];
    }
    return m2;
}

// Reverse a singly linked list
Node* reverse(Node* head) {
    Node *prev = nullptr, *cur = head;
    while (cur) { Node* nxt = cur->next; cur->next = prev; prev = cur; cur = nxt; }
    return prev;
}

// Binary tree inorder traversal
void inorder(Node* r) { if (!r) return; inorder(r->left); cout << r->data << " "; inorder(r->right); }

// Quick sort
int partition(int a[], int lo, int hi) {
    int p = a[hi], i = lo - 1;
    for (int j = lo; j < hi; j++) if (a[j] < p) swap(a[++i], a[j]);
    swap(a[i + 1], a[hi]); return i + 1;
}
void quick(int a[], int lo, int hi) { if (lo < hi) { int p = partition(a, lo, hi); quick(a, lo, p - 1); quick(a, p + 1, hi); } }

// Traverse a 2D matrix with pointers
int m[3][3]; int *p = &m[0][0];
for (int i = 0; i < 9; i++) cout << *(p + i) << " ";
```

Also be ready for: anagram check, count vowels, remove duplicates, linear/binary search, Armstrong number, matrix transpose, and string length without `strlen`. In interviews, state the brute-force approach first, then the optimized one, and be prepared to dry-run your code.

---

# 8. Data Structures and Algorithms

## 8.1 Complexity Cheat Sheet
| Operation / Algorithm | Best | Average | Worst |
|---|---|---|---|
| Array access | O(1) | O(1) | O(1) |
| Array search (linear) | O(1) | O(n) | O(n) |
| Binary search (sorted) | O(1) | O(log n) | O(log n) |
| Linked list insert at head | O(1) | O(1) | O(1) |
| Linked list search | O(1) | O(n) | O(n) |
| Stack / queue push, pop | O(1) | O(1) | O(1) |
| Hash table search / insert | O(1) | O(1) | O(n) |
| BST search | O(log n) | O(log n) | O(n) (skewed) |
| Bubble / insertion / selection sort | O(n) for bubble and insertion | O(n²) | O(n²) |
| Merge sort | O(n log n) | O(n log n) | O(n log n) |
| Quick sort | O(n log n) | O(n log n) | O(n²) |
| Heap sort | O(n log n) | O(n log n) | O(n log n) |

- Merge sort needs O(n) extra space; quick sort is in-place with O(log n) stack space.
- Stable sorts: merge, insertion, bubble. Not stable: quick, heap, selection.

## 8.2 Core Structures
- **Array vs linked list:** array = contiguous memory, O(1) access, costly insert/delete. Linked list = dynamic size, O(1) insert at known position, no random access.
- **Stack (LIFO):** push, pop, peek. Uses: function calls, undo, expression evaluation, balanced parentheses.
- **Queue (FIFO):** enqueue, dequeue. Variants: circular queue, deque, priority queue.
- **Binary tree traversals:** Inorder (L, Root, R), Preorder (Root, L, R), Postorder (L, R, Root), and level order (BFS with a queue).
- **BST:** left < root < right, and the inorder traversal gives sorted output.
- **Heap:** complete binary tree. Min-heap has the smallest at the root, max-heap the largest.
- **Tree facts:** maximum nodes at level l = 2^l; maximum nodes in height h = 2^(h+1) − 1; leaves = internal nodes with two children + 1.
- **Graph:** BFS uses a queue, DFS uses a stack or recursion. Representations: adjacency matrix and adjacency list.
- **Hash table / HashMap:** an array plus a hash function. Collisions are handled by **chaining** (linked list per bucket) or **open addressing** (probing). Resize when the load factor is high.
- **Recursion:** needs a base case, and deep recursion risks stack overflow.
- **Searching and sorting:** know the steps of binary search, bubble, selection, insertion, merge and quick sort.

---

# 9. SQL

## 9.1 Command Categories
| Category | Commands |
|---|---|
| DDL | CREATE, ALTER, DROP, TRUNCATE, RENAME |
| DML | INSERT, UPDATE, DELETE |
| DQL | SELECT |
| DCL | GRANT, REVOKE |
| TCL | COMMIT, ROLLBACK, SAVEPOINT |

## 9.2 DELETE vs TRUNCATE vs DROP
| DELETE | TRUNCATE | DROP |
|---|---|---|
| DML, removes selected rows with `WHERE` | DDL, removes all rows | DDL, removes the whole table |
| Can be rolled back (in a transaction) | Usually cannot be rolled back | Cannot normally be rolled back |
| Slower, logs each row | Faster | Removes structure too |

## 9.3 Sample Employee Table
```sql
Employee(id, name, salary, dept_id)
Department(dept_id, dept_name)
```

## 9.4 Must-Know Queries
```sql
-- Second-highest salary (three ways)
SELECT MAX(salary) FROM Employee
WHERE salary < (SELECT MAX(salary) FROM Employee);

SELECT salary FROM Employee ORDER BY salary DESC LIMIT 1 OFFSET 1;

SELECT DISTINCT salary FROM Employee e1
WHERE 1 = (SELECT COUNT(DISTINCT salary) FROM Employee e2 WHERE e2.salary > e1.salary);

-- Nth highest: change OFFSET to N-1 (or the 1 to N-1 in the correlated version)

-- Count employees per department having more than 5
SELECT dept_id, COUNT(*) FROM Employee GROUP BY dept_id HAVING COUNT(*) > 5;

-- Find duplicate names
SELECT name, COUNT(*) FROM Employee GROUP BY name HAVING COUNT(*) > 1;

-- Employees earning more than the average
SELECT * FROM Employee WHERE salary > (SELECT AVG(salary) FROM Employee);

-- Department with the highest total salary
SELECT dept_id, SUM(salary) AS total FROM Employee GROUP BY dept_id ORDER BY total DESC LIMIT 1;

-- Pattern matching
SELECT * FROM Employee WHERE name LIKE 'A%';   -- starts with A
```

## 9.5 Joins
```sql
SELECT e.name, d.dept_name
FROM Employee e INNER JOIN Department d ON e.dept_id = d.dept_id;
```
| Join | Result |
|---|---|
| INNER | Only matching rows from both tables |
| LEFT (OUTER) | All rows of the left table, matched rows from the right (NULL if no match) |
| RIGHT (OUTER) | All rows of the right table, matched rows from the left |
| FULL (OUTER) | All rows from both tables |
| CROSS | Cartesian product |
| SELF | A table joined with itself (for example, employee and manager) |

```sql
-- Employees with no department (LEFT JOIN trick)
SELECT e.name FROM Employee e LEFT JOIN Department d ON e.dept_id = d.dept_id WHERE d.dept_id IS NULL;
```

## 9.6 Other Points
- **WHERE vs HAVING:** WHERE filters rows before grouping; HAVING filters groups after aggregation.
- **UNION vs UNION ALL:** UNION removes duplicates; UNION ALL keeps them and is faster.
- **Aggregate functions:** COUNT, SUM, AVG, MIN, MAX. `COUNT(*)` counts all rows; `COUNT(col)` ignores NULLs.
- **NULL handling:** use `IS NULL` / `IS NOT NULL`. `NULL = NULL` is not true.
- **Logical order of execution:** FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT.
- **Subquery vs join:** a join is generally more efficient. A subquery is easier to read for some cases.
- **View:** a stored virtual table based on a query.
- **Index:** speeds up reads and slows down writes.
- **Constraints:** PRIMARY KEY, FOREIGN KEY, UNIQUE, NOT NULL, CHECK, DEFAULT.
- **Reading without acquiring a lock:** use the `READ UNCOMMITTED` isolation level (or `WITH (NOLOCK)` in SQL Server). It risks dirty reads.

---

# 10. DBMS Theory

## 10.1 Keys
- **Super key:** any set of attributes that uniquely identifies a row.
- **Candidate key:** a minimal super key.
- **Primary key:** the chosen candidate key. It is unique and not NULL; only one per table.
- **Foreign key:** refers to a primary key in another table, which enforces referential integrity.
- **Unique key:** unique values and may allow NULL.
- **Composite key:** a key made of more than one column.

## 10.2 Normalization
| Form | Rule |
|---|---|
| 1NF | Atomic values, with no repeating groups |
| 2NF | 1NF and no partial dependency on part of a composite key |
| 3NF | 2NF and no transitive dependency |
| BCNF | For every functional dependency X → Y, X must be a super key |

Normalization reduces redundancy and update anomalies. Denormalization is sometimes used for read speed.

## 10.3 ACID Properties
- **Atomicity:** all or nothing.
- **Consistency:** the database moves from one valid state to another.
- **Isolation:** concurrent transactions do not interfere.
- **Durability:** committed data survives failures.

## 10.4 Transactions and Concurrency
- Problems: dirty read, non-repeatable read, phantom read, lost update.
- Isolation levels (weakest to strongest): Read Uncommitted, Read Committed, Repeatable Read, Serializable.
- **Deadlock:** two transactions wait for each other's locks. Handled by timeouts, detection, and consistent lock ordering.
- **Locks:** shared (read) and exclusive (write).

## 10.5 Indexing
- Based on **B-tree / B+ tree** structures.
- **Clustered index:** decides the physical order of rows (one per table). **Non-clustered:** a separate structure with pointers (many allowed).

## 10.6 Other Concepts
- **ER model:** entities, attributes, relationships (1:1, 1:N, M:N).
- **Clustering:** grouping related data physically or running multiple database servers together for availability.
- **SQL vs NoSQL:** SQL is relational with a fixed schema and strong ACID. NoSQL (MongoDB, Cassandra, Redis) has flexible schemas and scales horizontally.
- **CAP theorem:** a distributed system cannot guarantee Consistency, Availability and Partition tolerance all at once.
- **Types of DBMS:** hierarchical, network, relational, object-oriented.

---

# 11. Operating Systems

- **OS:** software that manages hardware and provides services to programs.
- **Kernel vs OS:** the kernel is the core part that manages CPU, memory and devices. The OS includes the kernel plus system programs, shell and libraries.
- **OS vs web application:** an OS manages hardware and runs on a machine. A web application runs inside a browser or server on top of the OS and is accessed over a network.
- **System call:** the interface through which a user program asks the kernel for a service.

## 11.1 Process vs Thread
| Process | Thread |
|---|---|
| Independent program in execution | Lightweight unit inside a process |
| Own memory space | Shares code, data and heap with other threads of the process |
| Heavy context switch | Faster context switch |

- **Process states:** New, Ready, Running, Waiting (Blocked), Terminated.
- **PCB** (Process Control Block) stores process information.
- **Context switch:** saving one process's state and loading another's.
- **IPC:** pipes, message queues, shared memory, sockets.

## 11.2 CPU Scheduling
- **FCFS:** simple, but suffers from the convoy effect.
- **SJF:** minimum average waiting time, but can cause starvation.
- **Round Robin:** each process gets a fixed time quantum. It is good for time-sharing.
- **Priority:** can cause starvation, solved by **aging**.
- Formulae: Turnaround time = Completion − Arrival; Waiting time = Turnaround − Burst.

## 11.3 Synchronization and Deadlock
- **Critical section problem:** needs mutual exclusion, progress and bounded waiting.
- **Mutex** (one owner locks and unlocks) vs **Semaphore** (a counter; binary and counting types).
- **Deadlock** requires all four: **mutual exclusion, hold and wait, no pre-emption, circular wait**.
- Handling: prevention, avoidance (Banker's algorithm), detection and recovery.

## 11.4 Memory Management
- **Paging:** fixed-size blocks (pages and frames), no external fragmentation.
- **Segmentation:** variable-size logical segments.
- **Fragmentation:** internal (wasted inside a block) and external (free memory scattered).
- **Virtual memory:** lets programs use more memory than physical RAM, using demand paging.
- **Page fault:** the requested page is not in RAM.
- **Page replacement:** FIFO (can show Belady's anomaly), LRU, Optimal.
- **Thrashing:** the system spends more time swapping pages than executing.
- **TLB:** a cache for page-table entries.

## 11.4 Basic Linux Commands
`ls`, `cd`, `pwd`, `mkdir`, `rmdir`, `rm`, `cp`, `mv`, `cat`, `touch`, `grep`, `chmod`, `ps`, `kill`, `top`, `man`.

---

# 12. Computer Networks

## 12.1 Models
| OSI (7 layers) | TCP/IP (4 layers) |
|---|---|
| Physical, Data Link, Network, Transport, Session, Presentation, Application | Network Access, Internet, Transport, Application |

- Memory aid (bottom to top): **P**lease **D**o **N**ot **T**hrow **S**ausage **P**izza **A**way.
- **Devices:** hub (Layer 1), switch and bridge (Layer 2), router (Layer 3), gateway (higher layers).
- **Protocols by layer:** Application (HTTP, HTTPS, FTP, SMTP, DNS, DHCP), Transport (TCP, UDP), Network (IP, ICMP, ARP).

## 12.2 TCP vs UDP
| TCP | UDP |
|---|---|
| Connection-oriented, reliable, ordered | Connectionless, unreliable, faster |
| Uses 3-way handshake (SYN, SYN-ACK, ACK) | No handshake |
| Used for web, email, file transfer | Used for streaming, gaming, DNS, VoIP |

## 12.3 Common Port Numbers
| Service | Port |
|---|---|
| FTP | 20/21 |
| SSH | 22 |
| Telnet | 23 |
| SMTP | 25 |
| DNS | 53 |
| HTTP | 80 |
| POP3 | 110 |
| HTTPS | 443 |

- **Port:** identifies a particular application or service on a host.
- **Socket:** IP address + port number, an endpoint for communication.

## 12.4 Addressing
- **IPv4:** 32-bit (about 4.3 billion addresses). **IPv6:** 128-bit.
- **MAC address:** 48-bit physical address burned into the network card. IP is logical and can change.
- **Private IP ranges:** 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16.
- **Subnet mask:** separates the network and host portions (for example, /24 = 255.255.255.0 gives 254 usable hosts).
- **ARP:** maps IP to MAC. **DNS:** maps domain names to IPs. **DHCP:** assigns IPs automatically.

## 12.5 Client-Server and APIs
- **Client-server architecture:** clients send requests and a server processes them and responds.
- **API:** an interface that lets one software system talk to another.
- **REST:** uses HTTP methods: GET (read), POST (create), PUT (update/replace), DELETE (remove). Status codes: 200 OK, 201 Created, 400 Bad Request, 401 Unauthorized, 404 Not Found, 500 Server Error.
- **HTTP vs HTTPS:** HTTPS adds encryption using TLS/SSL.

---

# 13. Last-Minute Checklist

**Aptitude (15 minutes of practice)**
- [ ] Time and work formula (ab/(a+b)) and pipes
- [ ] Speed, distance, trains and boats
- [ ] Percentages and profit and loss
- [ ] Syllogisms, blood relations, series, seating

**C++ / Java / OOP**
- [ ] Four pillars, overloading vs overriding
- [ ] Virtual function, pure virtual, abstract class, virtual destructor
- [ ] Diamond problem and virtual inheritance
- [ ] Shallow vs deep copy, constructors and destructors order
- [ ] Java: `==` vs `equals`, String immutability, abstract class vs interface, exceptions

**Code and DS**
- [ ] Reverse, palindrome, Fibonacci, factorial, swap, recursion print
- [ ] Linked list reversal, tree traversals, quick sort
- [ ] Complexity table and static vs dynamic memory

**SQL / DBMS**
- [ ] Second-highest salary, joins, GROUP BY / HAVING
- [ ] DELETE vs TRUNCATE vs DROP, DDL vs DML
- [ ] Primary key, indexing, normalization, ACID

**OS / CN**
- [ ] Process vs thread, deadlock conditions, scheduling, paging, kernel vs OS
- [ ] OSI layers, TCP vs UDP, common ports, socket and port, client-server and API

**Exam tips**
- Check whether there is negative marking, and read each question fully before choosing.
- For output questions, trace the code line by line with actual values.
- Keep an eye on the clock, and flag and return to time-consuming questions.

**Later rounds (reported by past candidates)**
- Prepare a clear self-introduction, hobbies, strengths and weaknesses, and every project on your resume.
- Expect puzzles in HR, whiteboard or paper coding in the technical round, and non-technical questions about background and goals in the CTO round.
- Be ready for questions on the 2-year service agreement and, according to past pre-placement talks, Japanese language training.

*Based on candidate reports from GeeksforGeeks, Glassdoor and LeetCode Discuss. Actual questions can differ.*
