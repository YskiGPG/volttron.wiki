# Sprint 1 Design Document
## Extending Write Access in Home Assistant Driver

---

## Context and Scope

### Context

The current VOLTTRON Home Assistant (HA) Driver supports:
- Read access for all Home Assistant entities
- Write access only for `light`, `climate`, and `input_boolean` domains

### Scope

**In Scope:**
- Architectural design to support write access for: `switch`, `cover`, `fan`, `lock`
- Analysis of Home Assistant service APIs for these domains
- Evaluation of alternative architectural approaches

**Out of Scope:**
- Code implementation (Sprint 2+)
- UI changes, performance optimization

---

## Goals and Non-Goals

### Goals
- Enable a scalable architecture for adding new write-supported domains
- Maintain clean separation of concerns between driver logic and domain-specific logic
- Minimize future modification effort when adding additional domains

### Non-Goals
- Rewriting the entire driver architecture
- Implementing plugin systems or dynamic loading

---

## Proposed Design

We propose introducing a **Strategy Pattern** with domain-specific handlers.

### Architecture Diagram

```mermaid
flowchart LR
    subgraph Driver["home_assistant.py"]
        SP["_set_point()"]
        REG["Handler Registry"]
        subgraph Handlers
            H1["SwitchHandler"]
            H2["LockHandler"]
            H3["CoverHandler"]
            H4["FanHandler"]
        end
        HTTP["HTTP Transport"]
    end
    
    SP --> REG
    REG --> Handlers
    Handlers --> HTTP
    HTTP -->|"POST"| HA["Home Assistant API"]
```

### Handler Interface

```python
class WriteHandler(ABC):
    def supports(self, domain: str) -> bool: ...
    def get_service_endpoint(self, command: str) -> str: ...
    def build_service_call(self, entity_id: str, command: str, value) -> dict: ...
```

For detailed handler implementations, see [Code Examples](Code-Examples).

### API Mapping Summary

| Domain | Commands |
|--------|----------|
| switch | turn_on, turn_off |
| lock | lock, unlock |
| cover | open, close, stop, set_position |
| fan | turn_on, turn_off, set_percentage |

For complete API endpoints and payload examples, see [API Reference](API-Reference).

---

## Alternatives Considered

### Option A — Extend Conditional Logic

Add more `elif` branches to existing `_set_point()` method.

| Pros | Cons |
|------|------|
| Minimal refactor | Complexity grows with each domain |
| Lower short-term effort | Violates Open/Closed Principle |
| | Harder to test independently |

### Option B — Domain Handler Abstraction (Recommended)

Introduce domain-specific handlers implementing a shared abstraction.

| Pros | Cons |
|------|------|
| Clear separation of concerns | Requires moderate refactoring |
| Easy extensibility | Slightly higher initial complexity |
| Better testability | |

### Comparison

| Criteria | Option A | Option B |
|----------|----------|----------|
| Implementation effort | Low | Medium |
| Scalability | Limited | Strong |
| Maintainability | Low | High |
| Long-term sustainability | Weak | Strong |

---

## Risks and Tradeoffs

### Risks
- Refactoring may introduce regression in existing write behavior
- Inconsistent service API definitions across domains may complicate handler design

### Tradeoffs
- Increased architectural complexity vs long-term maintainability
- Additional abstraction layer vs cleaner separation of concerns

---

## Open Questions

1. Should handler registration be static or dynamically discovered?
2. Should validation logic reside inside handlers or in the driver?
3. How should unsupported service responses be handled?

---

## Recommendation

**Option B (Handler Pattern)** is recommended for improved extensibility, maintainability, and architectural clarity.

---

## Related Documents

- [API Reference](API-Reference) — Complete API endpoints, payloads, and state mappings
- [Code Examples](Code-Examples) — Handler implementation examples and driver workflow![alt](url)