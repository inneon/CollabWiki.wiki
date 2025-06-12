# 📓 CQRS — Command Query Responsibility Segregation

## 📌 Summary

**CQRS** stands for **Command Query Responsibility Segregation**. It’s a pattern that splits the system into two distinct paths:
- **Commands**: mutate state (create/update/delete)
- **Queries**: read state (return data only)

By separating reads and writes, we can model behavior more clearly, enforce invariants better, and optimize each path independently.

---

## ✅ Core Ideas

### 🛠 Commands  
- Change the state of the system.
- Should be **explicit** and **intention-revealing** (`CreateUserCommand`, `ApproveLoanCommand`).
- Can return an acknowledgement or result ID — but **not data**.

```ts
// Command object
class CreateOrderCommand {
  constructor(
    public readonly customerId: string,
    public readonly items: Array<{ productId: string; quantity: number }>
  ) {}
}

// Handler for the command
class CreateOrderHandler implements CommandHandler<CreateOrderCommand, string> {
  constructor(private readonly orderRepo: OrderRepository) {}

  async execute(cmd: CreateOrderCommand): Promise<string> {
    const order = Order.create(cmd.customerId, cmd.items);
    await this.orderRepo.save(order);
    return order.id;
  }
}
```

---

### 🔍 Queries  
- Never change system state.
- Return data structures (e.g. DTOs, JSON) optimized for the caller.
- Should be **side-effect free**.

```ts
// Query object
class GetOrderQuery {
  constructor(public readonly orderId: string) {}
}

// Handler for the query
class GetOrderHandler implements QueryHandler<GetOrderQuery, OrderDto> {
  constructor(private readonly orderReader: OrderReadModel) {}

  async execute(query: GetOrderQuery): Promise<OrderDto> {
    return await this.orderReader.fetchById(query.orderId);
  }
}
```

---

### 🚪 Handlers  
Each command or query has a **handler** that performs the associated logic. These handlers can implement generic interfaces:

```ts
// Generic command/query interfaces
interface CommandHandler<C, R> {
  execute(command: C): Promise<R>;
}

interface QueryHandler<Q, R> {
  execute(query: Q): Promise<R>;
}
```

---

## 🔍 Why Use CQRS?

- **Improves clarity**: Separates reads from writes at both design and implementation levels.
- **Enforces best practices**: Commands express *intent*, queries just *read*.
- **Simplifies security and validation**: Commands typically require authorization, queries often don’t.
- **Supports scalability**: Read and write models can evolve independently.

---

## ⚠️ Common Pitfalls

| ❌ Don’t do this                            | ✅ Do this instead                           |
|--------------------------------------------|----------------------------------------------|
| Use a generic `Service` with mixed methods | Split into separate command/query handlers    |
| Return full entities from commands         | Return just a success token or ID            |
| Validate business rules inside controllers | Delegate to command handlers or domain model |
| Mix side effects in queries                | Keep queries pure and side-effect free       |

---

## 🧪 Example Usage in a Web Layer

Command and query handlers are typically injected into controllers, keeping HTTP-specific concerns separated:

```ts
// Express.js route example

router.post('/orders', async (req, res) => {
  const cmd = new CreateOrderCommand(req.body.customerId, req.body.items);
  const id = await createOrderHandler.execute(cmd);
  res.status(201).json({ orderId: id });
});

router.get('/orders/:id', async (req, res) => {
  const query = new GetOrderQuery(req.params.id);
  const dto = await getOrderHandler.execute(query);
  res.json(dto);
});
```

---

## 🧪 Testing in Isolation

CQRS makes unit testing easy since logic is decoupled from transport and infrastructure:

```ts
test('create order persists aggregate', async () => {
  const repo = new InMemoryOrderRepo();
  const handler = new CreateOrderHandler(repo);

  const cmd = new CreateOrderCommand('user-123', [{ productId: 'x', quantity: 2 }]);
  const orderId = await handler.execute(cmd);

  expect(repo.saved[orderId]).toBeDefined();
});
```

---

## 📚 Further Reading

- Greg Young — [CQRS Documents and Videos](https://cqrs.files.wordpress.com/2010/11/cqrs_documents.pdf)
- Microsoft — [Introduction to CQRS](https://learn.microsoft.com/en-us/azure/architecture/patterns/cqrs)
- Jimmy Bogard — [MediatR and CQRS in .NET](https://jimmybogard.com/mediatr-and-cqrs/)
