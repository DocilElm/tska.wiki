# Rendering in world with `tska`
# Import the required class
Make sure the path to the folder is correct.
```js
import { Render3D } from "../tska/rendering/Render3D"
```

# Rendering Outline Block
For this we'll need a ChatTriggers block, which we can get by doing
```js
World.getBlockAt(-17, 70, -4)
```
And then we can call the function to render an outline at that block
```js
Render3D.outlineBlock(World.getBlockAt(-17, 70, -4), 0, 255, 255, 255, true)
```

# Rendering Filled Block
This is very similar to Drawing Outline Block so we'll skip the first step and this is how you render it
```js
Render3D.filledBlock(World.getBlockAt(-17, 70, -4), 0, 255, 255, 50, true)
```

# Rendering Waypoint
For this we'll simply pass in the arguments required to render the waypoint at in the function
```js
Render3D.renderWaypoint("&aTest", -17, 70, -4, 0, 255, 255, 255)
```

# Rendering String
While you can achieve a similar result using ChatTrigger's Tessellator drawString, this one supports new lines as well as depth check
```js
Render3D.renderString("&bThis\n&cMaybe\n&aWorks", -17, 74, -4, [0, 0, 0, 80])
```

# Rendering Entity Outline
```js
Render3D.renderEntityBox(entity.getX(), entity.getY(), entity.getZ(), 0.6, 2, 0, 255, 255, 255)
```

# Rendering Entity Filled
```js
Render3D.renderEntityBoxFilled(entity.getX(), entity.getY(), entity.getZ(), 0.6, 2, 0, 255, 255, 255)
```

# Rendering Beacon Beam
```js
Render3D.renderBeaconBeam(-17, 74, -4, 0, 255, 255, 255)
```

# Rendering Lines
```js
Render3D.renderLines([[0, 1, 1], [2, 0, 2], [3, 0, 5]], 0, 255, 255, 255)
```

# Why Does Nothing Work?
You either
1. Set a parameter incorrectly
2. Is not calling the functions in the correct event

All these functions will only work properly whenever they're being called inside of a 3D context

# What's A 3D Context
This is basically a screen event like `registerRenderWorld` so for instance you can do:
```js
register("renderWorld", () => {
    Render3D.outlineBlock(
        World.getBlockAt(-17, 70, -4),
        0, 255, 255, 255, true
    )
    Render3D.filledBlock(
        World.getBlockAt(-17, 70, -4),
        0, 255, 255, 50, true
    )
    Render3D.renderWaypoint("&aTest", -17, 70, -4, 0, 255, 255, 255)
    Render3D.renderString("&bThis\n&cMaybe\n&aWorks", -17, 74, -4, [0, 0, 0, 80])
})
```
And it'll work as intended due to this register/event being a 3D context event