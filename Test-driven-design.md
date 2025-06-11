# 🧪 Test-Driven Development (TDD) Guidelines

## 📌 Summary

Test-Driven Development (TDD) is a development practice where tests are written *before* the implementation. It helps ensure correctness, guide design, and improve confidence in change. This guide outlines how to apply TDD effectively in our codebase, with practical examples and expectations.

---

## ✅ Core Principles

1. **Write tests first**  
   Begin every feature or fix by writing a failing test that describes the expected behavior.

2. **Follow the Red → Green → Refactor cycle**  
   - *Red*: Write a test that fails (compilation errors count).  
   - *Green*: Write the simplest code to make the test pass.  
   - *Refactor*: Improve the code (and tests) without changing behavior.

3. **One assertion per test** (preferably)  
   Each test should verify a single behavior. It keeps failures clear and makes intent explicit.

4. **Use the AAA pattern**  
   Tests should follow the *Arrange – Act – Assert* structure for readability and consistency.

```ts
test('calculates discount for premium user', () => {
  // Arrange
  const user = { type: 'premium' };
  const cart = new Cart(user);

  // Act
  const discount = cart.calculateDiscount();

  // Assert
  expect(discount).toBe(0.2);
});
```

---

## 🔍 Best Practices

### ✳️ Start with the public interface  
Write tests against the *external behavior* of a module, not its internals. This leads to better abstractions and looser coupling.

- **Bad**: Testing internal utility functions or implementation details.
- **Good**: Testing what the component or class *does*, not *how* it does it.

```
// ❌ Don't
expect(array.length).toBe(3); // You're testing JavaScript

// ✅ Do
expect(getActiveUsernames(users)).toEqual(['alice', 'bob']);
```

### 🧩 Design with tests in mind  
TDD encourages decoupled, composable, and testable design. If something is hard to test, that’s often a sign it should be redesigned.  
Favor injecting dependencies and separating side effects from pure logic.

### ❌ Avoid over-testing  
Don't test the language or libraries—test your own logic.

### 🔄 Use descriptive test names  
Write test names as if they were sentences explaining the behavior under test.

```
// Good
test('returns empty array when no users are active', () => {
  ...
});
```

---

## ⚠️ Common Anti-Patterns

| ❌ Don't                         | ✅ Do                              |
|----------------------------------|-----------------------------------|
| Write implementation first       | Start with a failing test         |
| Test multiple behaviors at once  | Use separate tests per behavior   |
| Use random or complex test data  | Use minimal, descriptive fixtures |
| Test everything blindly          | Focus on core behavior and edges  |

--- 

## Red–Green–Refactor Example (React)

```
// Red: Write the test first
test('shows error message when login fails', async () => {
  render(<LoginForm />);
  fireEvent.click(screen.getByText('Submit'));

  await waitFor(() => {
    expect(screen.getByText('Login failed')).toBeInTheDocument();
  });
});

// Green: Minimal code to pass the test
const LoginForm = () => {
  const [error, setError] = useState(false);
  const handleSubmit = () => setError(true);
  return (
    <div>
      <button onClick={handleSubmit}>Submit</button>
      {error && <span>Login failed</span>}
    </div>
  );
};
```

---

# 📚 Further Reading

* Kent Beck — Test-Driven Development: By Example
* Martin Fowler — [TDD in Practice](https://martinfowler.com/articles/tdd.html)
* [Jest Docs](https://jestjs.io/docs) — Testing framework used in our codebase
