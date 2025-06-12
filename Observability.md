# 📓 Observability

## 📌 Summary

**Observability** is the ability to understand what’s happening inside a system based on the outputs it produces — especially during failure or degraded performance.

A well-observable system answers questions like:
- What is the system doing right now?
- Why did something go wrong?
- What impact did this failure have on users?

It’s more than just logging — observability involves a **structured approach to emitting, collecting, and analyzing signals**: logs, metrics, and traces.

---

## ✅ Key Signals

### 📝 Logs
- Human-readable, timestamped records of events.
- Should include context (e.g. request ID, user ID, operation).
- Use structured logging (not plain text).

```ts
logger.info('User login attempt', {
  userId: user.id,
  ip: req.ip,
  requestId: req.headers['x-request-id']
});
```

---

### 📊 Metrics
- Aggregated numerical data (counters, gauges, histograms).
- Useful for dashboards, alerts, and trend analysis.
- Examples: request counts, DB query durations, queue sizes.

```ts
metrics.increment('auth.login.success');
metrics.observe('auth.response_time', durationMs);
```

---

### 🧵 Traces
- Show the path of a single request through distributed systems.
- Use spans to measure sub-operations (e.g. DB calls, HTTP requests).
- Great for debugging latency and failures.

```ts
const span = tracer.startSpan('email.send');
try {
  await emailService.send(to, subject, body);
  span.setStatus({ code: SpanStatusCode.OK });
} catch (err) {
  span.setStatus({ code: SpanStatusCode.ERROR, message: err.message });
  throw err;
} finally {
  span.end();
}
```

---

## 📏 Best Practices

| ✅ Do This                            | ❌ Not This                                  |
|--------------------------------------|----------------------------------------------|
| Structure your logs as JSON          | Write freeform log lines                     |
| Include request/user IDs in logs     | Log without correlation                      |
| Use log levels meaningfully          | Overuse `console.log` or always `debug`      |
| Emit metrics for key operations      | Wait until performance is an issue           |
| Trace across service boundaries      | Only trace within a single service           |
| Alert on symptoms, not causes        | Alert only on logs or exceptions             |

---

## 🧪 Development Tips

- Use **request ID middleware** to propagate traceability.
- Stub metric emitters in tests to avoid noise.
- Log **why** something happened, not just what.

```ts
// Express middleware to attach a request ID
app.use((req, res, next) => {
  req.requestId = req.headers['x-request-id'] || uuidv4();
  next();
});
```

---

## 🎯 Goals of Observability

A system is *observable* if:
- You can debug failures without reproducing them.
- You can answer “what changed?” when something breaks.
- You can correlate symptoms (e.g. high latency) with causes (e.g. downstream errors).

This enables faster incident resolution, more reliable deployments, and better user experience.

---

## 📚 Further Reading

- [The Three Pillars of Observability](https://logz.io/blog/monitoring-vs-observability/)
- [OpenTelemetry](https://opentelemetry.io/docs/) — industry-standard framework for traces, metrics, logs.
- [Google SRE Book: Monitoring Distributed Systems](https://sre.google/sre-book/monitoring-distributed-systems/)

