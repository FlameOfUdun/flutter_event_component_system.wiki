# Context and Widgets

## ECSContext

`ECSContext` is a class designed to provide Flutter widgets with access to the ECS architecture. It serves as a bridge between the ECS manager and the widget tree, enabling reactive UI updates in response to entity changes.

### Key Responsibilities

* **Entity Access:** Provides functions to retrieve and cache entities from the ECS manager, ensuring efficient repeated access.
* **Reactive Updates:** Allows widgets to watch entities and rebuild only when certain conditions are met, improving performance and responsiveness.
* **Event Listeners:** Supports registering callbacks for when entities change, enabling custom reactions in the UI.
* **Lifecycle Management:** Handles initialization and disposal of entity listeners, ensuring that resources are cleaned up properly.
* **Queue Handling:** Manages asynchronous execution of entity change callbacks to prevent overlapping updates and maintain UI consistency.

### Features

* **Watching Entities:** Widgets can subscribe to changes in specific entities with optional condition checks.
* **Listening to Entities:** Widgets can register custom callbacks that execute when entities change.
* **On Enter/Exit Callbacks:** Provides hooks to trigger actions when entering or exiting the ECS context, useful for setup and cleanup.

## ECS Widgets

The ECS package provides a set of base widgets to integrate ECS with Flutter UI.

### ECSWidget

`ECSWidget` is a base class for widgets that need access to the ECS context. It provides a simplified interface to access entities and rebuild when relevant data changes.

### ECSStatefulWidget

`ECSStatefulWidget` is a base class for stateful widgets with ECS support. It encapsulates `ECSContext` within the widget's state, allowing reactive updates and automatic resource management.

### ECSBuilder

`ECSBuilder` is a specialized widget that rebuilds itself based on changes in the ECS context. It allows developers to provide a builder function that receives the current `ECSContext` and constructs the widget tree accordingly.

### Key Responsibilities of ECS Widgets

* **Context Access:** All ECS widgets provide access to an `ECSContext`, enabling interaction with entities and reactive updates.
* **Lifecycle Integration:** Automatically initializes and disposes of the ECS context, ensuring proper listener management.
* **UI Reactivity:** Triggers widget rebuilds only when relevant entity changes occur, optimizing performance.

By using `ECSContext` and ECS widgets, developers can seamlessly integrate ECS-based state management into Flutter applications, allowing for reactive, modular, and maintainable UI components.
