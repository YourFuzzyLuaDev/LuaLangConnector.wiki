Let's talk about registry. each table shares the same needs:
- name
- displayname
- textures
- properties

But first, I'll explain what each need means.
- name -→ The internal name of your table.
- displayname -→ The name of your table to be displayed in game.
- textures -→ The textures of your table.
- properties -→ The properties of your table.

The most special tables you'll see are the textures & properties tables. There are four types of tables:
- Block
- Item
- Tool
- Food

Each one has their own API.

The Block API has the following properties:

Hardness
Light Emission
Explosion Resistance
And the most important part: the Block type is the only type that has six unique faces, here's an example of what a block is:
```lua
local block = {
    name = "block",
    displayname = "Block",

    textures = {
        top = "modid:block/block_top",
        down = "modid:block/block_down",
        front = "modid:block/block_front",
        back = "modid:block/block_back",
        left_side = "modid:block/block_left_side",
        right_side = "modid:block/block_right_side"
    },

    properties = {
        hardness = 3.0,
        lightEmission = 12.0,
        explosionResistance = 12.0
    }
}

minecraft.register.block(block)
```
As you can see, the textures table contains all six block faces:

- top → The top face of the block.

- down → The bottom face of the block.

- front → The front face of the block.

- back → The back face of the block.

- left_side → The left face of the block.

- right_side → The right face of the block.

The properties table is used to define the behaviour of the block:

- hardness → How long it takes to break the block, the two following are optional:

- lightEmission → The light level emitted by the block.

- explosionResistance → How resistant the block is against explosions.

Once your table is ready, simply register it using:
```lua
minecraft.register.block(block)
```

The Tool API has the following properties:
- toolType -→ It has four types: "pickaxe", "axe", "sword" and "hoe".
- uses -→ The uses of your tool
- knockback -→ The knockback of your tool
- damage -→ The damage of your tool

Here's how a tool would look like:
```lua
local tool = {
    name = "tool",
    displayname = "Tool",

    textures = {
        top = "modid:item/tool"
    },

    properties = {
        toolType = "pickaxe",
        uses = 1670,
        damage = 3.0,
        knockback = 3.5
    }
}

minecraft.register.tool(tool)
```

The Food API has the following properties:
- nutrition -→ The nutrition of your edible.
- saturation -→ The saturation of your edible, alongside with an special table: builtInEffects.effects
- builtInEffects.effects -→ The effects given by your edible once it's eaten.

Here's what a food would look like:
```lua
local food = {
    name = "food" ,
    displayname = "food",

    textures = {
        top = "modid:item/food"
    },

    properties = {
        nutrition = 6.0,
        saturation = 2.5,

        builtInEffects = {
            effects = {
                "minecraft:regeneration"
            }
        }
    }
}

minecraft.register.food(food)
```

The item API is one of the most special ones, since it only has the most basic needs: name, displayname and textures. but that's what makes it so useful, because, think of it as a canvas: it's the perfect canvas for custom behaviors, for example:
```lua
local item = {
    name = "item",
    displayname = "Item",

    textures = {
        top = "modid:item/item"
    }
}

minecraft.events.on.handheld = function(item)
    if item == "modid:item" then
        player.effect.grant("minecraft:haste")
    end
end

minecraft.register.item(item)
```
This is one of the first things about registry.