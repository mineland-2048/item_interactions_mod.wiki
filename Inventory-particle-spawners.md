
# Spawners

Creating a Gui particle spawner is simple

![Screencast_20250505_204645](https://github.com/user-attachments/assets/1132cdda-6391-4c78-bf59-91a1468fe9f3)

The gist of it is defining the attributes and the events where they fire.

To create a particle spawner for your resource pack, create a folder in the root of the `assets/[namespace]` called `gui_particle_spawners`. This is where every spawner is read from.



## Attributes

- `attributes` 
- `attributes_variance` 

These objects can be set for particles to inherit. See [the attributes page](https://github.com/mineland-2048/item_interactions_mod/wiki/Attributes) for more information.

## Events

- `events`

An object that holds a definition of the events for the spawner.


## Aplied items

- `applied`

A list of all the items to which the spawner will apply. The item itself is composed like a vanilla item. 

### Item components

Item components can be described to limit the selection to only the items that fit the components.

for example
```json
{
 "applies": [
  { "id": "minecraft:oak_leaves" },
  { 
   "id": "minecraft:spruce_leaves", 
   "components": {
    "block_state": {
     "waterlogged": "true"
    }
   }
  }
 ]
}
```
This will apply only to `oak_leaves` and `spruce_leaves` that are waterlogged.


## Parent and children

- `parent`
- `children`

Additionally, spawners can be set to use a parent to inherit its properties and events, as well as define a list of children spawners that will just be appended to the applied items.

Example:
```json
{
  "parent": "item_interactions_mod:leaves/base_falling_leaves",
  "children": [
    "minecraft:snowflake",
    "item_interactions_mod:leaves/flowers"
  ]
}
```



***

# Quick debugging notes:

## logs
If your pack has any errors, you'll be notified about them via a pop up. These can be found in the logs and will most of the time contain the issue. 

![Json and particle error](https://github.com/user-attachments/assets/4e59b699-dfbf-489c-acd9-7d2026b1e21a)


## Don't use `particles/` or `.json` in the paths

Do *NOT* start the paths to particles with "particles/" nor end with the ".json" extension for it. These are not required. Trust me I've done it a lot while developing, and it can be a bit of a pain if you don't get used to it. 

If you do that, the logs will say so and tell you to correct it




# Examples

Here are some examples for how to create spawners. These are included in the built in optional resource pack included with the mod

## Bucket template for liquids
> assets/item_interactions/gui_particle_spawners/bucket_template.json
```json
{
  "attributes": {
    "y": 4,
    "duration": 20,
    "speedY": 32,
    "accelerationY": -4
  },

  "attributes_variance": {
    "x": 2,
    "speedX": 4,
    "speedY":  10,
    "y": 4
  },

  "events": {
    "onShake": {
      "interval": 2,
      "particles": [
        {
          "id": "falling_water",
          "count": 3
        }
      ]
    }
  }
}
```

### A bucket using said template
> assets/item_interactions/gui_particle_spawners/water_bucket.json
```json
{
  "parent": "item_interactions:bucket_template",
  "attributes": {
    "color_start": "#ff446EE9",
    "color_end": "#00446EE9"
  },

  "attributes_variance": {
    "color_start": "#00101010"
  },

  "applies": [
    {"id":  "water_bucket"},
    {"id":  "wet_sponge"}
  ]
}
```

### a lava bucket, with an additional smoke child
> item_interactions/gui_particle_spawners/lava_bucket.json
```json
{
  "parent": "item_interactions:living_water_buckets",
  "children": [ "item_interactions:smoke"],
  "attributes": {
    "color_start": "#FFFFFF00",
    "color_end": "#00FF2000"
  },
  "attributes_variance": {
    "color_start": "#00008000",
    "speedY": 20
  },

  "applies": [
    {"id":  "lava_bucket"}
  ]
}
```


***

## Falling leaves parent
> item_interactions/gui_particle_spawners/leaves/falling_leaves.json
```json
{
  "attributes": {
    "x": 0,
    "y": 0,

    "speedX": 0.0,
    "speedY": -16,

    "accelerationX": 0.0,
    "accelerationY": 0.0,

    "frictionX": 0.99,
    "frictionY": 1,

    "duration": 20
  },

  "attributes_variance": {
    "x": 8,
    "y": 2,

    "speedX": 16,
    "speedY": 2,

    "duration": 4
  },

  "events": {
    "onIdle": {
      "particles": [
        { "id": "item_interactions:gui/falling_leaf" }
      ],

      "interval": 20,
      "interval_variance": 5
    },

    "onPut": {
      "particles": [
        {
          "id": "item_interactions:gui/falling_leaf",
          "x": 2,
          "y": 2,
          "speedX": 5,
          "speedY": 5,
          "duration": 40
        },
        {
          "id": "item_interactions:gui/falling_leaf",
          "x": -2,
          "y": 2,
          "speedX": -5,
          "speedY": 5,
          "duration": 40
        },
        {
          "id": "item_interactions:gui/falling_leaf",
          "x": 2,
          "y": -2,
          "speedX": 5,
          "speedY": -5,
          "duration": 40
        },
        {
          "id": "item_interactions:gui/falling_leaf",
          "x": -2,
          "y": -2,
          "speedX": -5,
          "speedY": -5,
          "duration": 40
        }
      ]
    },

    "onCarried": "onIdle",

    "onPickup": "onPut",
    "onShake": { "use": "onPut", "interval": 2 }
  }
}

```

## A falling leaves spawner using this as a parent
> assets/item_interactions/gui_particle_spawners/tinted_falling_leaves.json

```json
{
  "parent": "item_interactions:leaves/falling_leaves",
  "attributes": {
    "color_start": "#FF48b518"
  },

  "applies": [
    { "id": "oak_leaves" },
    { "id": "jungle_leaves" },
    { "id": "acacia_leaves" },
    { "id": "dark_oak_leaves" }
  ]
}
```


## a campfire smoke
> assets/item_interactions/gui_particle_spawners/campfire_smoke.json
```json
{
  "attributes": {
    "x": 0,
    "y": 0,
    "speedY": 10,
    "duration": 40
  },
  "attributes_variance": {
    "x": 8,
    "speedX": 2,
    "speedY": 2,
    "duration": 5
  },
  "events": {
    "onIdle": {
      "interval": 20,
      "particles": [{ "id": "campfire_signal_smoke" }]
    },

    "onCarried": "onIdle"
  },

  "applies": [{ "id": "campfire" }, { "id": "soul_campfire" }]
}
```


