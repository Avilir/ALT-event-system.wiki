# Usage Guide

This guide provides detailed examples and best practices for using the ALT Event System.

## Table of Contents

1. [Getting Started](#getting-started)
2. [Basic Usage](#basic-usage)
3. [Event Subscriptions](#event-subscriptions)
4. [Wildcard Subscriptions](#wildcard-subscriptions)
5. [Event History](#event-history)
6. [Error Handling](#error-handling)
7. [Advanced Patterns](#advanced-patterns)
8. [Best Practices](#best-practices)

## Getting Started

> **💡 Key Concept:** When using the ALT Event System, you only need to import `EventSystem`. The `Event` objects are created automatically when you emit events and are passed to your handlers. You don't need to import or create Event objects yourself!

### Installation

```bash
# From PyPI
pip install ALT-event-system

# Development installation
git clone https://github.com/Avilir/ALT-event-system.git
cd ALT-event-system
pip install -e ".[dev]"
```

### Quick Start

```python
from alt_event_system import EventSystem

# Create an event system
events = EventSystem()

# Subscribe to an event
# The 'event' parameter is an Event object created automatically by EventSystem
def handle_user_login(event):
    print(f"User {event.data['user_id']} logged in at {event.timestamp}")

events.subscribe("user.login", handle_user_login)

# Emit an event - this creates an Event object internally and passes it to handlers
events.emit("user.login", {"user_id": 123, "ip": "192.168.1.1"})
```

## Basic Usage

### Creating an Event System

```python
from alt_event_system import EventSystem

# Default configuration
events = EventSystem()

# With history disabled
events = EventSystem(history_enabled=False)

# With custom history limit
events = EventSystem(max_history_size=1000)
```

### Subscribing to Events

```python
# Define event handlers
def on_user_created(event):
    user_data = event.data
    print(f"New user created: {user_data['username']}")
    # Send welcome email, etc.

def on_user_deleted(event):
    user_id = event.data['user_id']
    print(f"User {user_id} deleted")
    # Clean up user data, etc.

# Subscribe handlers to events
events.subscribe("user.created", on_user_created)
events.subscribe("user.deleted", on_user_deleted)
```

### Emitting Events

```python
# Emit simple events
events.emit("user.created", {
    "user_id": 456,
    "username": "john_doe",
    "email": "john@example.com"
})

# Emit with source information
events.emit("order.placed", {
    "order_id": "ORD-789",
    "total": 99.99,
    "items": ["item1", "item2"]
}, source="checkout_service")
```

### Event Object Structure

When you call `emit()`, the EventSystem automatically creates an `Event` object and passes it to all subscribed handlers. You don't need to import or create Event objects yourself.

```python
# When you emit an event:
events.emit("user.login", {"user_id": 123}, source="auth_service")

# The EventSystem internally creates an Event object like this:
# event = Event(
#     event_type="user.login",
#     data={"user_id": 123},
#     timestamp=datetime.now(timezone.utc),
#     source="auth_service"
# )

# Your handler receives this Event object automatically:
def handler(event):
    print(f"Event type: {event.event_type}")  # "user.login"
    print(f"Event data: {event.data}")        # {"user_id": 123}
    print(f"Timestamp: {event.timestamp}")    # 2024-10-09 12:34:56+00:00
    print(f"Source: {event.source}")          # "auth_service"
```

**Important:** You only need to import `EventSystem` for normal usage. The `Event` object is created and managed internally.

## Event Subscriptions

### Multiple Handlers

You can subscribe multiple handlers to the same event:

```python
def log_login(event):
    logger.info(f"Login: {event.data}")

def track_login(event):
    analytics.track("user_login", event.data)

def notify_admin(event):
    if event.data.get("is_admin"):
        send_admin_notification(event.data)

# All handlers will be called when event is emitted
events.subscribe("user.login", log_login)
events.subscribe("user.login", track_login)
events.subscribe("user.login", notify_admin)
```

### Unsubscribing

```python
# Unsubscribe a specific handler
events.unsubscribe("user.login", log_login)

# Clear all subscriptions for an event type
for handler in list(events._subscribers.get("user.login", [])):
    events.unsubscribe("user.login", handler)

# Clear all subscriptions
events.clear_all_subscriptions()
```

## Wildcard Subscriptions

The wildcard `*` allows you to subscribe to all events:

```python
def universal_logger(event):
    print(f"[{event.timestamp}] {event.event_type}: {event.data}")

# Subscribe to ALL events
events.subscribe("*", universal_logger)

# Now this handler will receive every event
events.emit("user.login", {"user_id": 1})      # Logged
events.emit("order.placed", {"order_id": 2})   # Logged
events.emit("system.shutdown", {})              # Logged
```

### Use Cases for Wildcards

```python
# Audit logging
def audit_logger(event):
    audit_db.insert({
        "timestamp": event.timestamp,
        "event_type": event.event_type,
        "data": event.data,
        "source": event.source
    })

events.subscribe("*", audit_logger)

# Debugging
def debug_handler(event):
    if DEBUG_MODE:
        print(f"DEBUG: {event}")

events.subscribe("*", debug_handler)

# Event metrics
def metrics_collector(event):
    metrics.increment(f"events.{event.event_type}")

events.subscribe("*", metrics_collector)
```

## Event History

### Accessing Event History

```python
# Get all history
history = events.get_history()
for event in history:
    print(f"{event.timestamp}: {event.event_type}")

# Get history for specific event type
login_events = events.get_history(event_type="user.login")
print(f"Total logins: {len(login_events)}")

# Get recent events
recent = events.get_history(limit=10)
```

### Analyzing Event History

```python
# Count events by type
from collections import Counter

event_counts = Counter(event.event_type for event in events.get_history())
print("Event statistics:")
for event_type, count in event_counts.most_common():
    print(f"  {event_type}: {count}")

# Find events within time range
from datetime import datetime, timedelta, timezone

one_hour_ago = datetime.now(timezone.utc) - timedelta(hours=1)
recent_errors = [
    event for event in events.get_history(event_type="error")
    if event.timestamp > one_hour_ago
]
```

### Managing History

```python
# Clear all history
events.clear_history()

# Clear specific event type
user_events = events.get_history(event_type="user.login")
# Note: You'd need to implement selective clearing if needed

# Monitor history size
print(f"History size: {len(events._history)}")
print(f"Max size: {events._max_history_size}")
```

## Error Handling

### Handler Error Isolation

Handler errors don't affect other handlers or the event system:

```python
def good_handler(event):
    print("Good handler executed")

def bad_handler(event):
    raise ValueError("Something went wrong!")

def another_good_handler(event):
    print("Another good handler executed")

# Subscribe all handlers
events.subscribe("test.event", good_handler)
events.subscribe("test.event", bad_handler)
events.subscribe("test.event", another_good_handler)

# Emit event - good handlers still run despite bad_handler error
events.emit("test.event", {})
# Output:
# Good handler executed
# Error in handler <function bad_handler at ...>: Something went wrong!
# Another good handler executed
```

### Exception Types

```python
from alt_event_system import (
    EventSystemError,
    HandlerError,
    EventTypeError,
    HistoryError
)

# EventTypeError - invalid event type
try:
    events.subscribe(123, handler)  # Event type must be string
except EventTypeError as e:
    print(f"Invalid event type: {e}")

# HandlerError - invalid handler
try:
    events.subscribe("test", "not_a_function")  # Handler must be callable
except HandlerError as e:
    print(f"Invalid handler: {e}")

# HistoryError - history operations
try:
    events.get_history(limit=-1)  # Limit must be positive
except HistoryError as e:
    print(f"History error: {e}")
```

## Advanced Patterns

### Event Namespacing

Use dot notation for organizing events:

```python
# User events
events.emit("user.created", {...})
events.emit("user.updated", {...})
events.emit("user.deleted", {...})
events.emit("user.login", {...})
events.emit("user.logout", {...})

# Order events
events.emit("order.placed", {...})
events.emit("order.shipped", {...})
events.emit("order.delivered", {...})
events.emit("order.cancelled", {...})

# System events
events.emit("system.startup", {...})
events.emit("system.shutdown", {...})
events.emit("system.error", {...})
```

### Event Chaining

Handlers can emit new events:

```python
def on_order_placed(event):
    order_data = event.data
    
    # Process payment
    if process_payment(order_data):
        events.emit("payment.completed", {
            "order_id": order_data["order_id"],
            "amount": order_data["total"]
        })
    else:
        events.emit("payment.failed", {
            "order_id": order_data["order_id"],
            "reason": "Insufficient funds"
        })

def on_payment_completed(event):
    # Send confirmation email
    events.emit("email.send", {
        "template": "order_confirmation",
        "order_id": event.data["order_id"]
    })
    
    # Update inventory
    events.emit("inventory.update", {
        "order_id": event.data["order_id"]
    })

events.subscribe("order.placed", on_order_placed)
events.subscribe("payment.completed", on_payment_completed)
```

### Async Pattern with ThreadPoolExecutor

```python
from concurrent.futures import ThreadPoolExecutor
import time

executor = ThreadPoolExecutor(max_workers=5)

def slow_handler(event):
    time.sleep(2)  # Simulate slow operation
    print(f"Processed {event.event_type}")

def async_wrapper(handler):
    def wrapper(event):
        executor.submit(handler, event)
    return wrapper

# Make handler async
events.subscribe("slow.task", async_wrapper(slow_handler))

# This returns immediately
events.emit("slow.task", {"data": "test"})
```

### Event Filtering

Create filtered subscriptions:

```python
def create_filtered_handler(condition, handler):
    def wrapper(event):
        if condition(event):
            handler(event)
    return wrapper

# Only handle high-priority events
def high_priority_handler(event):
    print(f"URGENT: {event.data}")

is_high_priority = lambda e: e.data.get("priority") == "high"
events.subscribe("task.created", 
    create_filtered_handler(is_high_priority, high_priority_handler))

# Only high priority tasks trigger the handler
events.emit("task.created", {"title": "Normal task", "priority": "normal"})  # Ignored
events.emit("task.created", {"title": "Urgent task", "priority": "high"})    # Handled
```

## Best Practices

### 1. Use Clear Event Names

```python
# Good - descriptive and namespaced
events.emit("user.profile.updated", {...})
events.emit("payment.subscription.renewed", {...})
events.emit("api.request.completed", {...})

# Bad - too generic or unclear
events.emit("update", {...})
events.emit("done", {...})
events.emit("event1", {...})
```

### 2. Include Relevant Data

```python
# Good - includes all relevant information
events.emit("user.login", {
    "user_id": 123,
    "username": "john_doe",
    "ip_address": "192.168.1.1",
    "user_agent": "Mozilla/5.0...",
    "login_method": "password",
    "session_id": "sess_abc123"
})

# Bad - missing context
events.emit("user.login", {"id": 123})
```

### 3. Handle Errors Gracefully

```python
def safe_handler(event):
    try:
        # Your logic here
        process_event(event)
    except SpecificException as e:
        # Log error but don't crash
        logger.error(f"Failed to process {event.event_type}: {e}")
        # Optionally emit error event
        events.emit("handler.error", {
            "original_event": event.event_type,
            "error": str(e)
        })
```

### 4. Document Event Schemas

```python
"""
Event Schemas:

user.created:
  - user_id: int
  - username: str
  - email: str
  - created_at: datetime

order.placed:
  - order_id: str
  - customer_id: int
  - items: list[dict]
  - total: float
  - currency: str
"""
```

### 5. Use Source Information

```python
# Identify event sources for debugging
events.emit("database.query", {
    "query": "SELECT * FROM users",
    "duration_ms": 45
}, source="user_service")

events.emit("cache.miss", {
    "key": "user:123",
    "cache_type": "redis"
}, source="auth_middleware")
```

### 6. Clean Up Subscriptions

```python
class Service:
    def __init__(self, events):
        self.events = events
        self.handlers = []
        
    def start(self):
        # Subscribe and keep references
        handler = self.on_user_login
        self.events.subscribe("user.login", handler)
        self.handlers.append(("user.login", handler))
        
    def stop(self):
        # Unsubscribe all handlers
        for event_type, handler in self.handlers:
            self.events.unsubscribe(event_type, handler)
        self.handlers.clear()
    
    def on_user_login(self, event):
        # Handle login
        pass
```

## Performance Considerations

### Event System Overhead

The event system has minimal overhead:
- O(1) event emission (plus O(n) for n handlers)
- O(1) subscription/unsubscription
- O(n) history storage (limited by max_history_size)

### Optimization Tips

```python
# 1. Disable history if not needed
events = EventSystem(history_enabled=False)

# 2. Set reasonable history limits
events = EventSystem(max_history_size=100)  # Only keep last 100 events

# 3. Use specific event types instead of wildcards when possible
# Less efficient - all events go through handler
events.subscribe("*", expensive_handler)

# More efficient - only specific events
events.subscribe("important.event", expensive_handler)

# 4. Keep handlers lightweight
def lightweight_handler(event):
    # Quick operations only
    if should_process(event):
        # Delegate heavy work
        task_queue.put(event)
```

## Testing with Event System

```python
import unittest
from unittest.mock import Mock
from alt_event_system import EventSystem

class TestUserService(unittest.TestCase):
    def setUp(self):
        self.events = EventSystem()
        self.handler_mock = Mock()
        
    def test_user_creation_emits_event(self):
        # Subscribe mock handler
        self.events.subscribe("user.created", self.handler_mock)
        
        # Simulate user creation
        create_user(self.events, "john_doe")
        
        # Verify event was emitted
        self.handler_mock.assert_called_once()
        event = self.handler_mock.call_args[0][0]
        self.assertEqual(event.event_type, "user.created")
        self.assertEqual(event.data["username"], "john_doe")
        
    def test_event_history(self):
        # Emit some events
        self.events.emit("test.event", {"value": 1})
        self.events.emit("test.event", {"value": 2})
        
        # Check history
        history = self.events.get_history(event_type="test.event")
        self.assertEqual(len(history), 2)
        self.assertEqual(history[0].data["value"], 1)
        self.assertEqual(history[1].data["value"], 2)
```

## Summary

The ALT Event System provides a simple yet powerful way to implement event-driven architectures in Python applications. Key features include:

- Simple publish-subscribe pattern
- Wildcard subscriptions for global handlers
- Event history with configurable limits
- Error isolation between handlers
- Source tracking for debugging
- Zero external dependencies

For API details, see the [API Reference](API-Reference.md).