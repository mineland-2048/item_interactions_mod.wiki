## What is a particle event?

Events dictate when certain particles should appear. They're defined in the `events` object for a spawner.

There are 5 main events that will be looked into

- `onIdle`
- `onPickup`
- `onCarried`
- `onShake`
- `onPut`

Its self explanatory when they're fired.

## Event properties

### Attributes
- `attributes`
- `attributes_variance`
attributes and attributes_variance are Objects as defined in [the attributes section](https://github.com/mineland-2048/item_interactions_mod/
wiki/Attributes).

They inherit the parent's attributes, but can be overridden by setting each one. It's not necessary to define every single attribute again if you just want to modify a few values. 

### Intervals
- `interval`
- `interval_variance`

They define the time between firing. It's measured in ticks.

### Particles

- `particles`

A list of particle objects. Must always be a list, even if it just contains a single element.

If a particle is found with no id, it will throw a warning. More information about particles is further down.

### Using other events as a base

- `use`

An event can be either an `Object` or a string with the name of another event to use. They can also inherit the properties of other events if you set the `use` parameter in them, which include attributes, intervals and particles.

Example:
```json
{
 "events": {

  "onShake": "onPut", 
 
  "onCarried": {
   "use": "onIdle", 
   "interval": 5,
   "attributes": {
    "duration": 20
   }
  }
 },

 "onIdle": {...}
}
```

(note that setting `particles` will override all of the inherited particles)

## Particles

### Particle instance

In the mod, event defined particles are called Particle Instances. They are just a set of `attributes`, but with the addition of an `id` field.

- `id`

This is the location of a particle in the game defined as `namespace:path`. It's required for the particle to work.

The mod will look into `assets/[namespace]/particles` for these, so you can use vanilla particles or define more particles that are able to be used by the gui only. 

Gui particles are not the same as regular game particles, as they will not magically exist in the world if you define a custom one, so it is recommended to make a separate sub folder for these type of particles, most recommended being `gui`, but it can be anything you want.

These particles can also be further separated into multiple sub folders for organization purposes.

An example:
```json
{
 "events": {
  "onIdle": {
   "particles": [
    {
     "id": "minecraft:small_flame"
    },
    {
     "id": "mynamespace:gui/smokes/smoke1",
     "count": 5,
     "speedY": 5,
     "duration": 100
    }
   ]
  }
 }
}
```





