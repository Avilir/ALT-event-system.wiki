# ALT Event System Wiki

Welcome to the ALT Event System documentation! This lightweight, zero-dependency Python library provides a simple yet powerful event-driven architecture for your applications.

## Overview

The ALT Event System implements a publish-subscribe pattern that allows different parts of your application to communicate without tight coupling. It's perfect for:

- 🔔 **Notifications** - Alert multiple components when something happens
- 📊 **Analytics** - Track user actions and system events
- 🔄 **Workflows** - Chain actions together through events
- 📝 **Audit Logging** - Record all activities in your system
- 🎯 **Microservices** - Decouple service communications

## Key Features

- ✨ **Simple API** - Just `subscribe()`, `emit()`, and you're done
- 🌟 **Wildcard Subscriptions** - Subscribe to all events with `*`
- 📜 **Event History** - Built-in event tracking and querying
- 🛡️ **Error Isolation** - Handler failures don't crash your app
- 🔍 **Source Tracking** - Know where events originated
- 🚀 **Zero Dependencies** - No external packages required
- 🐍 **Type Hints** - Full typing support for better IDE experience

## Quick Start

### Installation

```bash
pip install ALT-event-system
```

### Basic Example

```python
from alt_event_system import EventSystem

# Create an event system
events = EventSystem()

# Subscribe to events
# Note: The 'event' parameter is automatically created by EventSystem
# You don't need to import or create Event objects yourself
def on_user_login(event):
    user = event.data  # Access the data you passed to emit()
    print(f"Welcome back, {user['name']}!")
    print(f"Last login: {user.get('last_login', 'First time!')}")

events.subscribe("user.login", on_user_login)

# Emit events - this creates an Event object internally
events.emit("user.login", {
    "name": "Alice",
    "user_id": 42,
    "last_login": "2024-01-15"
})
# Output: Welcome back, Alice!
#         Last login: 2024-01-15
```

### Real-World Example

Here's how you might use the event system in a web application:

```python
from alt_event_system import EventSystem
from datetime import datetime
import json

# Initialize the event system
app_events = EventSystem()

# Analytics handler
def track_analytics(event):
    """Send events to analytics service"""
    analytics_data = {
        "event": event.event_type,
        "data": event.data,
        "timestamp": event.timestamp.isoformat(),
        "source": event.source
    }
    # analytics_service.track(analytics_data)
    print(f"Analytics: {json.dumps(analytics_data, indent=2)}")

# Notification handler
def send_notifications(event):
    """Send notifications for important events"""
    if event.event_type == "order.placed":
        order = event.data
        print(f"📧 Sending order confirmation for Order #{order['order_id']}")
    elif event.event_type == "user.registered":
        user = event.data
        print(f"📧 Sending welcome email to {user['email']}")

# Audit logger
def audit_log(event):
    """Log all events for audit trail"""
    log_entry = f"[{event.timestamp}] {event.event_type}: {event.data}"
    # append_to_audit_log(log_entry)
    print(f"Audit: {log_entry}")

# Subscribe handlers
app_events.subscribe("*", track_analytics)  # Track everything
app_events.subscribe("*", audit_log)        # Log everything
app_events.subscribe("order.placed", send_notifications)
app_events.subscribe("user.registered", send_notifications)

# In your application code
def create_order(user_id, items, total):
    # Create order in database
    order_id = "ORD-12345"
    
    # Emit event
    app_events.emit("order.placed", {
        "order_id": order_id,
        "user_id": user_id,
        "items": items,
        "total": total,
        "currency": "USD"
    }, source="checkout_service")
    
    return order_id

def register_user(username, email):
    # Create user in database
    user_id = 999
    
    # Emit event
    app_events.emit("user.registered", {
        "user_id": user_id,
        "username": username,
        "email": email,
        "referral_source": "organic"
    }, source="auth_service")
    
    return user_id

# Use the functions
order_id = create_order(
    user_id=42,
    items=[{"id": "PROD-1", "qty": 2}],
    total=99.99
)

user_id = register_user("johndoe", "john@example.com")
```

## Common Use Cases

### 1. Decoupled Notifications

```python
# Instead of:
def process_payment(order):
    # ... payment logic ...
    send_email(order.customer_email)
    send_sms(order.customer_phone)
    update_inventory(order.items)
    log_transaction(order)
    
# Use events:
def process_payment(order):
    # ... payment logic ...
    events.emit("payment.completed", order)

# Each system subscribes independently
events.subscribe("payment.completed", email_service.send_receipt)
events.subscribe("payment.completed", sms_service.send_confirmation)
events.subscribe("payment.completed", inventory.update_stock)
events.subscribe("payment.completed", transaction_log.record)
```

### 2. Plugin System

```python
class PluginSystem:
    def __init__(self):
        self.events = EventSystem()
        
    def register_plugin(self, plugin):
        """Plugins can subscribe to any events they need"""
        plugin.setup(self.events)
        
    def run_action(self, action, data):
        """Emit events that plugins can hook into"""
        self.events.emit(f"before.{action}", data)
        # ... perform action ...
        self.events.emit(f"after.{action}", data)

# Plugin example
class LoggingPlugin:
    def setup(self, events):
        events.subscribe("*", self.log_event)
        
    def log_event(self, event):
        print(f"[Plugin] {event.event_type}: {event.data}")
```

### 3. State Management

```python
class GameState:
    def __init__(self):
        self.events = EventSystem()
        self.score = 0
        self.level = 1
        
        # Subscribe to game events
        self.events.subscribe("enemy.defeated", self.on_enemy_defeated)
        self.events.subscribe("item.collected", self.on_item_collected)
        self.events.subscribe("level.completed", self.on_level_completed)
    
    def on_enemy_defeated(self, event):
        self.score += event.data["points"]
        print(f"Score: {self.score}")
    
    def on_item_collected(self, event):
        item_type = event.data["type"]
        if item_type == "bonus":
            self.score += 100
    
    def on_level_completed(self, event):
        self.level += 1
        print(f"Level {self.level}!")
```

## Documentation

- 📖 [Usage Guide](Usage-Guide.md) - Detailed examples and patterns
- 📚 [API Reference](API-Reference.md) - Complete API documentation
- 🐛 [GitHub Issues](https://github.com/Avilir/ALT-event-system/issues) - Report bugs or request features
- 💬 [Discussions](https://github.com/Avilir/ALT-event-system/discussions) - Ask questions and share ideas

## Why ALT Event System?

1. **Simple** - Minimal API, maximum productivity
2. **Lightweight** - No dependencies, small footprint
3. **Flexible** - Use it for simple callbacks or complex event-driven architectures
4. **Reliable** - Error isolation ensures one bad handler doesn't break everything
5. **Debuggable** - Event history and source tracking make debugging easier

## Getting Help

- Check the [Usage Guide](Usage-Guide.md) for examples
- Read the [API Reference](API-Reference.md) for detailed documentation
- Search existing [GitHub Issues](https://github.com/Avilir/ALT-event-system/issues)
- Ask questions in [Discussions](https://github.com/Avilir/ALT-event-system/discussions)
- Review the test files for more examples

## Contributing

We welcome contributions! See our [Contributing Guide](https://github.com/Avilir/ALT-event-system/blob/main/CONTRIBUTING.md) for details on:

- Setting up development environment
- Running tests
- Submitting pull requests
- Code style guidelines

## License

ALT Event System is released under the [MIT License](https://github.com/Avilir/ALT-event-system/blob/main/LICENSE).

---

**Happy eventing! 🎉**