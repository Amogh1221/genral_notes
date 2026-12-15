# Core Java: Revision Notes

Source: Telusko "Complete Java Development" (Core Java section, 0:00 to ~13:32 h).
Covers Java basics through records and sealed classes. Maven, Gradle, JUnit, Git and DSA are not included.

---

## Table of Contents
1. [Intro and Setup](#1-intro-and-setup)
2. [How Java Runs: JDK, JRE, JVM](#2-how-java-runs-jdk-jre-jvm)
3. [Variables and Data Types](#3-variables-and-data-types)
4. [Type Conversion, Casting, Promotion](#4-type-conversion-casting-promotion)
5. [Operators](#5-operators)
6. [Control Flow](#6-control-flow)
7. [Loops](#7-loops)
8. [OOP: Classes and Objects](#8-oop-classes-and-objects)
9. [Methods and Overloading](#9-methods-and-overloading)
10. [JVM Memory: Stack and Heap](#10-jvm-memory-stack-and-heap)
11. [Arrays](#11-arrays)
12. [Strings](#12-strings)
13. [Encapsulation, `this`, Constructors](#13-encapsulation-this-constructors)
14. [static](#14-static)
15. [Naming Conventions and Anonymous Objects](#15-naming-conventions-and-anonymous-objects)
16. [Inheritance, `super`, Overriding](#16-inheritance-super-overriding)
17. [Packages and Access Modifiers](#17-packages-and-access-modifiers)
18. [Polymorphism](#18-polymorphism)
19. [final, Object class, Casting, Wrapper classes](#19-final-object-class-casting-wrapper-classes)
20. [Abstract classes, Inner classes, Interfaces](#20-abstract-classes-inner-classes-interfaces)
21. [Enums and Annotations](#21-enums-and-annotations)
22. [Functional Interfaces and Lambdas](#22-functional-interfaces-and-lambdas)
23. [Exceptions](#23-exceptions)
24. [User Input and Resources](#24-user-input-and-resources)
25. [Threads](#25-threads)
26. [Collections Framework](#26-collections-framework)
27. [Streams, Optional, Method References](#27-streams-optional-method-references)
28. [Modern Java: var, sealed, records](#28-modern-java-var-sealed-records)
29. [Quick Revision Cheat-Sheet](#29-quick-revision-cheat-sheet)

---

## 1. Intro and Setup

- **Java**: created 1995 by Sun Microsystems (James Gosling's team). Oracle owns it now. New release **every 6 months**.
- **Why popular**: enterprise, web, mobile. Readable and maintainable. Backward compatible.
- **JVM languages**: Kotlin, Scala and Groovy all run on the JVM.
- **Key features**: write once, run anywhere (WORA), multithreading, collections API, exception handling.
- **LTS** = Long Term Support. The course uses **JDK 17** (LTS). Java 8, 11, 17 and 21 are LTS versions.
- **Tools**:
  - Editor vs **IDE** (Integrated Development Environment): an IDE can write, compile, run and debug.
  - Course uses VS Code. Other IDEs are IntelliJ IDEA, Eclipse and NetBeans.
  - **JDK** (Java Development Kit) is needed to compile.
- **Verify install**:
  ```bash
  java -version     # runtime
  javac -version    # compiler
  ```
  If `javac` is "not found", set the **PATH** environment variable to the JDK `bin` folder.
- **JShell** (Java 9+): REPL for quick experiments. Type `jshell`, then `2 + 3`. Good for learning only, not for building projects.

---

## 2. How Java Runs: JDK, JRE, JVM

```
Hello.java --javac--> Hello.class (bytecode) --java--> JVM executes
```

- **Source code** `.java`, **bytecode** `.class`.
- Compile: `javac Hello.java`. Run: `java Hello` (class name, not file name).
- **Shortcut** for a single file (Java 11+): `java Hello.java` compiles and runs in one step. Learning only.
- **JVM** (Java Virtual Machine): executes bytecode. It is **platform dependent**. The *application* is platform independent.
- **JRE** (Java Runtime Environment) = JVM + libraries/classes needed to run.
- **JDK** = JRE + dev tools (`javac`, etc.).

```
JDK ⊃ JRE ⊃ JVM
```

- A friend's machine only needs a **JRE** to run your program. That is why Java is "write once, run anywhere".
- **Entry point** that the JVM looks for:
  ```java
  public static void main(String[] args) { }
  ```
- Every file/class needs a `class`. A class with `main` is where execution starts.
- Statements end with `;`. Blocks `{ }` don't.
- Printing:
  ```java
  System.out.println("Hello");   // println = print + newline
  System.out.print("Hi");        // no newline
  ```
  `System` is a class, `out` is a static `PrintStream` object inside it, and `println` is a method of `PrintStream`.

---

## 3. Variables and Data Types

- A **variable** is a named box with a **type** and a **value**. Java is **statically typed**: the type is fixed at compile time.
- Syntax: `type name = value;`. `=` is the **assignment operator**: it assigns the right-hand value to the left.

```java
int num = 5;
```

### Primitive types

| Type | Size | Notes |
|---|---|---|
| `byte` | 1 byte (8 bit) | -128 to 127 |
| `short` | 2 bytes | |
| `int` | 4 bytes | default for integer literals |
| `long` | 8 bytes | literal needs `L` suffix: `5000L` |
| `float` | 4 bytes | literal needs `f` suffix: `5.6f` |
| `double` | 8 bytes | **default** for decimal literals |
| `char` | 2 bytes | Unicode, single quotes: `'K'` |
| `boolean` | n/a | only `true` / `false` (no 0/1) |

- Range of n-bit signed integer: `-2^(n-1)` to `2^(n-1) - 1`.
- `float f = 5.6;` is an **error** (lossy conversion from double to float). Use `5.6f`.
- `"text"` (double quotes) is a **String** (a class, not primitive). `'a'` (single quotes) is a `char`.
- Two categories of types: **primitive** (built in) and **reference** (classes and objects).

### Literals
```java
int dec = 9;
int bin = 0b101;         // binary = 5
int hex = 0x7E;          // hex = 126
int big = 12_000_000;    // underscores for readability
double d = 12e10;        // scientific notation
char c = 'a'; c++;       // 'b'  (char behaves like a number)
```

---

## 4. Type Conversion, Casting, Promotion

- **Widening (implicit / automatic)**: small to big, always safe.
  ```java
  byte b = 10; int a = b;
  ```
- **Narrowing (explicit) = casting**: big to small, may lose data.
  ```java
  int a = 12;
  byte b = (byte) a;
  ```
- If the value is out of range, it wraps using **modulo**: `(byte) 257` gives `1` (257 % 256).
- `int x = (int) 5.6f;` gives `5`. The decimal part is truncated.
- **Type promotion**: in expressions, `byte`/`short` are promoted to `int`.
  ```java
  byte a = 10, b = 30;
  int result = a * b;   // 300, promoted to int
  ```
- Incompatible types cannot be converted: `boolean` and `char`/`int`.

---

## 5. Operators

**Arithmetic**: `+ - * / %`
- `7 / 5 = 1` (integer division, quotient). `7 % 5 = 2` (remainder).

**Compound assignment**: `+= -= *= /= %=`
```java
num += 2;   // num = num + 2
```

**Increment / decrement**
```java
int n = 7;
int r1 = n++;  // POST: use value first (r1=7), then increment (n=8)
int r2 = ++n;  // PRE : increment first, then use (n=9, r2=9)
```

**Relational**: `< > <= >= == !=` always return `boolean`. Note `==` compares, `=` assigns.

**Logical**: `&&` (AND), `||` (OR), `!` (NOT).
- `&&` and `||` are **short-circuit**: if the result is already known after the first operand, the second is not evaluated.
- `&` and `|` (single) always evaluate both sides. Prefer `&&` and `||`.

| A | B | A && B | A \|\| B |
|---|---|---|---|
| T | T | T | T |
| T | F | F | T |
| F | T | F | T |
| F | F | F | F |

---

## 6. Control Flow

### if / else if / else
```java
if (x > 10) {
    System.out.println("big");
} else if (x > 5) {
    System.out.println("medium");
} else {
    System.out.println("small");
}
```
- `if` needs a **boolean**. Braces are optional for a single statement but required for multiple.
- Java doesn't use indentation for blocks (unlike Python). `else` can't exist without `if`.
- Greatest of 3 numbers: you can't write `x > y, z`. Use `x > y && x > z`.

### Ternary operator
```java
int result = (n % 2 == 0) ? 10 : 20;   // condition ? valueIfTrue : valueIfFalse
```

### switch
```java
switch (n) {
    case 1: System.out.println("Mon"); break;
    case 2: System.out.println("Tue"); break;
    default: System.out.println("Invalid");
}
```
- **Without `break`, execution falls through** into the following cases.
- `default` runs if nothing matches. Works with int, char, String and enum.
- Newer Java has a `->` arrow-style switch that doesn't need `break`.

---

## 7. Loops

```java
// while: condition checked first
int i = 1;
while (i <= 4) { System.out.println("Hi " + i); i++; }

// do-while: body runs AT LEAST ONCE
do { ... } while (i <= 4);   // note the semicolon

// for: init; condition; update
for (int i = 0; i < 4; i++) { ... }
```

- Infinite loop: `while (true)`.
- `+` with a String concatenates: `"Hi " + i`. Use brackets for arithmetic: `"x" + (a + b)`.
- Loops can be **nested** (inner loop completes for each outer iteration).
- **for loop order**: init (once), then condition, then body, then update, then repeat.
- Counting from 0 and running `n` times: `i < n`.

| Use | When |
|---|---|
| `for` | known number of iterations (most common) |
| `while` | unknown count (reading a file, a DB, etc.) |
| `do-while` | must run at least once (rare) |

- **Debugging**: set a breakpoint, then Run, then Step Over/Into, and watch the variables.

---

## 8. OOP: Classes and Objects

- **Object** = something with **state** (properties/variables) and **behavior** (methods).
- **Class** = blueprint or design. **Object** = actual instance created from the class (by the JVM).
- **Instance variables** (class-level) are the object's data. **Methods** are its behaviors.

```java
class Calculator {
    int num;                                    // instance variable
    public int add(int n1, int n2) { return n1 + n2; }
}

Calculator calc = new Calculator();    // reference variable + object
int r = calc.add(4, 5);
```

- `Calculator calc` is a **reference variable** (not the object). `new Calculator()` creates the **object** in heap memory.
- **Method syntax**: `accessModifier returnType name(params) { body }`
  - `void` = returns nothing. Use `return value;` otherwise.
  - Once `return` executes, the method exits.
  - Parameters passed at call time are **arguments**.

---

## 9. Methods and Overloading

**Method overloading** (compile-time polymorphism): same name, **different parameters** (number or type).
```java
int add(int a, int b)
int add(int a, int b, int c)
double add(double a, double b)
```
- Return type alone is **not** enough to overload.

---

## 10. JVM Memory: Stack and Heap

- **Stack**: LIFO. Each method call gets its own stack frame holding **local variables** and the references.
- **Heap**: where **objects** (and their instance variables) live.
- A reference variable on the stack holds the **address** of the object on the heap.
- **Local variables**: declared inside a method (on the stack). **Instance variables**: declared in a class (in the object, on the heap).
- Two objects of the same class have separate copies of instance variables. Changing one doesn't affect the other.
- Default values: `int` is 0, `boolean` is false, objects are `null`.

---

## 11. Arrays

```java
int[] nums = {3, 7, 2, 4};            // direct values
int[] nums2 = new int[4];             // size 4, defaults to 0
nums[1] = 6;                          // index starts at 0
nums.length                           // length (property, no brackets)
```

- Fixed size. Stored in contiguous heap memory. Arrays are **objects**.
- Out of range index throws `ArrayIndexOutOfBoundsException` (a runtime error).

**Multi-dimensional**
```java
int[][] m = new int[3][4];            // 3 rows, 4 columns
m[1][2] = 5;
```
**Jagged array**: rows with different lengths
```java
int[][] j = new int[3][];
j[0] = new int[3]; j[1] = new int[4]; j[2] = new int[2];
```

**Array of objects**
```java
Student[] arr = new Student[3];       // holds 3 *references*, not 3 objects
arr[0] = new Student();               // objects must be created manually
```

**Looping**
```java
for (int i = 0; i < nums.length; i++) { }
for (int n : nums) { }                // enhanced for: no index, no counter
```
- With 2D arrays, the enhanced-for variable for an outer element is itself an array: `for (int[] row : m) for (int v : row)`.

**Drawbacks**: fixed size, slow inserts/deletes in the middle, one type only. Collections solve these.

`Math.random()` returns a double in `[0, 1)`. For ints: `(int)(Math.random() * 100)`.

---

## 12. Strings

```java
String name = "Naveen";               // String LITERAL (goes in String Constant Pool)
String s = new String("Naveen");      // creates new object on heap
```
- `String` is a **class** (capital S), not a primitive.
- **String Constant Pool**: literals with the same value share **one** object.
  ```java
  String s1 = "Hello", s2 = "Hello";
  s1 == s2;     // true (same pool object)
  ```
- Strings are **immutable**: modifying creates a new object. The old one is garbage collected if unreferenced.
- Methods: `length()`, `charAt(i)`, `concat()`, `equals()`, `hashCode()`.
- `+` is the only operator that works on Strings (concatenation).

**Mutable alternatives**

| Class | Notes |
|---|---|
| `StringBuffer` | mutable, **thread-safe** |
| `StringBuilder` | mutable, **not** thread-safe, faster |

```java
StringBuffer sb = new StringBuffer("Naveen");
sb.append(" Reddy");
sb.insert(0, "Java ");
sb.deleteCharAt(2);
sb.length();       // chars used
sb.capacity();     // default 16 (+ initial length)
String str = sb.toString();
```

---

## 13. Encapsulation, `this`, Constructors

### Encapsulation
Bind **data (private variables)** with **methods (getters/setters)** so outside code can't touch the data directly.
```java
class Human {
    private int age;
    private String name;

    public int getAge() { return age; }
    public void setAge(int age) { this.age = age; }
    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
}
```
- **Rule**: make instance variables `private`, expose via **getters/setters**. IDEs can generate them (Source, then Generate Getters and Setters).
- Naming: `getX` / `setX`.

### `this` keyword
- Refers to the **current object**.
- Used to tell the instance variable from a local one when names clash. **Local variable wins** otherwise.
  ```java
  public void setAge(int age) { this.age = age; }
  ```

### Constructors
- Special method that runs automatically on `new`. Same name as the class, **no return type**.
- If you don't write one, Java gives a **default (no-arg) constructor**.
- Once you write a parameterized constructor, the default one is **no longer** auto-generated.
- **Constructors can be overloaded.**
  ```java
  public Human() { age = 12; name = "John"; }
  public Human(int age, String name) { this.age = age; this.name = name; }
  ```
- Good place for initialization (e.g. DB connections).

---

## 14. static

`static` = belongs to the **class**, not an object. Shared by all objects, stored once.

| Thing | Behavior |
|---|---|
| **static variable** | one copy shared by all objects. Access as `ClassName.var` |
| **static method** | call with `ClassName.method()`, no object needed |
| **static block** | `static { ... }` runs **once** when the class is loaded, before constructors |

- A static method **can use static variables** directly but **cannot use instance variables** directly (it doesn't know which object). It can if you pass an object.
- `main` is `static` so the JVM can call it **without creating an object**.
- **Class loading happens once**, then object creation. Order: static block, then constructor.
- `Class.forName("ClassName")` loads a class without creating an object. It throws a checked exception.
- Static blocks initialize static variables once, unlike constructors which run per object.

---

## 15. Naming Conventions and Anonymous Objects

**Camel case**
| What | Convention | Example |
|---|---|---|
| Class / Interface | Capital first letter | `Calculator`, `Runnable` |
| Variable / Method | lowercase first letter | `showMyMarks()` |
| Constant | ALL CAPS (underscores) | `MY_DATA`, `PI` |
| Multi-word | capitalize each next word (not snake_case) | `studentName` |

**Anonymous object**: object created with no reference, used once.
```java
new A().show();
```
Each `new A()` creates a **new** object; it can't be reused.

---

## 16. Inheritance, `super`, Overriding

- **Inheritance** = a child class gets features of a parent. Keyword: `extends`. Relationship is **IS-A**.
  ```java
  class AdvCalc extends Calc { }
  ```
- Terms: parent/child = super/sub = base/derived class.
- **Multi-level** (A, B, C chain) works. **Multiple inheritance** (`extends A, B`) is **not allowed**. The reason is the **ambiguity problem** (the "diamond"): if both parents have the same method, which one runs? (Interfaces offer a workaround.)
- **HAS-A** = composition (e.g. desktop has a CPU).
- Only the `.class` file of the parent is needed to extend it.

### `super`
- Every constructor implicitly starts with `super();`, which calls the **parent constructor first**.
- Choose a parent constructor: `super(5);`
- `this(...)` calls another constructor of the **same class**.
- Every class implicitly **extends `Object`**.

### Method overriding
- Child provides its **own implementation** of a parent method: same name, same parameters.
```java
class A { public void show() { System.out.println("A"); } }
class B extends A {
    @Override
    public void show() { System.out.println("B"); }
}
```
- **Overloading** is the same class, different params, decided at compile time.
- **Overriding** is parent/child, same signature, decided at run time.

---

## 17. Packages and Access Modifiers

### Packages
- Folders for classes. Declare at top of file: `package tools;`
- To use a class from another package: `import tools.Calc;`
- `import tools.*;` imports all classes in that package (not sub-packages).
- `java.lang.*` is **imported by default** (String, System, Math, etc.). Others such as `java.util.*` need an import.
- Package names are usually the **reversed domain**: `com.google.calculation` (keeps them unique).
- Put the class with `main` outside the packages for easy access.

### Access modifiers

| Modifier | Same class | Same package | Subclass (other pkg) | Everywhere |
|---|:-:|:-:|:-:|:-:|
| `private` | yes | no | no | no |
| *(default)* | yes | yes | no | no |
| `protected` | yes | yes | yes | no |
| `public` | yes | yes | yes | yes |

**Best practice**: classes `public`, instance variables `private`, methods mostly `public`, `protected` only for subclass-only access, avoid default. One public class per file.

---

## 18. Polymorphism

*Many forms or behaviors.*

| Type | Also called | Example |
|---|---|---|
| **Compile-time** | early binding | method **overloading** |
| **Run-time** | late binding | method **overriding** (dynamic method dispatch) |

### Dynamic method dispatch
**Parent reference, child object**. The method that runs depends on the **object**, not the reference type.
```java
A obj = new A();  obj.show();   // A's show
obj = new B();    obj.show();   // B's show
obj = new C();    obj.show();   // C's show
```
- Works only with inheritance. `D` must extend `A`.
- Real use: a `Developer` doesn't depend on `Laptop` or `Desktop`. It depends on `Computer` (**loose coupling**).
  ```java
  void devApp(Computer comp) { comp.code(); }
  ```

---

## 19. final, Object class, Casting, Wrapper classes

### `final`
| On | Effect |
|---|---|
| variable | constant, value can't change |
| method | can't be **overridden** |
| class | can't be **extended** (no inheritance) |

### `Object` class (root of all classes)
- Common methods: `toString()`, `equals()`, `hashCode()`.
- `println(obj)` automatically calls `toString()`. Default output looks like `ClassName@hexHash`. **Override** it for readable output.
- Default `equals()` compares **references (memory)**, so override it to compare values.
- Rule: if you override `equals`, override `hashCode` too. IDEs can generate all three (Source, then Generate).

### Upcasting and downcasting
```java
B b = new B();
A a = b;            // upcasting (implicit): child to parent
B b2 = (B) a;       // downcasting (explicit): parent ref back to child
```
- A parent reference can only call methods **defined in the parent**. To reach child-only methods, downcast.

### Wrapper classes
Primitives are not objects. Collections need objects, so each primitive has a wrapper:

`int` is `Integer`, `char` is `Character`, `double` is `Double`, `long` is `Long`, `boolean` is `Boolean`, etc.

```java
Integer n = 8;                 // autoboxing (primitive to object)
int x = n;                     // auto-unboxing (object to primitive)
int num = Integer.parseInt("12");   // String to int
n.intValue();
```
- `new Integer(8)` is **deprecated**.
- That is why Java is not a "pure" object-oriented language.

---

## 20. Abstract classes, Inner classes, Interfaces

### Abstract
```java
abstract class Car {
    public abstract void drive();        // declared, no body
    public void playMusic() { ... }      // normal method allowed
}
class WagonR extends Car {
    public void drive() { ... }         // must implement
}
```
- An **abstract method** only declares. A class with one must be `abstract`.
- **Cannot instantiate** an abstract class, but you **can** have a reference of it: `Car c = new WagonR();`.
- An abstract class can have normal methods or no abstract methods.
- A subclass must implement all abstract methods, or itself be abstract.
- A **concrete class** is a non-abstract class that you can instantiate.

### Inner classes
```java
class A {
    class B { void config() {} }
}
A obj = new A();
A.B obj1 = obj.new B();       // needs outer object
```
- Compiles to `A$B.class`.
- **static inner class**: no outer object needed: `A.B b = new A.B();`. An outer (top-level) class can't be `static`.

### Anonymous inner class
Implement or override on the fly, with no named class:
```java
A obj = new A() {
    public void show() { System.out.println("new show"); }
};
```
Works with classes, abstract classes and interfaces. Compiles to `Demo$1.class`.

### Interfaces
```java
interface A { void show(); void config(); }   // methods are public abstract by default
class B implements A { public void show(){} public void config(){} }
```
- Can't be instantiated, but you can have a reference. Used for **design/contracts**.
- Variables are implicitly `public static final` (constants).
- **A class can implement multiple interfaces** (`implements A, X`).
- `class extends class`, `class implements interface`, `interface extends interface`.
- A reference of interface type only sees that interface's methods.

**Abstract class vs Interface**
| | Abstract class | Interface |
|---|---|---|
| Inheritance | single `extends` | multiple `implements` |
| Methods | abstract + concrete | all abstract (mostly) |
| Variables | any | constants only |

**Types of interfaces**
- **Normal**: 2 or more methods.
- **Functional / SAM** (Single Abstract Method): exactly one abstract method.
- **Marker**: no methods (e.g. `Serializable`). It signals permission or a capability to the compiler/JVM.

---

## 21. Enums and Annotations

### Enum
Named constants. An enum is a **class** and each constant is an **object**.
```java
enum Status { Running, Failed, Pending, Success }

Status s = Status.Running;
s.ordinal();               // index (0-based)
Status.values();           // array of all constants
```
- Works in `switch` (use constant names without the enum prefix in `case`).
- Compare with `==`.
- Can have fields, constructors (private) and methods:
  ```java
  enum Laptop {
      MacBook(2000), XPS(2200), Surface, ThinkPad(1800);
      private int price;
      Laptop() { price = 500; }
      Laptop(int price) { this.price = price; }
      public int getPrice() { return price; }
  }
  ```
- Enums extend `java.lang.Enum` and can't extend other classes.

### Annotations
Metadata for the compiler or runtime. They don't change program logic.
- `@Override`: compile-time check that you are really overriding. Catches typos.
- `@Deprecated`: marks as outdated.
- `@SuppressWarnings`, `@SafeVarargs`, `@FunctionalInterface`.
- Frameworks like Hibernate and Spring rely heavily on annotations.

---

## 22. Functional Interfaces and Lambdas

- `@FunctionalInterface`: makes the compiler enforce exactly **one** abstract method.

```java
@FunctionalInterface
interface A { void show(int i); }
```

### Lambda expression (Java 8)
A short syntax for an anonymous class implementing a functional interface.
```java
// Anonymous class
A obj = new A() { public void show(int i) { System.out.println(i); } };

// Lambda
A obj = (int i) -> System.out.println(i);
A obj = i -> System.out.println(i);           // type + parens optional (one param)
```

Rules:
- Parameters, then `->`, then body.
- Single statement: no `{}` and no `;` needed.
- If the single statement is an expression returning a value, `return` is implicit:
  ```java
  A add = (i, j) -> i + j;
  ```
- Multiple statements need `{ }` and an explicit `return`.
- **Only works with functional interfaces.**
- **No separate `.class` file** is generated for lambdas.

---

## 23. Exceptions

### Error types
| Type | When | Example |
|---|---|---|
| **Compile-time** | syntax errors | `System.out.Print()` |
| **Run-time** (exception) | while running | divide by zero |
| **Logical** | wrong output, no crash | `2+2` gives `5` |

An uncaught exception **stops** the program.

### try / catch / finally
```java
try {
    int j = 18 / i;
} catch (ArithmeticException e) {
    System.out.println("cannot divide by zero");
} catch (ArrayIndexOutOfBoundsException e) {
    System.out.println("stay in limit");
} catch (Exception e) {          // parent class goes LAST
    System.out.println("something went wrong");
} finally {
    // ALWAYS runs (exception or not): cleanup
}
```
- Only the first matching `catch` runs. Put the **parent exception last**, otherwise "unreachable code" compile error.
- `finally`: use it to **close resources**. `try` can be used with just `finally`.
- Only put **critical** statements in `try`.

### Exception hierarchy
```
Object
 └── Throwable
      ├── Error            (can't handle: OutOfMemoryError, etc.)
      └── Exception
           ├── RuntimeException   -> UNCHECKED (optional to handle)
           │     ArithmeticException, ArrayIndexOutOfBounds, NullPointerException
           └── others             -> CHECKED (compiler FORCES you to handle)
                 IOException, SQLException, ClassNotFoundException
```

### throw vs throws
- **`throw`**: manually throw an exception object.
  ```java
  throw new ArithmeticException("I don't want zero");
  ```
- **`throws`**: declare in the method signature that **the caller must handle it** ("ducking" the exception).
  ```java
  void show() throws ClassNotFoundException { ... }
  ```
  Don't use `throws` on `main`: it passes the problem to the JVM, which just stops.
- `e.printStackTrace()` prints the call trace (useful for debugging).

### Custom exception
```java
class NaveenException extends Exception {          // or RuntimeException
    public NaveenException(String msg) { super(msg); }
}
```

---

## 24. User Input and Resources

### Scanner (preferred, Java 5+)
```java
Scanner sc = new Scanner(System.in);
int n = sc.nextInt();
String line = sc.nextLine();
sc.close();
```
(`import java.util.Scanner;`)

### BufferedReader (older)
```java
BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
int n = Integer.parseInt(br.readLine());   // readLine returns a String
br.close();
```
- `System.in.read()` returns the **ASCII value of one character** (not useful alone).
- It throws `IOException` (checked), so you must handle it.
- Always **close resources**.

### try-with-resources (auto-close)
```java
try (BufferedReader br = new BufferedReader(new InputStreamReader(System.in))) {
    int n = Integer.parseInt(br.readLine());
}   // closed automatically (class implements AutoCloseable)
```

---

## 25. Threads

- **Multitasking** = OS runs many programs. **Thread** = smallest unit of execution inside a program. Threads share resources.
- Without threads, code runs line by line. A thread lets two things run **concurrently**.

### Two ways to create threads
```java
// 1. extend Thread
class A extends Thread {
    public void run() { ... }          // code to run
}
new A().start();                       // start() NOT run()

// 2. implement Runnable (preferred: you can still extend another class)
class B implements Runnable { public void run() { ... } }
Thread t = new Thread(new B());
t.start();

// 3. Lambda (Runnable is a functional interface)
Thread t = new Thread(() -> System.out.println("Hi"));
t.start();
```

### Useful methods
| Method | Meaning |
|---|---|
| `start()` | creates the new thread, which then calls `run()` |
| `Thread.sleep(ms)` | pause (throws `InterruptedException`) |
| `join()` | wait for a thread to finish |
| `setPriority(1..10)` / `getPriority()` | only a **hint** to the scheduler. Default is 5 |
| `wait()` / `notify()` | wait and resume |

- The **scheduler** decides which thread runs. Output order is not guaranteed.

### Race condition and `synchronized`
- Two threads changing a shared variable (e.g. `count++` is read, add, write) gives **wrong results**.
- **Fix**: `synchronized` on the method means only **one thread at a time**.
  ```java
  public synchronized void increment() { count++; }
  ```
- Rule: mutation plus threads is dangerous. Use immutable data or make it thread-safe.

### Thread life cycle
```
New → (start) → Runnable ⇄ Running → Dead
                    ↑          │
                    └ Waiting/Blocked (sleep, wait) ┘   (notify → back to Runnable)
```

---

## 26. Collections Framework

Introduced in Java 1.2 (`java.util`). Array limitations (fixed size) are solved here.

> **Collection API** = the concept. **`Collection`** = interface. **`Collections`** = utility class.

### Hierarchy
```
Iterable
  └── Collection
        ├── List   (ordered, duplicates OK, index access): ArrayList, LinkedList
        ├── Queue  (FIFO): ArrayDeque, etc.
        └── Set    (unique): HashSet (unordered), TreeSet (sorted), LinkedHashSet

Map  (key->value; NOT a Collection, but part of the API): HashMap, Hashtable, TreeMap
```
- **Stack** = LIFO. **Queue** = FIFO.

### Generics
Specify the type in `< >`, which gives compile-time safety and no casting. Use wrapper classes (`Integer`, not `int`).
```java
List<Integer> nums = new ArrayList<>();      // right-side type optional since Java 7
nums.add(6); nums.add(5);
nums.get(2);  nums.indexOf(5);  nums.size();
```

### List / Set / Map
```java
List<Integer> list = new ArrayList<>();      // allows duplicates, index
Set<Integer>  set  = new HashSet<>();        // unique, no index, no order
Set<Integer>  ts   = new TreeSet<>();        // unique + SORTED

Map<String,Integer> marks = new HashMap<>();
marks.put("Naveen", 56);                     // put() adds OR replaces if key exists
marks.get("Naveen");
marks.keySet();  marks.values();  marks.remove("Naveen");
for (String k : marks.keySet()) System.out.println(k + " " + marks.get(k));
```
- Map keys are a **set** (unique). Values can repeat.
- **Hashtable** = synchronized. **HashMap** = not synchronized.

### Iterating
```java
for (int n : nums) { }
Iterator<Integer> it = nums.iterator();
while (it.hasNext()) System.out.println(it.next());
```

### Sorting
```java
Collections.sort(nums);                                     // natural order

// Comparator: custom sort logic (functional interface)
Collections.sort(nums, (i, j) -> i % 10 > j % 10 ? 1 : -1);
```
- `compare(a, b)`: return **positive** to swap (a goes after b), otherwise no swap.
- **Comparable** (`compareTo`): the class defines its own natural order. **Comparator** is an external, custom order.
  ```java
  class Student implements Comparable<Student> {
      int age;
      public int compareTo(Student that) { return this.age > that.age ? 1 : -1; }
  }
  ```

---

## 27. Streams, Optional, Method References

### Stream API (Java 8)
Process collections in a functional style. A stream **doesn't modify** the source and **can be used only once**.

```java
List<Integer> nums = Arrays.asList(4, 5, 7, 2, 6);

int result = nums.stream()
        .filter(n -> n % 2 == 0)       // keep even   (Predicate)
        .map(n -> n * 2)               // transform   (Function)
        .reduce(0, (c, e) -> c + e);   // combine to ONE value (BinaryOperator)
```

| Operation | Purpose | Functional interface |
|---|---|---|
| `filter` | keep matching items | `Predicate<T>` (`test`) |
| `map` | transform each item | `Function<T,R>` (`apply`) |
| `reduce` | fold into one value | `BinaryOperator` |
| `forEach` | do something with each | `Consumer<T>` (`accept`) |
| `sorted` | sort | |
| `toList()` | collect to list | |

- `list.forEach(n -> System.out.println(n));` is the short way to iterate.
- `mapToInt(i -> i).sum()` gives an `IntStream`.
- **`parallelStream()`**: uses multiple threads. Good for heavy, independent work. Don't use it for order-dependent work like sorting.

### Optional (Java 8)
Avoids `NullPointerException`.
```java
Optional<String> name = names.stream()
        .filter(s -> s.contains("x"))
        .findFirst();
System.out.println(name.orElse("Not found"));    // safe default
```
- `.get()` on an empty Optional throws `NoSuchElementException`.

### Method references (`::`)
Shorthand when the lambda only calls a method.
```java
names.stream().map(String::toUpperCase)      // instead of s -> s.toUpperCase()
names.forEach(System.out::println)           // instead of s -> System.out.println(s)
names.stream().map(Student::new)             // CONSTRUCTOR reference
```

---

## 28. Modern Java: var, sealed, records

### `var` (Java 10), local variable type inference
```java
var b = 8;                    // type inferred as int at COMPILE time (still statically typed)
var obj = new ArrayList<String>();
```
- **Only for local variables**, not fields.
- **Must be initialized**: `var c;` is an error.
- Not allowed for array element type: `var[] x`.
- `var` can be a variable name, but **not a class name**.

### Sealed classes / interfaces (Java 17)
Restrict which classes may extend.
```java
sealed class A permits B, C { }
final class B extends A { }
non-sealed class C extends A { }
```
- Subclasses must be **`final`**, **`sealed`** or **`non-sealed`**.
- For **interfaces**, subtypes may only be `sealed` or `non-sealed` (no `final`).
- `permits` goes after `extends`/`implements`.

### Records (Java 16+), data carrier classes
```java
record Alien(int id, String name) { }
```
Auto-generates: a private final field per component, a **canonical constructor**, accessors `id()` and `name()` (no `get` prefix), `equals()`, `hashCode()` and `toString()`.

- Fields are **immutable** (no setters).
- A record **can't extend a class** (it can implement interfaces).
- Only **static** extra fields are allowed.
- Methods (normal and static) are allowed.
- **Compact constructor** for validation:
  ```java
  record Alien(int id, String name) {
      Alien {
          if (id == 0) throw new IllegalArgumentException("ID cannot be zero");
      }
  }
  ```

---

## 29. Quick Revision Cheat-Sheet

**Common compile/run errors**
- `cannot find symbol`: typo, or missing import or object.
- `possible lossy conversion`: need explicit cast or suffix (`f`, `L`).
- `ArrayIndexOutOfBoundsException`: index must be `0..length-1`.
- `NullPointerException`: calling a method on `null`.
- `cannot make a static reference to a non-static method`: need an object.

**One-liners to remember**
- JVM runs bytecode. JRE = JVM + libs. JDK = JRE + compiler.
- Primitive default: double for decimals, int for whole numbers.
- `==` compares references for objects (Strings in the pool are shared). Use `.equals()`.
- Strings are immutable. Use `StringBuilder` or `StringBuffer` to modify.
- Java has no multiple inheritance of classes (ambiguity). Use interfaces.
- Overloading is compile-time. Overriding is run-time.
- `static` belongs to the class. `this` is the current object. `super` is the parent.
- Constructors: same name as the class, no return type, can be overloaded.
- Abstract classes can't be instantiated. Interfaces are 100% contracts (mostly).
- Checked exceptions must be handled or declared with `throws`. Unchecked ones needn't be.
- `finally` always runs (cleanup). Parent exception goes last in `catch`.
- `synchronized` prevents race conditions. Use `start()`, not `run()`, to launch a thread.
- Lambdas only work with functional interfaces (one abstract method).
- Stream: `filter`, then `map`, then `reduce`. A stream is used once.
- `Optional` avoids `NullPointerException`. `var` is local only. Records are immutable data classes.

**Class design checklist**
1. `private` fields, then getters/setters
2. Constructors (default and parameterized)
3. Override `toString`, `equals`, `hashCode`
4. Program to an interface or parent type (loose coupling)
5. Use `@Override`
