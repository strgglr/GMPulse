# GMPulse

### Real-Time Go Runtime Visualization Platform

GMPulse is a runtime observability platform for visualizing internal Go execution behavior including **goroutine scheduling**, **G-M-P interactions**, **channel communication**, **memory allocation** and **runtime events** through an interactive dashboard.

The project aims to make Go concurrency, scheduling and runtime mechanics observable in real time.

---

## Vision

Go concurrency is powerful but often opaque.

GMPulse aims to provide a visual layer over Go runtime internals.

Questions the platform should answer:

- Which processor picked which goroutine?
- Which machine is executing which workload?
- Where are goroutines blocked?
- Which channels transmitted which values?
- What triggered memory allocation or GC activity?
- How does work stealing evolve over time?

---

## Planned Features

### Scheduler Visualization

Visualize:

- Goroutines (G)
- Machines / OS Threads (M)
- Processors (P)

Track:

- scheduling decisions
- preemption
- work stealing
- blocking states
- run queues

---

### Channel Flow Tracking

Real-time channel observability.

View:

- send operations
- receive operations
- blocked goroutines
- channel topology
- value propagation paths

---

### Runtime Event Timeline

Timeline reconstruction for:

- scheduler transitions
- goroutine lifecycle changes
- channel operations
- syscall blocking
- GC cycles
- runtime state transitions

---

### Memory & Allocation Insights

Inspect:

- heap allocations
- stack growth
- GC pressure
- allocation hotspots
- runtime memory behavior

---

### Interactive Dashboard

Live visualization dashboard displaying:

- scheduler topology
- execution graphs
- channel communication maps
- runtime metrics
- memory insights

---

## Architecture (Planned)

```text
Instrumented Go Application
        ↓
Runtime Event Collector
        ↓
Event Processing Pipeline
        ↓
Visualization Engine
        ↓
Realtime Dashboard
```

---

## Roadmap

### Phase 1 — Trace Visualization

- [ ] Parse `go tool trace`
- [ ] Scheduler event timeline
- [ ] Goroutine lifecycle visualization
- [ ] Basic dashboard

### Phase 2 — Live Runtime Agent

- [ ] Realtime runtime instrumentation
- [ ] Channel tracking
- [ ] Memory event ingestion
- [ ] Scheduler topology view

### Phase 3 — Advanced Runtime Observatory

- [ ] GMP dashboard
- [ ] Work-stealing visualization
- [ ] Allocation graphing
- [ ] Runtime deep introspection

---

## Tech Stack

- Golang
- Runtime / Trace APIs
- WebSockets
- Event Streaming
- Interactive Dashboard

---

🚧 Early design phase.
