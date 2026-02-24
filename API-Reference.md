# API Reference
## Home Assistant Write Access API Documentation

This document provides a complete reference for Home Assistant REST API endpoints used for write operations in the extended driver.

---

## API Overview

All write operations use HTTP POST requests to Home Assistant's service API:

```
POST http://{ip_address}:{port}/api/services/{domain}/{service}
```

**Headers:**
```
Authorization: Bearer {access_token}
Content-Type: application/json
```

---

## Switch Domain

Entity prefix: `switch.`

| Command | API Endpoint | Payload |
|---------|--------------|---------|
| turn_on | `/api/services/switch/turn_on` | `{"entity_id": "switch.xxx"}` |
| turn_off | `/api/services/switch/turn_off` | `{"entity_id": "switch.xxx"}` |

**Example:**
```bash
curl -X POST \
  -H "Authorization: Bearer TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"entity_id": "switch.living_room_plug"}' \
  http://192.168.1.100:8123/api/services/switch/turn_on
```

---

## Lock Domain

Entity prefix: `lock.`

| Command | API Endpoint | Payload |
|---------|--------------|---------|
| lock | `/api/services/lock/lock` | `{"entity_id": "lock.xxx"}` |
| unlock | `/api/services/lock/unlock` | `{"entity_id": "lock.xxx"}` |

**Example:**
```bash
curl -X POST \
  -H "Authorization: Bearer TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"entity_id": "lock.front_door"}' \
  http://192.168.1.100:8123/api/services/lock/lock
```

---

## Cover Domain

Entity prefix: `cover.`

| Command | API Endpoint | Payload |
|---------|--------------|---------|
| open | `/api/services/cover/open_cover` | `{"entity_id": "cover.xxx"}` |
| close | `/api/services/cover/close_cover` | `{"entity_id": "cover.xxx"}` |
| stop | `/api/services/cover/stop_cover` | `{"entity_id": "cover.xxx"}` |
| set_position | `/api/services/cover/set_cover_position` | `{"entity_id": "cover.xxx", "position": 50}` |

**Position Parameter:**
- Range: 0-100
- 0 = fully closed
- 100 = fully open

**Example:**
```bash
curl -X POST \
  -H "Authorization: Bearer TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"entity_id": "cover.garage_door", "position": 50}' \
  http://192.168.1.100:8123/api/services/cover/set_cover_position
```

---

## Fan Domain

Entity prefix: `fan.`

| Command | API Endpoint | Payload |
|---------|--------------|---------|
| turn_on | `/api/services/fan/turn_on` | `{"entity_id": "fan.xxx"}` |
| turn_off | `/api/services/fan/turn_off` | `{"entity_id": "fan.xxx"}` |
| set_percentage | `/api/services/fan/set_percentage` | `{"entity_id": "fan.xxx", "percentage": 75}` |

**Percentage Parameter:**
- Range: 0-100
- 0 = off
- 100 = maximum speed

**Example:**
```bash
curl -X POST \
  -H "Authorization: Bearer TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"entity_id": "fan.bedroom", "percentage": 75}' \
  http://192.168.1.100:8123/api/services/fan/set_percentage
```

---

## State Value Mapping

### Binary State Mapping

| Domain | Value 0 | Value 1 |
|--------|---------|---------|
| switch | Off | On |
| lock | Unlocked | Locked |
| fan | Off | On |

### Cover State Mapping

| Value | State |
|-------|-------|
| 0 | Closed |
| 1 | Open |
| 2 | Opening |
| 3 | Closing |

---

## Complete API Reference Table

| Domain | Entity Prefix | Command | Value Type | API Endpoint |
|--------|---------------|---------|------------|--------------|
| switch | `switch.` | turn_on | 1 | `/api/services/switch/turn_on` |
| switch | `switch.` | turn_off | 0 | `/api/services/switch/turn_off` |
| lock | `lock.` | lock | 1 | `/api/services/lock/lock` |
| lock | `lock.` | unlock | 0 | `/api/services/lock/unlock` |
| cover | `cover.` | open | 1 | `/api/services/cover/open_cover` |
| cover | `cover.` | close | 0 | `/api/services/cover/close_cover` |
| cover | `cover.` | stop | - | `/api/services/cover/stop_cover` |
| cover | `cover.` | set_position | 0-100 | `/api/services/cover/set_cover_position` |
| fan | `fan.` | turn_on | 1 | `/api/services/fan/turn_on` |
| fan | `fan.` | turn_off | 0 | `/api/services/fan/turn_off` |
| fan | `fan.` | set_percentage | 0-100 | `/api/services/fan/set_percentage` |

---

## Response Codes

| Code | Meaning |
|------|---------|
| 200 | Success |
| 400 | Bad Request |
| 401 | Unauthorized (invalid token) |
| 404 | Entity not found |
| 405 | Method not allowed |

---

## Registry Configuration Examples

### Switch Registry (`switch.example.json`)

```json
[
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
]
```

### Lock Registry (`lock.example.json`)

```json
[
    {
        "Entity ID": "lock.front_door",
        "Entity Point": "state",
        "Volttron Point Name": "lock_state",
        "Units": "Enumeration",
        "Units Details": "1: locked, 0: unlocked",
        "Writable": true,
        "Starting Value": 1,
        "Type": "int",
        "Notes": "Front door smart lock"
    }
]
```

### Cover Registry (`cover.example.json`)

```json
[
    {
        "Entity ID": "cover.garage_door",
        "Entity Point": "state",
        "Volttron Point Name": "garage_state",
        "Units": "Enumeration",
        "Units Details": "0: closed, 1: open",
        "Writable": true,
        "Starting Value": 0,
        "Type": "int",
        "Notes": "Garage door"
    },
    {
        "Entity ID": "cover.garage_door",
        "Entity Point": "position",
        "Volttron Point Name": "garage_position",
        "Units": "%",
        "Units Details": "0-100 percent open",
        "Writable": true,
        "Starting Value": 0,
        "Type": "int",
        "Notes": "Garage door position"
    }
]
```

### Fan Registry (`fan.example.json`)

```json
[
    {
        "Entity ID": "fan.bedroom_fan",
        "Entity Point": "state",
        "Volttron Point Name": "fan_state",
        "Units": "On / Off",
        "Units Details": "1: on, 0: off",
        "Writable": true,
        "Starting Value": 0,
        "Type": "int",
        "Notes": "Bedroom ceiling fan"
    },
    {
        "Entity ID": "fan.bedroom_fan",
        "Entity Point": "percentage",
        "Volttron Point Name": "fan_speed",
        "Units": "%",
        "Units Details": "0-100 speed percentage",
        "Writable": true,
        "Starting Value": 50,
        "Type": "int",
        "Notes": "Fan speed control"
    }
]
```

---

## Related Documents

- [Sprint 1 Design Document](Sprint-1-Design-Document) — Architecture overview and design decisions
- [Code Examples](Code-Examples) — Handler implementation examples