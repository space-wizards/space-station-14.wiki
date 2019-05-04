Entities and components are a big building block of the game. They make up that toolbox or that jumpsuit you can see in game.

SS14 has entities and components just like modern engine engines such as Unity. This means that instead of a monolithic inheritance tree like BYOND, an entity is made up out of modular components that define what an entity does. Want an entity to have a sprite? Sprite component. Want an entity to be able to be picked up? Item component! This approach is a lot easier to manage, especially for a project like SS14.

So how does it work?

Entities (`IEntity` being the type you're dealing with) are containers for components. By default, an empty entity always has a transform (a position in layman's terms) and metadata like name.

# Prototypes

Entities are always spawned though **prototypes**. Prototypes are declared using YAML files inside the `Resources/Prototypes` folder, and they're shared across client and server.
Prototypes are a modular system, and are also used for other types of data (such as construction recipes), but we're focusing on entity prototypes here.

This is the prototype used for the toolbox, at the time of writing.

```yaml
- type: entity
  name: "Electrical Toolbox With Handle"
  parent: BaseItem
  id: YellowToolboxItem
  description: A toolbox typically stocked with electrical gear
  components:
  - type: Sprite
    texture: Objects/Toolbox_y.png
  - type: Icon
    texture: Objects/Toolbox_y.png
  - type: Storage
    Capacity: 60
  - type: Item
    Size: 9999
```

You'll probably want to have a basic understanding of what YAML is. [Here's a quick crash course](https://github.com/space-wizards/space-station-14/wiki/YAML-Crash-Course). It's basically as if Python and JSON had a baby.

First, a prototypes file is a list of all prototypes, so each individual prototype is an element of said list. Prototypes are just mappings at their root level.

The prototype mapping contains the following important keys:
* `type`: `entity`. The type declares the type of prototype, and in our case it's an entity prototype.
* `id`: The in-code name of the entity, like the name of a class.
* `name`: The actual IC name of the object.
* `components`: The list of components and their data.
* `placement`: Mapping of placement properties. Not sure if these even work but they're documented anyways.

The components are a list of mappings. Each entry has a `type` key, which is the actual component *type* to spawn. These types can be found by looking at the actual component definitions on the client or server, they're the `Name` property of `IComponent`. Along with the type of the component, you can also add in arbitrary data in the component's mapping, which the component can read with custom logic.

Placement properties are this, no I can't provide better descriptions without digging:
* `mode`: Appears to correspond to the class names under `Robust.Client/Placement/Modes`.
* `range`: Some sort of range? No idea what the unit's supposed to be.
* `offset`: Offset added when placed or something?
* `nodes`: Some sort of mounting point list? No clue sorry.

# Entity Initialization

When an entity is spawned, initialization happens like this:
1. First, the `IEntity` is made and assigned a UID.
1. Every component is added to the entity, calling `IComponent.ExposeData()` then `IComponent.OnAdd()` per component. At this stage, other components are not guaranteed to exist. If this entity is being spawned as part of a loading map, other entities on the map *will* exist (but not their components), so you can do `GetEntity()` for them if you have their UID.
1. `IComponent.Initialize()` is called on every component. At this stage, other components are guaranteed to exist and have data loaded, but they may not have been initialized yet.
1. `IComponent.Startup()` is called on every component. At this stage, other components are guaranteed to have been initialized, but they may not have been started yet.

# Components

Components (`IComponent`) are the bits and bobs that do everything. Basically they're stored in a dictionary of `type -> IComponent`. They're pretty similar to Unity whatever.

One important thing to note though is the way `IEntity.GetComponent<T>()` *works*:

## Component Reference Types (How does `GetComponent<T>()` work?)

*Unlike* Unity, the types you can use to get a component via `GetComponent<T>()` are not automatically figured out. SS14 uses a "component reference types" system.

For a component to be retrievable by `GetComponent<T>()`, it *has* to explicitly register that it can be retrieved by this type. If a component implements `ISomeComponent` for example, it still cannot be retrieved by doing `GetComponent<ISomeComponent>()` unless it's registered as such.

Why is this? Simple. It makes it possible to detect when these types are *overlapping*. Overlap is bad because it just causes bugs and is often a sign of bad design. If two components exist on an entity and both could be resolved by a `GetComponent<T>()` call, who would win? Will one be left in the dark and break as a result? It's too big of a can of worms.

It should be noted however, `GetAllComponents<T>()`, which iterates over every component on the entity, does **not** use these reference types and simply checks if the component implements it at a type level.

How are component reference types made? Simple:

## Component Registration

For a component to be useful, it has to be **registered**. This is done with a bunch of calls into the `IComponentFactory` IoC Dependency from some initialization location. Base-engine component registrations are registered inside the constructor of whatever `IComponentFactory` implementation is active (client vs. server).

The relevant methods are:
* `IComponentFactory.Register<T>()`: Registers the type `T` as a component. This creates a temporary instance of `T` and reads data like `IComponent.Name` from it. `T` is automatically a component reference type for, well, `T`.
* `IComponentFactory.RegisterReference<TTarget, TInterface>()`: Registers `TInterface` to be a component reference type for type `TTarget`
* `IComponentFactory.RegisterIgnore<>(string name)`: Registers a component as being "ignored". This means the component will not be instantiated or throw warnings due to not existing. This is useful to use on the client for example if the server has a component that the client doesn't, to prevent warnings about unknown components in a prototype.