# Features

Features are **organizational units** in the ECS architecture.  
They group entities and systems together, providing a modular structure for managing application logic.

## ECSFeature

The **base class for features**.

### Methods

- `addEntity(ECSEntity entity)` (protected) – Add an entity to this feature.  
- `addSystem(ECSSystem system)` (protected) – Add a system to this feature.
- `getEntity<TEntity extends ECSEntity>()` – Retrieve an entity of a specific type.  
- `getEntityOfType(Type type)` – Retrieve an entity by runtime type.

### Notes

- Features **encapsulate both entities and systems**.  
- They act as a **bridge between the managerand individual systems and entities**.  
- Activation ensures reactive systems start listening for entity changes.  

## Feature Lifecycle

