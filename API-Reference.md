# API Reference

Complete API documentation for the ALT Event System.

## Table of Contents

- [Core Classes](#core-classes)
  - [EventSystem](#eventsystem)
  - [Event](#event)
- [Exceptions](#exceptions)
  - [EventSystemError](#eventsystemerror)
  - [HandlerError](#handlererror)
  - [EventTypeError](#eventtypeerror)
  - [HistoryError](#historyerror)
- [Constants](#constants)

## Core Classes

### EventSystem

The main class for managing event subscriptions and emissions.

```python
from alt_event_system import EventSystem
```

#### Constructor

```python
EventSystem(history_enabled: bool = True, max_history_size: int = 1000)
```

**Parameters:**
- `history_enabled` (bool, optional): Whether to track event history. Defaults to `True`.
- `max_history_size` (int, optional): Maximum number of events to store in history. Defaults to `1000`.

**Example:**
```python
# Default configuration
events = EventSystem()

# Disable history
events = EventSystem(history_enabled=False)

# Custom history size
events = EventSystem(max_history_size=5000)
```

#### Methods

##### subscribe

```python
subscribe(event_type: str, handler: Callable[[Event], None]) -> None
```

Subscribe a handler to an event type.

**Parameters:**
- `event_type` (str): The event type to subscribe to. Use `"*"` for wildcard subscription.
- `handler` (Callable): Function that accepts an Event object.

**Raises:**
- `EventTypeError`: If event_type is not a string.
- `HandlerError`: If handler is not callable.

**Example:**
```python
def on_user_login(event):
    print(f"User logged in: {event.data}")

events.subscribe("user.login", on_user_login)

# Wildcard subscription
def log_all_events(event):
    print(f"Event: {event.event_type}")

events.subscribe("*", log_all_events)
```

##### unsubscribe

```python
unsubscribe(event_type: str, handler: Callable[[Event], None]) -> None
```

Unsubscribe a handler from an event type.

**Parameters:**
- `event_type` (str): The event type to unsubscribe from.
- `handler` (Callable): The handler function to remove.

**Raises:**
- `EventTypeError`: If event_type is not a string.
- `HandlerError`: If handler is not callable or not found.

**Example:**
```python
events.unsubscribe("user.login", on_user_login)
```

##### emit

```python
emit(event_type: str, data: Any = None, source: Optional[str] = None) -> None
```

Emit an event to all subscribed handlers.

**Parameters:**
- `event_type` (str): The type of event to emit.
- `data` (Any, optional): Data to include with the event. Defaults to `None`.
- `source` (str, optional): Source identifier for the event. Defaults to `None`.

**Raises:**
- `EventTypeError`: If event_type is not a string.

**Example:**
```python
# Simple event
events.emit("app.started")

# Event with data
events.emit("user.created", {
    "user_id": 123,
    "username": "john_doe",
    "email": "john@example.com"
})

# Event with source
events.emit("database.query", {
    "query": "SELECT * FROM users",
    "duration_ms": 42
}, source="user_service")
```

##### get_history

```python
get_history(event_type: Optional[str] = None, limit: Optional[int] = None) -> List[Event]
```

Retrieve event history.

**Parameters:**
- `event_type` (str, optional): Filter by specific event type. If `None`, returns all events.
- `limit` (int, optional): Maximum number of events to return. If `None`, returns all matching events.

**Returns:**
- List[Event]: List of events in chronological order (oldest first).

**Raises:**
- `HistoryError`: If history is disabled or limit is invalid.

**Example:**
```python
# Get all history
all_events = events.get_history()

# Get specific event type
login_events = events.get_history(event_type="user.login")

# Get last 10 events
recent_events = events.get_history(limit=10)

# Get last 5 login events
recent_logins = events.get_history(event_type="user.login", limit=5)
```

##### clear_history

```python
clear_history() -> None
```

Clear all event history.

**Raises:**
- `HistoryError`: If history is disabled.

**Example:**
```python
events.clear_history()
```

##### get_subscriber_count

```python
get_subscriber_count(event_type: str) -> int
```

Get the number of handlers subscribed to an event type.

**Parameters:**
- `event_type` (str): The event type to check.

**Returns:**
- int: Number of subscribed handlers.

**Example:**
```python
count = events.get_subscriber_count("user.login")
print(f"Handlers for user.login: {count}")

# Check wildcard subscribers
wildcard_count = events.get_subscriber_count("*")
```

##### get_all_event_types

```python
get_all_event_types() -> List[str]
```

Get all event types that have subscribers.

**Returns:**
- List[str]: List of event types with at least one subscriber.

**Example:**
```python
event_types = events.get_all_event_types()
for event_type in event_types:
    count = events.get_subscriber_count(event_type)
    print(f"{event_type}: {count} handlers")
```

##### clear_all_subscriptions

```python
clear_all_subscriptions() -> None
```

Remove all event subscriptions.

**Example:**
```python
events.clear_all_subscriptions()
```

### Event

Data class representing an event.

```python
from alt_event_system import Event  # Only needed for type hints or manual creation
```

**Important:** You typically don't need to import or create `Event` objects. The `EventSystem` creates them automatically when you call `emit()`. Your event handlers receive these Event objects as their parameter.

#### Attributes

- `event_type` (str): The type/name of the event.
- `data` (Any): The event payload data.
- `timestamp` (datetime): When the event was created (UTC).
- `source` (Optional[str]): Optional source identifier.

#### Constructor

```python
Event(event_type: str, data: Any = None, timestamp: Optional[datetime] = None, source: Optional[str] = None)
```

**Note:** Events are created internally by the EventSystem. You only need to manually create Event objects for:
- Type hints in your handler functions
- Unit testing
- Advanced use cases where you need to create events outside the normal flow

**Example:**
```python
# Typical usage - no Event import needed:
def simple_handler(event):
    print(f"Got event: {event.event_type}")

# With type hints - Event import is useful:
from alt_event_system import Event, EventSystem

def typed_handler(event: Event) -> None:
    """Handler with type hints for better IDE support"""
    print(f"Got event: {event.event_type}")
    print(f"Data: {event.data}")

# For testing - manual Event creation:
from datetime import datetime, timezone
from alt_event_system import Event

# Create a test event
test_event = Event(
    event_type="user.login",
    data={"user_id": 123},
    timestamp=datetime.now(timezone.utc),
    source="test"
)

# Use in tests
def test_handler():
    my_handler(test_event)
    assert test_event.data["user_id"] == 123

print(test_event)
# Output: Event(type=user.login, timestamp=2024-10-09 12:34:56+00:00, source=test)
```

## Exceptions

All exceptions inherit from `EventSystemError`.

### EventSystemError

Base exception for all event system errors.

```python
from alt_event_system import EventSystemError
```

**Example:**
```python
try:
    # Event system operations
    events.emit("test", {})
except EventSystemError as e:
    # Catches any event system error
    print(f"Event system error: {e}")
```

### HandlerError

Raised when there's an issue with an event handler.

```python
from alt_event_system import HandlerError
```

**Common causes:**
- Handler is not callable
- Handler not found during unsubscribe

**Example:**
```python
try:
    events.subscribe("test", "not_a_function")
except HandlerError as e:
    print(f"Handler error: {e}")
```

### EventTypeError

Raised when there's an issue with an event type.

```python
from alt_event_system import EventTypeError
```

**Common causes:**
- Event type is not a string
- Invalid event type format

**Example:**
```python
try:
    events.subscribe(123, handler)  # Event type must be string
except EventTypeError as e:
    print(f"Event type error: {e}")
```

### HistoryError

Raised when there's an issue with event history operations.

```python
from alt_event_system import HistoryError
```

**Common causes:**
- History is disabled but history methods are called
- Invalid limit value
- History size exceeded

**Example:**
```python
# With history disabled
events = EventSystem(history_enabled=False)

try:
    events.get_history()
except HistoryError as e:
    print(f"History error: {e}")
```

## Constants

### Version Information

```python
from alt_event_system import __version__

print(f"ALT Event System version: {__version__}")
```

### Default Configuration

```python
from alt_event_system import DEFAULT_MAX_HISTORY_SIZE, WILDCARD_EVENT

print(f"Default history size: {DEFAULT_MAX_HISTORY_SIZE}")  # 1000
print(f"Wildcard event type: {WILDCARD_EVENT}")  # "*"
```

### Module Exports

The `alt_event_system` package exports the following:

```python
__all__ = [
    # Core classes
    "Event",
    "EventSystem",
    
    # Exceptions
    "EventSystemError",
    "HandlerError", 
    "EventTypeError",
    "HistoryError",
    
    # Constants
    "DEFAULT_MAX_HISTORY_SIZE",
    "WILDCARD_EVENT",
    
    # Version
    "__version__",
]
```

## Complete Example

Here's a complete example demonstrating the API:

```python
from alt_event_system import EventSystem, EventSystemError
import logging

# Configure logging
logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

# Create event system
events = EventSystem(max_history_size=500)

# Define handlers
def log_handler(event):
    """Universal logging handler"""
    logger.info(f"[{event.event_type}] {event.data}")

def user_created_handler(event):
    """Handle user creation"""
    user_data = event.data
    print(f"Welcome {user_data['username']}!")
    
    # Trigger follow-up event
    events.emit("email.send", {
        "to": user_data["email"],
        "template": "welcome",
        "user_id": user_data["user_id"]
    }, source="user_service")

def email_handler(event):
    """Handle email sending"""
    email_data = event.data
    print(f"Sending {email_data['template']} email to {email_data['to']}")

# Subscribe handlers
events.subscribe("*", log_handler)  # Log all events
events.subscribe("user.created", user_created_handler)
events.subscribe("email.send", email_handler)

# Emit events
try:
    events.emit("user.created", {
        "user_id": 123,
        "username": "john_doe",
        "email": "john@example.com"
    })
    
    # Check history
    history = events.get_history()
    print(f"\nTotal events: {len(history)}")
    
    # Get specific events
    user_events = events.get_history(event_type="user.created")
    print(f"User creation events: {len(user_events)}")
    
except EventSystemError as e:
    logger.error(f"Event system error: {e}")

# Cleanup
events.clear_all_subscriptions()
events.clear_history()
```

## Thread Safety

The EventSystem is not thread-safe by default. If you need to use it across multiple threads, consider:

1. Using a threading lock:
```python
import threading

class ThreadSafeEventSystem(EventSystem):
    def __init__(self, *args, **kwargs):
        super().__init__(*args, **kwargs)
        self._lock = threading.Lock()
    
    def emit(self, event_type, data=None, source=None):
        with self._lock:
            super().emit(event_type, data, source)
    
    def subscribe(self, event_type, handler):
        with self._lock:
            super().subscribe(event_type, handler)
```

2. Using separate EventSystem instances per thread
3. Using a queue-based approach for cross-thread events

## Performance Characteristics

- **subscribe/unsubscribe**: O(1) average case
- **emit**: O(n) where n is the number of handlers for the event type
- **get_history**: O(n) where n is the number of events in history
- **Memory usage**: O(h) where h is the history size limit

For more usage examples, see the [Usage Guide](Usage-Guide.md).