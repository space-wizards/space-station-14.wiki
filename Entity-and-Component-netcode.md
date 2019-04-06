# Entity netcode: what is it

The entity netcode is the system that synchronizes the client and server. If you move around everybody has to obviously see it.
When talking about entity netcode, there are two important parts to the front-facing API: replication, and messaging.
**Replication** is primarily sending variables and the alike on components from the server to clients. This only happens in one direction, it's always server to client, and all clients receive them. This is stuff like icon changes, movement, etc...
**Messaging** is sending *events*. Where replication is for variables, events are effectively for method calls across the network. These can go in both directions, and if going from server to client, it can both be to *all* clients or specific ones.

# An Example Of Replication

I tried to write this out as a sane guide but I couldn't make it not a pain, so I'll just set an example and give the code to make it work.

So suppose we have a component named `DooHickyComponent` on both client and server, and there's a property `Foo` on both.

The definition of these components on client and server could look like this:

```cs
// SERVER SIDE CODE.
namespace Content.Server.GameObjects
{
    public sealed class DooHickyComponent : Component
    {
        // Name, needed by all components.
        public sealed override string Name => "DooHicky";

        // The property that we will be replicating.
        public bool Foo { get; set; }
    }
}

// CLIENT SIDE CODE.
namespace Content.Client.GameObjects
{
    public sealed class DooHickyComponent : Component
    {
        // Name, needed by all components.
        public sealed override string Name => "DooHicky";

        // The property that we will be replicating.
        public bool Foo { get; set; }
    }
}
```

Obviously there's a lot of duplicated code here we'll work on that.

Here is the code for making this all work replicated, annotated with comments:

```cs
// SHARED CODE
// We define a Shared component to reduce code duplication and scope things better.
// For the sake of the example we will NOT be putting Foo in this shared component.
// Keep in mind that a shared component is purely an organizational thing, it's not strictly necessary.
public abstract class SharedDooHickyComponent : Component
{
    // Name, needed by all components.
    public sealed override string Name => "DooHicky";
    // Net ID, required to sync across the network.
    // Net IDs are used by the networking system to know which component is which.
    // We keep them in a single static class as constants for organizational purposes.
    // IMPORTANT: the type is uint?, NOT uint. The question mark means it's nullable.
    public sealed override uint? NetID => ContentNetIDs.DOO_HICKY;
    // Specify the type of the component state used.
    public sealed override Type StateType => typeof(DooHickyComponentState);

    // This is the component state, the class sent over the wire to contain the replicated data.
    // MUST be marked as serializable, else we can't send it over the wire.
    [Serializable, NetSerializable]
    protected sealed class DooHickyComponentState : ComponentState
    {
        // Bog standard readonly data class stuff, move along.
        public DooHickyComponentState(bool foo) : base(ContentNetIDs.DOO_HICKY)
        {
            Foo = foo;
        }

        public bool Foo { get; }
    }
}

// We should ALSO put a new Net ID definition in the ContentNetIDs class in Shared.
// Just give it a new ID that doesn't conflict.

// SERVER CODE
// We use the shared component so we don't have to redefine a lot of things.
public sealed class DooHickyComponent : SharedDooHickyComponent
{
    // The property that we will be replicating.
    private bool _foo;
    // Make it a property so we can call Dirty()
    public bool Foo
    {
        get => _foo;
        set
        {
            _foo = value;
            // Dirty() signals to the networking system that this component's state has changed
            // and needs to be re-sent to clients.
            Dirty();
        }
    }

    // Create the component state for the networking system.
    public override ComponentState GetComponentState()
    {
        return new DooHickyComponentState(_aabb);
    }
}

// CLIENT CODE
// We use the shared component so we don't have to redefine a lot of things.
public sealed class DooHickyComponent : SharedDooHickyComponent
{
    // The property that we will be replicating.
    public bool Foo { get; set; }

    // Called to load new data from a component state sent from the server.
    public override void HandleComponentState(ComponentState state)
    {
        Foo = ((BoundingBoxComponentState)state).Foo;
    }
}
```

A couple notes:

* First of all, for an entity (and its components) to be replicated, it has to be spawned on the server. Entities *can* be spawned independently client side, but these will be local to that client. If an entity is spawned server side it is always automatically replicated.

* You can put all the code in this example anywhere, really. There's no fancy reflection magic. You could make a component that has no client or server specific logic and put it ALL in `Shared`, etc...

* You may wonder what'd happen if you modify `Foo` client side. The answer is "don't do that" because the server can at any time send a component state replacing the value. See next point.

* You can disable replication on a component by putting `netsync: false` on the component definition in the prototype. This means you can safely modify the component client side but you won't be able to modify it from the server directly either.

# Messaging

## Components

Unlike the giant read that was the replication section, this bit is actually quite straightforward!

You want to define a shared message somewhere, this will be the message sent over the wire:

```cs
[Serializable, NetSerializable]
public class FooMessage : ComponentMessage
{
    public FooMessage(int bar)
    {
        // REALLY IMPORTANT: SET DIRECTED = TRUE
        // ELSE IT WON'T WORK.
        Directed = true;
        Bar = bar;
    }

    public int Bar { get; }
}
```

Then you can send the message either way with `Component.SendNetworkMessage(ComponentMessage message, INetChannel channel = null)`. See the documentation on the method for more info on the parameters.

The virtual method `HandleMessage(ComponentMessage message, INetChannel netChannel = null, IComponent component = null)` will then be called on the receiving end, with `message` being the thing you sent. Just do a type check or something.
