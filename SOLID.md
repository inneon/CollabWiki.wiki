## 📌 Summary

SOLID is an acronym for five design principles that help engineers write code that is modular, testable, and maintainable. These principles are language-agnostic and can be applied across backend, frontend, and systems design.

---

## ✅ The Principles

### S — **Single Responsibility Principle (SRP)**  
A module or class should have one and only one reason to change.  
*Do one thing, and do it well.*

```
// ❌ A service with multiple responsibilities
class UserService {
  registerUser(user: User) { /* ... */ }
  sendWelcomeEmail(user: User) { /* ... */ }
  logActivity(user: User) { /* ... */ }
}

// ✅ Split by responsibility
class UserRegistrar {
  register(user: User) { /* ... */ }
}

class EmailService {
  sendWelcomeEmail(user: User) { /* ... */ }
}

class AuditLogger {
  logActivity(user: User) { /* ... */ }
}
```

### O — **Open/Closed Principle (OCP)**  
Software entities should be open for extension, but closed for modification.  
*You should be able to extend behavior without modifying existing code.*

```
// ❌ Adding logic by modifying a function
function calculateDiscount(user: User) {
  if (user.type === 'standard') return 0.05;
  if (user.type === 'premium') return 0.2;
  if (user.type === 'vip') return 0.3;
}

// ✅ Open for extension via polymorphism
interface DiscountStrategy {
  calculate(user: User): number;
}

class StandardDiscount implements DiscountStrategy {
  calculate() { return 0.05; }
}

class PremiumDiscount implements DiscountStrategy {
  calculate() { return 0.2; }
}

class VIPDiscount implements DiscountStrategy {
  calculate() { return 0.3; }
}
```

### L — **Liskov Substitution Principle (LSP)**  
Subtypes must be substitutable for their base types.  
*If code uses a base type, it should work the same with any derived type.*

```
// ❌ A subclass that breaks expectations
class Bird {
  fly() { /* ... */ }
}

class Ostrich extends Bird {
  fly() { throw new Error("I can't fly!"); }
}

// ✅ Better to separate capabilities
interface Bird {}
interface FlyingBird extends Bird {
  fly(): void;
}
```

### I — **Interface Segregation Principle (ISP)**  
No client should be forced to depend on methods it does not use.  
*Prefer small, role-specific interfaces over large, general-purpose ones.*

```
// ❌ Fat interface
interface Machine {
  print(): void;
  scan(): void;
  fax(): void;
}

// ✅ Split by responsibility
interface Printer {
  print(): void;
}

interface Scanner {
  scan(): void;
}
```

### D — **Dependency Inversion Principle (DIP)**  
High-level modules should not depend on low-level modules; both should depend on abstractions.  
*Details depend on abstractions, not the other way around.*

```
// ❌ High-level code depends on low-level details
class OrderService {
  private db = new MongoClient();

  save(order: Order) {
    this.db.insert(order);
  }
}

// ✅ Depends on abstraction
interface OrderRepository {
  save(order: Order): void;
}

class MongoOrderRepository implements OrderRepository {
  save(order: Order) { /* insert into MongoDB */ }
}

class OrderService {
  constructor(private repo: OrderRepository) {}
  save(order: Order) {
    this.repo.save(order);
  }
}
```

---

## 🔍 Why SOLID Matters

- Encourages composability and reusability
- Reduces coupling and improves testability
- Simplifies reasoning and refactoring
- Supports TDD and clean architecture

---

## ⚠️ Common Pitfalls

| ❌ Anti-Pattern                        | ✅ Better Practice                                |
|--------------------------------------|--------------------------------------------------|
| One class handles multiple concerns  | SRP: Split into separate focused components      |
| Change existing logic for every new case | OCP: Add behavior with strategy or polymorphism |
| Subclass violates base assumptions   | LSP: Preserve expected behavior of base classes  |
| Massive “god” interfaces             | ISP: Break into smaller, role-specific contracts |
| High-level logic depends on details  | DIP: Use abstractions for services/integrations  |

---

## 📚 Further Reading

- Robert C. Martin — *Agile Software Development, Principles, Patterns, and Practices*
- "SOLID Principles Explained" — [solidprinciples.com](https://solidprinciples.com/)
- Kent C. Dodds — [AHA Programming](https://kentcdodds.com/blog/aha-programming)

---