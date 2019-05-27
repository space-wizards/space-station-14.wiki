Adding an item is pretty easy.

Each "object type" in SS14 is defined via *prototypes*. Entities are just collections of *components* which contain the actual behavior. You cannot put code on the "entity" directly. There's a prototype for all the items you can see in game.

Prototypes are defined in YAML. If you have no idea how to write YAML, we have a guide [right here](https://github.com/space-wizards/space-station-14/wiki/YAML-Crash-Course). We also have a bit of documentation for the prototype format [here](https://github.com/space-wizards/space-station-14/wiki/YAML-Prototype-Entity-schema) as further reading but you don't need to read it to follow this guide.

## Defining The Basic Prototype

Prototypes are defined in `.yml` files anywhere in the `Resources/Prototypes` directory. The rest is the usual organizational work that I'll leave up to you.

So make a `.yml` file with a good name in there and buckle up. I'm gonna be making a glass shard with you here.

First let's define the basic boilerplate for each entity prototype:

```yml
# The hyphen is because prototype files are actually *lists* of prototypes (multiple per file).
# Each prototype is one entry in said list.
#
# type: entity makes this an ENTITY prototype. There are various other prototype-types, but we're focusing on entities. 
- type: entity
  # The "internal" name of the prototype. Players do not see this, but coders do.
  id: shardGlass
  # This is the name of the item as seen by players.
  name: Glass Shard
  # This is the description shown when examining it.
  description: Use this to shank people, just don't cut yourself.
```

This is enough to define an entity doing... exactly nothing. By default, entities only exist at a point in space. That's it.
To make entities actually *do* something we're gonna want some *components*. To make something function as an item however you need quite a bit of them, so to avoid duplicating a lot of code, you can *inherit* from another prototype. We can inherit from `BaseItem` to cut out tons of boilerplate, like so:

```yml
  # Continuing from above...
  # Copy all the components and behavior necessary to make this act like an "item" (can be picked up, etc...)
  parent: BaseItem
```

So now you can pick this item up, but that's it. It's also invisible. You're definitely gonna need some components now, so add this:

```yml
  # Continuing from above...
  # Contains a list of components to add to this entity.
  components:
```

I'd say it's pretty important to be able to actually *see* our glass shard, so let's do that first. To make it possible to see entities in the world, we need a `SpriteComponent`. This sprite component handles most things from directions to layers to shaders to animations. A glass shard is pretty inert though so we only need a single texture. In this case we can just have it pull directly from a PNG file.

Go and grab some texture file for a glass shard, or draw your own. Then put it somewhere sane like `Resources/Textures/Objects/items/shardGlass.png`.

```yml
    # Continuing from above...
    # We're gonna add our SpriteComponent now.
    # type: Sprite tells the code the component we're adding is a sprite component.
  - type: Sprite
    # Tells the code where to find the PNG to use as layer 0. This is case sensitive!
    texture: Resources/Textures/Objects/items/shardGlass.png
    # A little bit of a detour: We need to add an IconComponent too for the spawn menu.
    # We do want to get rid of this but oh well.
  - type: Icon
    texture: Resources/Textures/Objects/items/shardGlass.png
```

If you go into the game now, you should be able to *see* the glass shard. Granted, invisible glass shards are probably more useful for killing people, but oh well.

Now let's make it possible to shank people!

Quite simple really, just need a `MeleeWeaponComponent`. Add it like this:

```yml
    # Continuing from above...
  - type: MeleeWeapon
    # This melee weapon does 5 points of damage.
    damage: 5
```

Aaand we're done. This should all work. Here's the complete prototype for reference:

```yml
- type: entity
  # The "internal" name of the prototype. Players do not see this, but coders do.
  id: shardGlass
  # This is the name of the item as seen by players.
  name: Glass Shard
  # This is the description shown when examining it.
  description: Use this to shank people, just don't cut yourself.
  # Copy all the components and behavior necessary to make this act like an "item" (can be picked up, etc...)
  parent: BaseItem
  # Contains a list of components to add to this entity.
  components:
    # We're gonna add our SpriteComponent now.
    # type: Sprite tells the code the component we're adding is a sprite component.
  - type: Sprite
    # Tells the code where to find the PNG to use as layer 0. This is case sensitive!
    texture: Resources/Textures/Objects/items/shardGlass.png

    # A little bit of a detour: We need to add an IconComponent too for the spawn menu.
    # We do want to get rid of this nuisance but oh well.
  - type: Icon
    texture: Resources/Textures/Objects/items/shardGlass.png

  - type: MeleeWeapon
    # This melee weapon does 5 points of damage.
    damage: 5
```