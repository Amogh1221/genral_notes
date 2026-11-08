# 🧠 Low Level Design (LLD) — Compact Notes

> **LLD = deciding the classes, their responsibilities, and how objects talk to each other inside ONE service.**
> HLD asks *"which services and databases?"* — LLD asks *"which classes and interfaces?"*


---

# 1️⃣ OOP Basics

| Concept | One-liner |
|---|---|
| **Class** | Blueprint. Defines fields + methods. Holds no data itself. |
| **Object** | A real instance of a class, living in memory with its own state. |
| **Constructor** | Special method that initialises an object. Same name as class, no return type. |
| **`static`** | Belongs to the *class*, not any object. Shared by all instances. |
| **`final`** | Variable: can't be reassigned. Method: can't be overridden. Class: can't be extended. |
| **Overloading** | Same method name, different parameters. Resolved at **compile time**. |
| **Overriding** | Subclass replaces parent's method. Resolved at **runtime**. |
| **Enum** | Fixed set of constants (`SpotSize.SMALL`). Great for types/status instead of strings. |
| **Access modifiers** | `private` (class only) · `protected` (package + subclasses) · `public` (all) · default (package) |

```java
class Car {
    private String color;                 // state
    private static int totalCars = 0;     // shared by all cars

    Car(String color) { this.color = color; totalCars++; }   // constructor

    void drive() { System.out.println("Driving"); }          // behaviour
    void drive(int km) { /* overloading */ }
}
```

🎤 **Class vs Object?** Class = blueprint, object = instance of it. One class → many objects.
🎤 **Overloading vs Overriding?** Overloading = same name, different params, compile-time. Overriding = child redefines parent method, runtime.
🎤 **Can we override a `static` method?** No — it's *hidden*, not overridden, because static methods bind to the class.
🎤 **Can a constructor be inherited / overridden?** No.
🎤 **What does `final` do on a class?** Prevents inheritance (e.g., `String`).

---

# 2️⃣ Four Pillars of OOP

### 🔒 Encapsulation — *hide the data, expose behaviour*
Keep fields `private`, give controlled access via methods. Nobody can put your object in an invalid state.
```java
class BankAccount {
    private double balance;
    void withdraw(double amt) {
        if (amt > balance) throw new IllegalStateException("Insufficient funds");
        balance -= amt;
    }
}
```

### 🎭 Abstraction — *show what, hide how*
Expose a simple interface, hide complexity. You call `pay()` — you don't care how the gateway works.

### 🧬 Inheritance — *reuse and specialise*
`Dog extends Animal`. Models **IS-A**. Use it only for genuine is-a; otherwise prefer composition.

### 🔀 Polymorphism — *one interface, many forms*
```java
Shape s = new Circle();   // reference of parent type
s.area();                 // Circle's version runs (runtime polymorphism)
```
💡 Runtime polymorphism is the engine behind Strategy, State, and the Open/Closed Principle.

🎤 **Encapsulation vs Abstraction?** Encapsulation = *how* you protect data (private fields + methods). Abstraction = *what* you expose (clean, minimal interface). Encapsulation is the mechanism, abstraction is the goal.
🎤 **Why is multiple inheritance not allowed in Java?** Diamond problem — ambiguity if two parents define the same method. Java allows multiple *interface* implementation instead.
🎤 **Compile-time vs runtime polymorphism?** Overloading vs overriding.
🎤 **Real-world example of each pillar?** ATM: encapsulation (PIN/balance hidden), abstraction (press "withdraw"), inheritance (SavingsAccount → Account), polymorphism (different accounts compute interest differently).

---

# 3️⃣ Class Relationships

Decide by **ownership + lifetime**.

| Relationship | Meaning | Lifetime test | Example |
|---|---|---|---|
| **Dependency** | "uses temporarily" (parameter / local var) | — | `Order.print(Printer p)` |
| **Association** | "knows about" | both independent | Teacher ↔ Student |
| **Aggregation** | "has-a", part can exist alone | part **survives** whole | Team → Players |
| **Composition** | "owns-a", part can't exist alone | part **dies with** whole | House → Rooms |
| **Inheritance** | "is-a" | — | Dog → Animal |
| **Realization** | class implements interface | — | `Car implements Vehicle` |

💡 **Shortcut:** If the part dies with the whole → composition. If it survives → aggregation.

```java
class House {
    private final List<Room> rooms = new ArrayList<>();   // composition: House creates & owns rooms
    House() { rooms.add(new Room()); }
}
class Team {
    private List<Player> players;                         // aggregation: players passed in, live on without Team
    Team(List<Player> players) { this.players = players; }
}
```

🎤 **Association vs aggregation vs composition?** Table above. Always mention the *lifetime* test.
🎤 **Has-a vs Is-a?** Composition/aggregation vs inheritance.

---

# 4️⃣ Design Principles (the "small" ones)

| Principle | Meaning | Smell it fixes |
|---|---|---|
| **DRY** | Don't Repeat Yourself — one source of truth | copy-pasted logic |
| **KISS** | Keep It Simple | clever, over-complicated code |
| **YAGNI** | You Aren't Gonna Need It — don't build for imagined futures | unused abstractions |
| **Law of Demeter** | Talk only to immediate collaborators | `a.getB().getC().getD()` chains |
| **Separation of Concerns** | Each module handles one concern | UI + DB + logic in one class |
| **High Cohesion** | A class's members all serve one purpose | "God class" |
| **Low Coupling** | Classes depend on each other minimally | change here breaks there |
| **Composition over Inheritance** | Prefer has-a; inheritance couples tightly | deep inheritance trees |

### Composition over inheritance — why?
Inheritance → tightly coupled to parent, changes ripple down, behaviours fixed at compile time (fragile base class).
Composition → swap behaviour at runtime, combine freely.

```java
interface FlyBehavior { void fly(); }
class Duck {
    private FlyBehavior fly;
    Duck(FlyBehavior f) { this.fly = f; }
    void setFly(FlyBehavior f) { this.fly = f; }   // change at runtime
}
```

🎤 **What are cohesion and coupling? What do you aim for?** High cohesion, low coupling.
🎤 **Law of Demeter example?** Instead of `order.getCustomer().getAddress().getCity()`, add `order.getShippingCity()`.
🎤 **Composition vs inheritance?** Above — give the Duck/fly example.

---

# 5️⃣ SOLID ⭐ (most important — interviewers probe this heavily)

| Letter | Principle | One-line rule |
|---|---|---|
| **S** | Single Responsibility | A class has **one reason to change** |
| **O** | Open/Closed | Open for extension, **closed for modification** |
| **L** | Liskov Substitution | Subclass must be usable **wherever parent is** |
| **I** | Interface Segregation | Many small interfaces > one fat one |
| **D** | Dependency Inversion | Depend on **abstractions**, not concretes |

### S — Single Responsibility
❌ `Report` class that formats **and** saves to disk → two reasons to change.
✅ Split: `ReportFormatter` + `ReportSaver`.
💡 "One reason to change" ≠ "one method".

### O — Open/Closed
❌ Growing `if/else` or `switch` you edit for every new type.
✅ Use polymorphism — add a new class, don't touch old code.
```java
// ❌ Bad: edit this every time a new shape arrives
double area(Object s) { if (s instanceof Circle) ... else if (s instanceof Square) ... }

// ✅ Good
interface Shape { double area(); }
class Circle implements Shape { public double area() { return Math.PI * r * r; } }
class Triangle implements Shape { public double area() { return 0.5 * b * h; } }   // new class, no edits
```

### L — Liskov Substitution
If code works with `Parent`, it must still work with any `Child` — no surprises.
⚠️ Classic violation: `Square extends Rectangle` (setting width breaks square's invariant). Also `Penguin extends Bird` where `Bird.fly()` exists.
**Fix:** Don't force inheritance; use a better hierarchy (`FlyingBird` / `Bird`) or composition.
**Rules of thumb:** child shouldn't strengthen preconditions, weaken postconditions, or throw unexpected exceptions.

### I — Interface Segregation
❌ `Worker { work(); eat(); }` → `Robot` forced to implement `eat()`.
✅ Split into `Workable` and `Eatable`.
Smell: classes with empty/`throw new UnsupportedOperationException()` methods.

### D — Dependency Inversion
High-level modules shouldn't depend on low-level ones; both depend on **abstractions**.
```java
interface Notifier { void send(String msg); }

class OrderService {
    private final Notifier notifier;                 // abstraction
    OrderService(Notifier n) { this.notifier = n; }  // injected
}
// prod: new OrderService(new EmailNotifier());
// test: new OrderService(new FakeNotifier());
```
💡 **DIP (principle) ≠ DI (technique).** DI (passing dependencies in) is *how* you achieve DIP.

🎤 **Explain SOLID with examples.** Use the five above.
🎤 **Which principle does Strategy pattern follow?** Open/Closed (+ DIP).
🎤 **Real violation of LSP?** Square/Rectangle, Penguin/Bird.
🎤 **How do SOLID principles help testing?** DIP → inject fakes; SRP → small testable units.
🎤 **Dependency Inversion vs Dependency Injection?** Principle vs technique.

---

# 6️⃣ Interface vs Abstract Class

| | **Interface** | **Abstract Class** |
|---|---|---|
| Purpose | Contract / capability ("can-do") | Shared base ("is-a-kind-of") |
| State (fields) | Only constants | Can have instance fields |
| Constructors | No | Yes |
| Multiple | A class can implement **many** | A class can extend **one** |
| Methods | Abstract (+ `default`/`static` in Java 8+) | Abstract + concrete |

**When to pick which**
- Unrelated classes share a *capability* → **interface** (`Comparable`, `Payable`).
- Closely related classes share *code + state* → **abstract class** (`Vehicle` with `fuel`, `start()`).
- Unsure? Start with an interface; it's more flexible.

🎤 **Interface vs abstract class?** Table above. Mention single vs multiple inheritance.
🎤 **Can an abstract class have a constructor?** Yes — used by subclasses via `super()`.
🎤 **Can we instantiate an abstract class?** No.

---

# 7️⃣ Concurrency Basics (needed for Parking Lot, BookMyShow, Rate Limiter, LRU...)

**Core idea:** Only *shared mutable state* needs protection. Find it first.

| Tool | Use when |
|---|---|
| **Immutable objects** | Best — no locks needed at all |
| `synchronized` / `ReentrantLock` | Guarding a compound action (check-then-act) |
| `AtomicInteger` etc. | Simple counters/flags |
| `ConcurrentHashMap` | Shared map |
| `BlockingQueue` | Producer–consumer |
| `volatile` | Visibility of a flag (not atomicity!) |

### Race condition (check-then-act)
```java
// ❌ Two threads can both see the seat as free
if (!seat.isBooked()) { seat.book(); }

// ✅ Make it atomic
synchronized (seat) { if (!seat.isBooked()) seat.book(); }
```

### Deadlock
Thread A holds lock 1 wants lock 2; Thread B holds lock 2 wants lock 1. **Fix:** always acquire locks in the same order, keep critical sections small, use `tryLock` with timeout.

### Thread-safe Singleton (holder idiom)
```java
class Config {
    private Config() {}
    private static class Holder { static final Config INSTANCE = new Config(); }
    static Config get() { return Holder.INSTANCE; }
}
```
Other options: eager init, double-checked locking with `volatile`, Java `enum` singleton.

### Producer–Consumer
```java
BlockingQueue<Task> q = new ArrayBlockingQueue<>(100);
q.put(task);          // producer: blocks if full
Task t = q.take();    // consumer: blocks if empty
```

🎤 **How do you handle concurrency in an LLD?** Find shared mutable state → prefer immutability → use lightest correct tool → keep locks small and ordered.
🎤 **How do you make a Singleton thread-safe?** Holder idiom / enum / double-checked locking with `volatile`.
🎤 **Two users try to book the same seat — what happens?** Lock per seat (or atomic compare-and-set) so only one succeeds; the other gets "already booked".
🎤 **`synchronized` vs `ReentrantLock`?** `ReentrantLock` adds `tryLock`, timeouts, fairness, multiple conditions.
🎤 **`volatile` vs `Atomic`?** `volatile` = visibility only; `Atomic` = visibility + atomic operations.

---

# 8️⃣ Design Patterns

**23 GoF patterns exist — you need ~10 well.** Learn each by the *problem it solves*.

| Category | Solves | Patterns |
|---|---|---|
| **Creational** | How objects are created | Singleton, Factory Method, Abstract Factory, Builder, Prototype |
| **Structural** | How objects are composed | Adapter, Decorator, Facade, Composite, Proxy, Bridge, Flyweight |
| **Behavioral** | How objects interact | Strategy, Observer, State, Command, Template Method, Chain of Responsibility, Iterator, Mediator, Memento, Visitor |

### 🎯 Cheat sheet — "If you see this, use that"

| Problem in interview | Pattern |
|---|---|
| Many ways to do one thing (payment, pricing, sorting) | **Strategy** |
| One change must notify many (order status, stock price) | **Observer** |
| Behaviour depends on current state (vending machine, ATM, order lifecycle) | **State** |
| Create objects by type/input (vehicle, notification channel) | **Factory** |
| Many optional constructor params | **Builder** |
| Exactly one shared instance (config, logger) | **Singleton** |
| Add features without subclass explosion (coffee + milk + sugar) | **Decorator** |
| Wrap incompatible 3rd-party API | **Adapter** |
| Simplify a complex subsystem | **Facade** |
| Tree structures (files/folders, menus) | **Composite** |
| Undo/redo, queued actions | **Command** |
| Request passes through multiple handlers (approvals, ATM cash dispenser) | **Chain of Responsibility** |
| Same workflow, few steps differ | **Template Method** |
| Lazy loading / access control / caching wrapper | **Proxy** |

---

### Creational

**Singleton** — one instance, global access. Private constructor + static getter.
- ✅ Config, logger, connection pool.
- ⚠️ Downsides: hidden global state, hard to unit test, needs thread-safety. Prefer DI of one shared instance when possible.

**Factory Method** — creation hidden behind a method; caller asks by type, not `new ConcreteClass()`.
```java
class NotificationFactory {
    Notification create(String channel) {
        return switch (channel) {
            case "email" -> new EmailNotification();
            case "sms"   -> new SmsNotification();
            default -> throw new IllegalArgumentException(channel);
        };
    }
}
```

**Abstract Factory** — creates a **family** of related objects that must match (e.g., `MacFactory` → Mac button + Mac checkbox).
💡 Factory Method = one product. Abstract Factory = family of products.

**Builder** — step-by-step construction; fixes the "telescoping constructor" problem.
```java
Pizza p = Pizza.builder().size(12).cheese(true).pepperoni(true).build();
```
Pairs well with immutable objects.

**Prototype** — create new objects by **cloning** an existing one (when construction is expensive).

---

### Structural

**Decorator** — wrap an object to add behaviour; wrappers share the same interface and can be stacked.
```java
Coffee c = new SugarDecorator(new MilkDecorator(new Espresso()));
c.cost();
```
✅ Beats inheritance: no `MilkSugarCoffee`, `MilkCoffee`... class explosion.

**Adapter** — converts one interface to another (wrap a 3rd-party SDK behind your own `PaymentGateway`).
⚠️ Adapter *translates*; Decorator *adds behaviour*; Facade *simplifies*.

**Facade** — one simple entry point to a complex subsystem. `OrderFacade.placeOrder()` internally does inventory → payment → shipping.

**Composite** — treat single objects and groups uniformly (File & Folder both have `size()`).
```java
interface Node { int size(); }
class File implements Node { int bytes; public int size() { return bytes; } }
class Folder implements Node {
    List<Node> kids = new ArrayList<>();
    public int size() { return kids.stream().mapToInt(Node::size).sum(); }
}
```

**Proxy** — stand-in with same interface that controls access. Variants: **virtual** (lazy load), **protection** (permissions), **remote**, **caching**.

**Bridge** — separate abstraction from implementation so both vary independently (Shape × Colour). **Flyweight** — share common state to save memory (characters in a text editor).

---

### Behavioral

**Strategy** — family of interchangeable algorithms behind one interface; swap at runtime.
```java
interface PaymentStrategy { void pay(int amount); }
class Checkout {
    private PaymentStrategy strategy;
    void setStrategy(PaymentStrategy s) { this.strategy = s; }
    void checkout(int amt) { strategy.pay(amt); }
}
// pass CardPayment / UpiPayment / WalletPayment
```
💡 Replaces a `switch` on type with polymorphism → Open/Closed win.

**Observer** — subject keeps a list of observers and notifies them on change. Subject doesn't know their concrete types.
```java
interface Observer { void update(String event); }
class Subject {
    private final List<Observer> obs = new ArrayList<>();
    void subscribe(Observer o) { obs.add(o); }
    void publish(String e) { obs.forEach(o -> o.update(e)); }
}
```
Used in: pub/sub, notifications, event listeners.

**State** — each state is a class; the object delegates behaviour to its current state, which also decides the next transition.
```java
interface State { void insertCoin(Machine m); void selectItem(Machine m); void dispense(Machine m); }
// IdleState, HasMoneyState, DispensingState → each calls m.setState(next)
```
💡 State vs Strategy: *State* changes itself automatically through transitions; *Strategy* is chosen from outside.

**Command** — wrap an action as an object (`execute()`, `undo()`). Enables undo/redo, queues, history.

**Template Method** — base class defines the fixed algorithm skeleton; subclasses fill in some steps. (Inheritance-based; Strategy is composition-based.)

**Chain of Responsibility** — request passes along handlers until one handles it (approval levels, logging levels, ATM note dispensing 2000→500→100).

**Iterator** — traverse a collection without exposing its internals. **Mediator** — central object coordinates others (chat room). **Memento** — save/restore state snapshots (undo). **Visitor** — add operations to a class hierarchy without modifying it.

---

### Pattern interview questions
🎤 **Singleton downsides?** Global state, hard to test, concurrency issues.
🎤 **Factory vs Abstract Factory?** One product vs a family.
🎤 **Strategy vs State?** Both swap behaviour; State transitions internally, Strategy is injected externally.
🎤 **Decorator vs Inheritance?** Runtime composition vs compile-time class explosion.
🎤 **Adapter vs Facade vs Proxy?** Adapter changes interface; Facade simplifies many classes; Proxy has same interface and controls access.
🎤 **Decorator vs Proxy?** Decorator adds behaviour; Proxy controls access/lifecycle.
🎤 **When should you NOT use a pattern?** When a plain method/class does the job — patterns add indirection.
🎤 **Which patterns for a notification system / logger / payment?** Strategy + Factory + Observer / Chain of Responsibility + Singleton / Strategy + Adapter.
🎤 **Template Method vs Strategy?** Inheritance vs composition.

---

# 9️⃣ UML (just enough)

**Class diagram** — the one that matters. Box = class (name / fields / methods).

```
┌──────────────────┐
│     Vehicle      │  ← «abstract» or italic name
├──────────────────┤
│ - plateNo: String│  - private   + public   # protected
├──────────────────┤
│ + getType()      │
└──────────────────┘
```

| Relationship | Arrow |
|---|---|
| Inheritance | solid line, **hollow triangle** → parent |
| Realization (implements) | **dashed** line, hollow triangle → interface |
| Association | plain line |
| Aggregation | line with **hollow diamond** at the whole |
| Composition | line with **filled diamond** at the whole |
| Dependency | **dashed** arrow |

**Multiplicity:** `1`, `0..1`, `1..*`, `*` written near line ends (`Order 1 ──── 1..* Item`).

- **Use-case diagram** — actors + what they can do. Great for clarifying requirements.
- **Sequence diagram** — step-by-step object interaction for one flow (place order → pay). Secondary.
- **State machine diagram** — states + transitions (vending machine, order lifecycle).

✅ In interviews: a rough readable class diagram beats perfect notation.

🎤 **Draw a class diagram for X.** Show classes, key fields/methods, relationships, multiplicities.
🎤 **Aggregation vs composition in UML?** Hollow vs filled diamond.

---

# 🔟 How to Attack Any LLD Interview (the framework)

**Typical round: 45–60 min (OOD) or 2–3 hrs (machine coding).**

```
1. CLARIFY    →  2. ENTITIES    →  3. RELATIONSHIPS  →  4. APIs/METHODS  →  5. CODE   →  6. DEFEND
 (scope,          (nouns →          (has-a / is-a)       (verbs → methods,    (clean,     (trade-offs,
  edge cases)      classes)                                interfaces)          patterns)   extensions)
```

### Step-by-step
1. **Clarify requirements** (never skip!): Who are the actors? Core features? Scale? Out of scope? Edge cases? Concurrency needed?
2. **Find entities:** underline the **nouns** in the requirements → candidate classes. Underline **verbs** → methods.
3. **Assign responsibilities:** which class owns which action? (SRP)
4. **Model relationships:** inheritance only for real is-a; otherwise composition.
5. **Find axes of change:** what's likely to vary (pricing, payment, allocation)? Put an **interface** there.
6. **Add patterns only where they earn their place.**
7. **Write code:** enums, interfaces, core classes, a small `main` demo.
8. **Talk through extensions:** "If we add X, I'd add a new class implementing Y — no edits to existing code."

### ✅ Do
- Think out loud; state assumptions.
- Use enums for types/statuses, interfaces for variation points.
- Keep classes small and cohesive.
- Handle invalid input / error cases.

### ❌ Don't
- Jump into code without clarifying.
- Over-engineer (patterns everywhere, DB/cache/threads "just in case").
- Create God classes (`ParkingLotManager` doing everything).
- Use inheritance where composition fits.

🎤 **How do you avoid over-engineering?** YAGNI — design for current requirements, refactor to an abstraction when a *second* variation actually appears.
🎤 **How do you defend your design when challenged?** Tie decisions to a requirement, mention the alternative you rejected and the trade-off; adapt gracefully to new constraints.
🎤 **How do you design so new requirements don't force rewrites?** Identify axes of change and put abstractions across them (OCP).

---

# 1️⃣1️⃣ LLD Problems — Cheat Sheet

**Practice order:** 🟢 Easy → 🟡 Medium → 🔴 Hard. Try each yourself first, *then* compare.

| Problem | Level | Key entities | Patterns / key ideas |
|---|---|---|---|
| Tic-Tac-Toe | 🟢 | Game, Board, Player, Cell | Strategy (win check), keep board generic NxN |
| Snake & Ladder | 🟢 | Game, Board, Dice, Player, Snake, Ladder | Dice as interface, queue of players |
| Library Management | 🟢 | Book, BookItem, Member, Loan, Librarian | Observer (due-date alerts), Strategy (fines) |
| Parking Lot | 🟢 | ParkingLot, Floor, Spot, Vehicle, Ticket, Payment | Strategy (spot allocation + pricing), Factory (vehicles) |
| Vending Machine | 🟡 | Machine, Inventory, Item, Coin | **State** |
| ATM | 🟡 | ATM, Card, Account, Transaction | **State**, Chain of Responsibility (cash dispensing) |
| Coffee Machine | 🟡 | Machine, Ingredient, Recipe | Concurrency (parallel outlets), inventory checks |
| Elevator System | 🟡 | ElevatorCar, Request, Controller | **Strategy** (dispatch/SCAN), State (moving/idle) |
| LRU Cache | 🟡 | Cache, Node | HashMap + Doubly Linked List; Strategy for eviction |
| Splitwise | 🟡 | User, Expense, Split, Group, Balance | Strategy (equal/exact/percent split), simplify debts |
| Logging Framework | 🟡 | Logger, LogLevel, Appender, Formatter | Singleton, Chain of Responsibility, Observer |
| Notification System | 🟡 | Notification, Channel, Template, User | Strategy/Factory (channels), Observer, retries |
| Movie Ticket Booking (BookMyShow) | 🔴 | Movie, Theatre, Screen, Show, Seat, Booking | **Concurrency** (seat locking), State, Strategy (pricing) |
| Rate Limiter | 🔴 | RateLimiter, Rule, Client | Strategy (token bucket / sliding window), thread-safety |
| Chess | 🔴 | Game, Board, Piece, Move, Player | Polymorphism per piece, Command (undo), State |
| Task Scheduler | 🔴 | Task, Scheduler, Worker | Producer–Consumer, PriorityQueue, Thread pool |
| Ride Hailing (Uber) | 🔴 | Rider, Driver, Trip, Location | Strategy (matching/pricing), State (trip), Observer |
| Food Delivery | 🔴 | Customer, Restaurant, Order, DeliveryAgent | State (order lifecycle), Strategy, Observer |
| Pub-Sub / Chat App | 🔴 | Topic, Publisher, Subscriber, Message | Observer, concurrency |
| In-Memory File System | 🔴 | File, Directory | **Composite** |

---

## 🔍 Worked Mini-Examples

### A) Parking Lot — the classic

**Clarify:** vehicle types? multiple floors? pricing (hourly/flat)? multiple entry/exit gates? payment modes?

**Entities:** `ParkingLot → Floor → ParkingSpot`, `Vehicle` (Car/Bike/Truck), `Ticket`, `Payment`.

```java
enum VehicleType { BIKE, CAR, TRUCK }
enum SpotSize   { SMALL, MEDIUM, LARGE }

abstract class Vehicle { String plate; abstract VehicleType type(); }

class ParkingSpot {
    SpotSize size; boolean occupied;
    boolean canFit(Vehicle v) { /* size compatibility */ return !occupied; }
}

interface SpotAllocationStrategy { ParkingSpot find(List<Floor> floors, Vehicle v); }  // nearest, cheapest...
interface PricingStrategy        { double price(Ticket t); }                           // hourly, flat, tiered

class ParkingLot {
    private final List<Floor> floors;
    private final SpotAllocationStrategy allocator;
    private final PricingStrategy pricing;

    Ticket park(Vehicle v)       { /* allocator.find → mark occupied → issue Ticket */ }
    double exit(Ticket t)        { /* pricing.price(t) → free spot */ }
}
```
💡 **Extension talk:** "Add EV charging spots → new `SpotSize/Type` + allocation rule. New pricing → new `PricingStrategy` class. No edits to `ParkingLot`."
⚠️ **Concurrency:** two cars grabbing the same spot → synchronise spot assignment.

### B) Vending Machine — State pattern

States: `Idle → HasMoney → Dispensing → Idle`.
Each state implements `insertCoin / selectItem / dispense / cancel`; invalid actions in a state print/throw (e.g., `selectItem` in `Idle` → "Insert money first"). Machine holds `currentState` and `setState(next)`.

### C) LRU Cache — data-structure LLD

**Need:** `get` & `put` in **O(1)**, evict least-recently-used when full.
**Solution:** `HashMap<key, Node>` + **doubly linked list** (head = most recent, tail = least recent).
- `get`: find node → move to head → return value.
- `put`: insert/update → move to head → if over capacity, remove tail + its map entry.

💡 In Java, `LinkedHashMap` with `accessOrder=true` + `removeEldestEntry` does this almost for free — but interviewers want the manual version.

### D) Splitwise — splitting logic via Strategy

```java
interface SplitStrategy { Map<User, Double> split(double total, List<User> users, Map<User,Double> input); }
// EqualSplit, ExactSplit, PercentSplit
```
Maintain a balance sheet `Map<User, Map<User, Double>>` (who owes whom). Bonus: simplify debts to minimise transactions.

### E) Rate Limiter — Strategy again

```java
interface RateLimiter { boolean allow(String clientId); }
// TokenBucket: per-client tokens + lastRefill; refill by elapsed time; consume 1 per request
// SlidingWindow, FixedWindow...
```
Per-client state in a `ConcurrentHashMap`; mention Redis for distributed setups.

---

# 1️⃣2️⃣ Machine Coding Round (India-specific)

- **What:** you get a problem statement and must build a **working, runnable** solution in ~**2–3 hours** (often at Flipkart, Uber, Swiggy, Gojek, PhonePe, Razorpay, Upstox, Navi, Udaan, Cred, etc.).
- **Judged on:** working code first, then clean design, extensibility, naming, readability, edge-case handling, and sometimes tests.
- **Reported problems:** Coffee Machine (Flipkart), Splitwise (Swiggy / Flipkart / Upstox), In-memory Task Scheduler (Uber), Snakes & Ladders, Conference Room Management (Flipkart), Online Coding Platform (Flipkart), Movie Booking, Parking Lot (Swiggy), Library Management, Ride-sharing, Food ordering, Stock Exchange (Navi), Cricket dashboard, Event calendar.

### Strategy for the 2–3 hours
1. **First 10–15 min:** read requirements twice, list entities + features, decide in-scope vs out.
2. **Next 15 min:** quick class design (entities, interfaces, services).
3. **Next 90 min:** code core flow → run it → add features in priority order.
4. **Last 15–20 min:** edge cases, input validation, clean up, add a `Main`/driver with sample commands.

✅ Always have something **runnable** at every stage. ✅ Keep in-memory storage (maps/lists) unless told otherwise. ✅ Don't add DB/UI/frameworks unless asked. ✅ Use clear package/class naming.

---

# 1️⃣3️⃣ Rapid-Fire Q&A (quick revision)

| # | Question | Short answer |
|---|---|---|
| 1 | LLD vs HLD? | Classes & interfaces inside a service vs services, DBs, scaling |
| 2 | 4 pillars? | Encapsulation, abstraction, inheritance, polymorphism |
| 3 | Class vs object? | Blueprint vs instance |
| 4 | Abstract class vs interface? | Shared code+state (single) vs contract (multiple) |
| 5 | Overloading vs overriding? | Compile-time vs runtime |
| 6 | Aggregation vs composition? | Part survives vs dies with whole |
| 7 | Composition over inheritance — why? | Flexible, runtime-swappable, less coupled |
| 8 | SRP? | One reason to change |
| 9 | OCP? | Extend via new classes, don't edit old |
| 10 | LSP? | Subtype must be substitutable (Square/Rectangle) |
| 11 | ISP? | Small focused interfaces (Worker/Robot) |
| 12 | DIP? | Depend on abstractions; inject dependencies |
| 13 | Coupling & cohesion? | Aim: low coupling, high cohesion |
| 14 | Singleton problems? | Global state, untestable, thread-safety |
| 15 | Make Singleton thread-safe? | Holder idiom / enum / DCL + volatile |
| 16 | Factory vs Abstract Factory? | Single product vs family |
| 17 | Builder — why? | Avoid telescoping constructors |
| 18 | Strategy vs State? | External swap vs internal transitions |
| 19 | Observer use cases? | Pub/sub, events, notifications |
| 20 | Decorator vs inheritance? | Runtime stacking vs class explosion |
| 21 | Adapter vs Facade? | Convert interface vs simplify subsystem |
| 22 | Which pattern for vending machine / ATM? | State |
| 23 | Which pattern for undo/redo? | Command (+ Memento) |
| 24 | Which pattern for file/folder? | Composite |
| 25 | Immutable objects — why? | Thread-safe, safely shareable |
| 26 | Entity vs value object? | Identity vs value-equality (`equals/hashCode` impact) |
| 27 | Law of Demeter? | Avoid `a.getB().getC()` chains |
| 28 | What is dependency injection? | Pass collaborators in (constructor), don't `new` them inside |
| 29 | Race condition example? | Check-then-act on shared data (double booking) |
| 30 | How to avoid deadlock? | Consistent lock ordering, `tryLock`, small critical sections |
| 31 | Data structure for LRU? | HashMap + doubly linked list |
| 32 | Data structure for elevator/scheduler? | PriorityQueue / TreeSet |
| 33 | Error handling in class design? | Exceptions for exceptional; Optional/result types for expected outcomes |
| 34 | What if requirements change? | Add new class behind existing interface (OCP) |
| 35 | When NOT to use patterns? | When simple code suffices — avoid over-engineering |

---

# 1️⃣4️⃣ Final Checklist ✅

**Concepts**
- [ ] Explain 4 pillars with an example each
- [ ] Draw all relationships with UML arrows
- [ ] Explain SOLID with a bad→good code example each
- [ ] Interface vs abstract class — when to pick
- [ ] 10 core patterns: Strategy, Observer, State, Factory, Builder, Singleton, Decorator, Facade, Command, Composite
- [ ] Write a thread-safe Singleton from memory
- [ ] Explain deadlock + race condition

**Problems (code at least these 8)**
- [ ] Parking Lot · [ ] Vending Machine · [ ] Elevator · [ ] LRU Cache
- [ ] Splitwise · [ ] Tic-Tac-Toe / Snake & Ladder · [ ] BookMyShow · [ ] Rate Limiter

**Habits**
- [ ] Always clarify requirements first
- [ ] Always state extension points
- [ ] Always mention concurrency where relevant
- [ ] Practise talking out loud

---

## 📚 Where to go deeper

- **AlgoMaster LLD course** — structured roadmap + solved problems: algomaster.io/learn/lld/how-to-learn-lld
- **Refactoring Guru** — best visual explanations of every pattern: refactoring.guru/design-patterns
- **Hyring LLD question bank** — 50 concept questions with answers: hyring.com/jobseeker-toolkit/interview-questions/technical/low-level-design
- **workat.tech Machine Coding** — real machine-coding problems (Flipkart/Uber/Swiggy style): workat.tech/machine-coding
- **Educative — Grokking the LLD Interview** — course on OOD problems using SOLID/patterns

> 💬 *"Interviewers aren't testing how many patterns you know — they're testing whether your design can absorb change."*

**Good luck! 🚀**
