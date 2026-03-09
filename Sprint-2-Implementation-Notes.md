## Introducing the Strategy Pattern for Write Access

---

## Overview

Sprint 2 focuses on applying the **Strategy Pattern** to the Home Assistant Driver's write access architecture. The goal is to prove the pattern is viable by delivering a working prototype with `SwitchHandler`, while preserving all existing write functionality for `light`, `climate`, and `input_boolean` domains.

This document records the key design decisions made during implementation and explains what is deferred to Sprint 3.

---

## Design Decision: Why Strategy Pattern

The original `_set_point()` method in `home_assistant.py` uses a growing chain of `if/elif` blocks to dispatch write commands based on entity domain:

```python
# Original pattern — violates Open/Closed Principle
if "light." in register.entity_id:
    ...
elif "input_boolean." in register.entity_id:
    ...
elif "climate." in register.entity_id:
    ...
else:
    raise ValueError("Unsupported entity")
```

**Problems with this approach:**
- Every new device type requires modifying `_set_point()` directly (violates OCP)
- Logic for different domains is mixed in a single method (violates SRP)
- Individual domain logic cannot be unit-tested in isolation

**The Strategy Pattern** solves this by defining a common interface (`WriteHandler`) and delegating domain-specific behavior to separate handler classes. The driver selects the correct handler at runtime via `HandlerRegistry`.

---

## Architecture Introduced in Sprint 2

### Class Overview

```
WriteHandler (ABC)
    ├── SwitchHandler          ← Prototype implemented in Sprint 2
    ├── LockHandler            ← Deferred to Sprint 3
    ├── CoverHandler           ← Deferred to Sprint 3
    └── FanHandler             ← Deferred to Sprint 3

HandlerRegistry
    └── get_handler(domain) → WriteHandler

Interface._set_point()
    └── Uses HandlerRegistry for switch domain
    └── Retains existing if/elif for light/climate/input_boolean (Sprint 3 migration)
```

### WriteHandler Interface

All domain handlers implement the following three methods:

| Method | Purpose |
|--------|---------|
| `supports(domain)` | Returns `True` if this handler handles the given domain |
| `get_service_endpoint(command)` | Returns the HA REST API endpoint path for a command |
| `build_service_call(entity_id, command, value)` | Returns the JSON payload dict for the API call |

### HandlerRegistry

`HandlerRegistry` holds a list of registered handlers and provides `get_handler(domain)`, which iterates through handlers until one returns `True` for `supports(domain)`.

A factory function `create_default_registry()` is provided to initialize the registry with all available handlers. In Sprint 2, only `SwitchHandler` is registered.

---

## SwitchHandler: Prototype Implementation

`SwitchHandler` is the first domain handler implemented, serving as a proof-of-concept for the entire architecture.

**Domain:** `switch`  
**Entity ID format:** `switch.<name>` (e.g., `switch.living_room_plug`)  
**Supported commands:** `turn_on`, `turn_off`

**Value mapping:**

| Registry Value | Command | API Endpoint |
|---------------|---------|--------------|
| `1` | `turn_on` | `/api/services/switch/turn_on` |
| `0` | `turn_off` | `/api/services/switch/turn_off` |

**Registry config example:**
```json
{
    "Entity ID": "switch.living_room_plug",
    "Entity Point": "state",
    "Volttron Point Name": "plug_state",
    "Units": "On / Off",
    "Units Details": "1: on, 0: off",
    "Writable": true,
    "Starting Value": 0,
    "Type": "int",
    "Notes": "Smart plug in living room"
}
```

---

## Changes to home_assistant.py

### New code added (above `Interface` class)

1. `WriteHandler` — abstract base class using Python's `abc.ABC`
2. `SwitchHandler` — full implementation for `switch.` domain
3. `HandlerRegistry` — registry with `register()` and `get_handler()` methods
4. `create_default_registry()` — factory function

### Modified: `Interface.__init__()`

Added initialization of `self.handler_registry`:

```python
def __init__(self, **kwargs):
    super(Interface, self).__init__(**kwargs)
    ...
    self.handler_registry = create_default_registry()
```

### Modified: `Interface._set_point()`

Added a new dispatch path at the **top** of `_set_point()`. Before reaching the existing `if/elif` chain, the method now checks if the domain has a registered handler:

```python
domain = entity_id.split(".")[0]
try:
    handler = self.handler_registry.get_handler(domain)
    # dispatch via handler — new architecture
    ...
    return register.value
except ValueError:
    pass  # no handler registered, fall through to existing logic
```

This approach introduces zero regression risk: if no handler is found for a domain (e.g., `light`, `climate`), it falls through to the original `if/elif` logic unchanged.

---

## What Is Deferred to Sprint 3

| Item | Reason |
|------|--------|
| `LockHandler` | Sprint 3 — full implementation |
| `CoverHandler` | Sprint 3 — full implementation |
| `FanHandler` | Sprint 3 — full implementation |
| Migrate `LightHandler`, `ClimateHandler`, `InputBooleanHandler` | Sprint 3 — replace remaining if/elif with handlers |
| Unit tests for all handlers | Sprint 3 |
| Update `HomeAssistantDriver.rst` | Sprint 3 — after all handlers are implemented |

---

## Open Questions Carried Forward

1. Should `value_to_command()` be part of the `WriteHandler` interface (abstract) or remain as an optional helper method on each handler?
2. How should handlers access `self.units` (e.g., for thermostat temperature unit conversion) — passed as a parameter, or stored on the handler?
3. Should `HandlerRegistry` be a singleton or re-instantiated per `Interface`?

---

## Related Documents

- [Sprint 1 Design Document](Sprint-1-Design-Document) — Original architecture proposal
- [API Reference](API-Reference) — Complete API endpoints for all domains
- [Code Examples](Code-Examples) — Handler implementation examples