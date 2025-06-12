# 🧩 Ports and Adapters Architecture (Hexagonal)

## 📌 Summary

Ports and Adapters (aka Hexagonal Architecture) is an architectural style that decouples core application logic from infrastructure and external systems. The goal is to make the core domain model framework-agnostic and easily testable, while isolating side effects behind interfaces.

---

## ✅ Core Concepts

### 🧠 Application Core  
Contains business logic and domain models. It knows nothing about frameworks, databases, or UI.

### 🔌 Ports  
Interfaces that represent *what the application needs* or *what it offers*.  
- **Inbound ports** define use cases (e.g. `CreateOrder`, `AuthenticateUser`).  
- **Outbound ports** define dependencies (e.g. `UserRepository`, `PaymentGateway`).

### 🧱 Adapters  
Concrete implementations of ports that integrate with external concerns: HTTP APIs, databases, queues, etc.

### 📦 Isolation  
The core depends only on *abstractions* (ports), never directly on frameworks or infrastructure.

---

## 🔍 Best Practices

- **Keep the domain pure**  
  Core logic should have no `import` statements from web servers, ORMs, or cloud SDKs.

```
// Use case lives in the core
class CreateOrderService implements CreateOrderUseCase {
  constructor(
    private readonly orderRepo: OrderRepository,
    private readonly paymentGateway: PaymentGateway
  ) {}

  async execute(cmd: CreateOrderCommand): Promise<OrderResult> {
    const order = Order.create(cmd.items);
    await this.paymentGateway.charge(order.total, cmd.paymentSource);
    await this.orderRepo.save(order);
    return OrderResult.success(order.id); // Do not return HTTP.200 here - that is adaptor specific
  }
}
```

- **Make ports explicit**  
  Prefer interfaces with strong typing and intention-revealing names.

```
// Application Port (inbound)
interface CreateOrderUseCase {
  execute(command: CreateOrderCommand): Promise<OrderResult>;
}

// Application Port (outbound)
interface PaymentGateway {
  charge(amount: number, source: string): Promise<ChargeResult>;
}
```

- **Test core and adapters separately**  
  Unit test the core logic; use integration tests for adapters.

```
test('creates order and charges customer', async () => {
  const fakeRepo = new InMemoryOrderRepository();
  const fakePayment = new FakePaymentGateway();

  const useCase = new CreateOrderService(fakeRepo, fakePayment);
  const result = await useCase.execute(mockCommand);

  expect(result.success).toBe(true);
  expect(fakeRepo.savedOrder).toBeDefined();
});
```

- **Treat frameworks as replaceable plugins**  
  Frameworks should live at the edge of the system, not in the middle of business logic.

- **Use dependency injection to wire ports to adapters**

```
// Composition root (e.g., main.ts)
const orderRepo = new PostgresOrderRepository();
const paymentGateway = new StripePaymentGateway();
const createOrder = new CreateOrderService(orderRepo, paymentGateway);
const controller = new CreateOrderController(createOrder);

app.post('/orders', controller.handle.bind(controller));
```

---

## ⚠️ Common Pitfalls

| ❌ Don’t do this                           | ✅ Do this instead                           |
|-------------------------------------------|----------------------------------------------|
| Have core logic call `fetch` or SQL       | Use a repository or gateway interface        |
| Inject ORMs into domain models            | Keep domain models free of persistence logic |
| Handle HTTP or CLI parsing in core logic  | Keep transport-specific parsing in adapters  |
| Let framework lifecycle control the app   | Own your app structure; isolate frameworks   |

---

## 📚 Further Reading

- Alistair Cockburn — [Hexagonal Architecture](https://alistair.cockburn.us/hexagonal-architecture/)
- Matt Stine — *Migrating to Cloud-Native Application Architectures*
- Mark Seemann — *Dependency Injection in .NET* (architecture concepts are broadly applicable)
