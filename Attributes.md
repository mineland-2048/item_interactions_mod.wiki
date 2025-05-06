Spawners, events and particles are make use of attributes to set their look and behavior. 

# Attributes list


Default values:
```json
{
  "attributes": {
    "x": 0.0,
    "y": 0.0,
    
    "speedX": 0.0,
    "speedY": 0.0,
    
    "accelerationX": 0.0,
    "accelerationY": 0.0,
    
    "frictionX": 1.0,
    "frictionY": 1.0,
    
    "color_start": "#FFFFFFFF",
    "color_end": "#FFFFFFFF",
    
    "duration": 20,
    "count": 1
  },
  "attributes_variance": {
    "x": 0.0,
    "y": 0.0,
    
    "speedX": 0.0,
    "speedY": 0.0,
    
    "accelerationX": 0.0,
    "accelerationY": 0.0,
    
    "frictionX": 0.0,
    "frictionY": 0.0,
    
    "color_start": "#00000000",
    "color_end": "#00000000",
    
    "duration": 0,
    "count": 0
  }
}
```

## Position
`x`: Horizontal position

`y`: Vertical position

Position is measured from the center of the item. The origin of a particle is also is center


## Speed

`speedX`: Horizontal speed

`speedY`: Vertical speed 

Speed is measured in pixels/second. For example: `16` speed is the equivalent of 1 slot/second 


## Acceleration
`accelerationX`: Horizontal acceleration

`accelerationY`: Vertical acceleration

Setting `accelerationY` to a negative value is basically gravity


## Friction
`frictionX`: Horizontal friction factor. 

`frictionY`: Vertical friction factor.

Friction goes from 1.0 to 0.0. **The lower the friction value, the more resistance it will be against movement**. This is done for convinience reasons 

## Color
`color_start`: Initial tint applied. 

`color_end`: Final tint of the particle.

Can be an `int` or an `#AARRGGBB` color, with #AARRGGBB` being Alpha, Red, Green and Blue.

If `color_end` is left out, it will be set to use the value of `color_start`.

## Others

`duration`: Lifetime measured in ticks (20 ticks == 1 second)

`count`: Total number of particles to appear





# `attributes` and `attributes_variance`

Particle spawners and events both can have these fields. These will be inherited by the particles. 

They can be overwritten by parameters set further down the chain.

```
|-> Spawner
  |-> Event
    |-> Particle
```

`attributes_variance` can be set to apply a random variance to the attributes applied.

Example: `"attribute_variance": { "x": 2 }` will apply a +-2 variance to the `x` component of the `attributes`

Another example: `"attribute_variance": {"color_start": "#00203040"}` will apply a random variance to the corresponding color components:

- `00` to the alpha 
- `20` to red
- `30` to green
- `40` to blue
