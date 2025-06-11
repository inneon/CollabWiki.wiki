# 🧭 Domain-Driven Design (DDD)

## 📌 Summary

Domain-Driven Design (DDD) is an approach to software design that emphasizes deep alignment between the business domain and the code. It encourages breaking systems into well-defined domains and modeling business logic explicitly.

DDD is particularly useful in complex systems where technical and business concerns are deeply intertwined.

---

## ✅ Core Concepts

### 🗺️ Domain  
The subject area your application is built to serve — e.g., logistics, payments, scheduling.

### 🧠 Model  
An abstraction of domain knowledge — implemented in code — that reflects real-world concepts.

### 🏛️ Bounded Context  
An explicitly defined boundary where a particular model is applied consistently. Different contexts may model the same concepts differently.

> *In the "Inventory" context*:
> 
> "Product" means a physical item with a SKU and stock levels.
>
> *In the "Marketing" context*:
>
> "Product" means a catalog entry with a name, description, and promotions.
>
> Each context defines its own model of "Product" based on its own needs. When talking about "Product" it is extremely important to be clear on which of the contexts you mean, and not to use or imply a Inventory "Product" within the Marketing context or vice-versa.

### 🧱 Aggregates  
Clusters of domain objects that are treated as a single unit for data changes. Each aggregate has one *root entity* that enforces consistency.

```
// Aggregate Root
class Order {
  private items: OrderItem[] = [];
  private status: 'pending' | 'confirmed' = 'pending';

  addItem(productId: string, quantity: number) {
    if (this.status !== 'pending') {
      throw new Error('Cannot add items to a confirmed order');
    }
    this.items.push(new OrderItem(productId, quantity));
  }

  confirm() {
    if (this.items.length === 0) {
      throw new Error('Cannot confirm empty order');
    }
    this.status = 'confirmed';
    DomainEvents.raise(new OrderConfirmed(this));
  }
}
```

### 🗣️ Ubiquitous Language  
A shared vocabulary between developers and domain experts, used in code, conversations, and documentation.

---

## 🔍 Best Practices

- **Model behavior, not just data**  
  Use domain objects to encapsulate business rules, not just to hold fields.

- **Use explicit boundaries**  
  Separate subdomains with clearly defined interfaces (e.g., via events, APIs, or dependency inversion).

- **Keep core domain logic pure**  
  Domain logic should not depend on frameworks, databases, or UI concerns. Infrastructure belongs at the edges.

- **Persist aggregates, not entities**  
  Save and load domain aggregates as a whole, not piecemeal by their parts.

- **Prefer intention-revealing names**  
  Code should reflect the ubiquitous language and be understandable by domain experts.

---

## ⚠️ Common Pitfalls

| ❌ Don’t do this                         | ✅ Do this instead                          |
|-----------------------------------------|---------------------------------------------|
| Expose domain models directly in APIs   | Use DTOs to separate internal representations |
| Let the database shape your design      | Let the domain model drive persistence needs |
| Mix domain and infrastructure logic     | Isolate side effects behind interfaces       |
| Model only CRUD behavior                | Capture domain invariants and business rules |

---

## 📚 Further Reading

- Eric Evans — *Domain-Driven Design: Tackling Complexity in the Heart of Software*
- Vaughn Vernon — *Implementing Domain-Driven Design*
- https://dddcommunity.org
