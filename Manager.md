# Manager

The **ECSManager** is the **central coordinator** of the ECS architecture.  
It manages all **features, entities, and logging**.

## ECSManager

The **core manager** responsible for:

- Adding and removing features
- Accessing entities globally
- Managing lifecycle of features
- Logging system events

### Properties

- `Set<ECSFeature> features` – All features registered with this manager.  
- `Set<ECSEntity> entities` – All entities across all features (read-only).  
- `bool hasExecuteOrCleanup` – Whether any feature has execute or cleanup systems.

### Methods

- `getEntity<TEntity extends ECSEntity>({Set<Type>? excludeFeatures})` – Retrieve an entity of a specific type globally.  
- `getEntityOfType(Type type)` – Retrieve an entity by runtime type globally.

## Logging

The manager provides logging via the **ECSLogger** mixin.

### Properties

- `List<ECSLog> logs` – All log entries (read-only).  
- `int maxEntries` – Maximum number of log entries to keep (default: 100).  

### Methods

- `log(String message, {ECSLogLevel level = ECSLogLevel.info})` – Add a log entry.  
- `clear()` – Clear all log entries.

### ECSLog

Represents a single log entry.

- `DateTime time` – Timestamp of the log entry.  
- `ECSLogLevel level` – Log level (info, warning, error, debug, verbose, fatal).  
- `String message` – Log message.  
- `StackTrace stack` – Stack trace at the time of logging.

## Notes

- **ECSManager** is **one per application**, acting as a central hub.  
- All entity lookups should go through the manager to **ensure a single source of truth**.  
- Logging provides **debugging insight** for entity changes, system execution, and events.  
