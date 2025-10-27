# Entities

Entities are the **fundamental units of state** in the ECS system.  
They hold data, manage listeners, and can trigger events that systems and UI components react to.

## ECSEntity

The **base class for all entities** in ECS.

### Methods

- `notifyListeners()` (protected) – Notify all listeners of a change.  
- `log(String message, {ECSLogLevel level})` (protected) – Log a message through the feature’s manager.

## ECSComponent<TValue>

A specialized entity that **holds data** and notifies listeners on changes.

### Properties

- `value` – Current value.  
- `previous` – Previous value.  
- `updatedAt` – Last updated timestamp.

### Methods

- `update(TValue value)` – Update the component’s value and notify listeners.  
- `value` (setter) – Shortcut to update the component.  
- `describe(TValue? value)` – Returns a string representation of component's value for logging.

## ECSEvent

A specialized entity used for **events**.

### Properties

- `triggeredAt` – Last triggered timestamp.

### Methods

- `trigger()` – Triggers the event and notifies all listeners. 

## ECSEntityListener

Interface for listening to entity changes.

### Methods

- `onEntityChanged(ECSEntity entity)` – Called whenever the entity changes or an event triggers.

## Best Practices

1. Use **ECSComponent** for stateful data.  
2. Use **ECSEvent** for actions or triggers.
4. Always notify listeners via `update()` or `trigger()` to keep the system reactive.