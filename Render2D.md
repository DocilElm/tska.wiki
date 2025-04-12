# Rendering in screen with `tska`

# Import the required class
Make sure the path to the folder is correct.
```js
import { Render2D } from "../tska/rendering/Render2D"
```

# Drawing Rects
### Pre (before) Draw
You need to call the pre draw function in order to setup the stack properly
```js
Render2D.preDrawRect()
```
### Draw
Now that the stack is properly set we can start drawing our rectangles, simply call the function
```js
Render2D.drawRect(10, 10, 50, 50)
```
### Post (after) Draw
Once we're done drawing our rectangles we can reset the stack to it's original state in order to not break other mod's (or minecraft itself) GUIs
```js
Render2D.postDrawRect()
```
### Final Product
If done correctly your code should look like this now
```js
Render2D.preDrawRect()
Render2D.drawRect(10, 10, 50, 50)
Render2D.postDrawRect()
```

# Drawing Items
This does not currently have any advantage over ChatTrigger's `.draw()` on items, however it was made because doc is a funny guy
```js
Render2D.drawItem(item, 30, 30)
```

# Drawing ToolTip-like Text
This is how you would draw a tooltip-like text (i.e. the lore of an item)
```js
Render2D.drawHoveringText(["&bMy hovering", "&cText"])
```
The default parameters allow you to simply specify the text, either as an array or as a string itself.<br>
The rest of the parameters are essentially the position of the tooltip by default it'll be the cursor's position since that's how lore works
> [!IMPORTANT]
> If this function call makes your GUI look weird lighting wise (i.e. black edges on GUIs etc) you'd need to call `DGlStateManager.disableLighting()` at the end of the function call.<br>
> Importing DGlStateManager: `import { DGlStateManager } from "../tska/rendering/DGlStateManager"`

# Drawing Title Text
This is how we draw a title text into the player's middle screen
```js
Render2D.showTitle("&aMy &cTest", "[Something]", 5000)
```
The `5000` here is the time in milliseconds.

# Why Does Nothing Work?
You either
1. Set a parameter incorrectly
2. Is not calling the functions in the correct event

All these functions will only work properly whenever they're being called inside of a 2D context

# What's A 2D Context
This is basically a screen event like `registerRenderOverlay` so for instance you can do:
```js
register("renderOverlay", () => {
    Render2D.preDrawRect()
    Render2D.colorize(0, 0, 0, 150)
    Render2D.drawRect(10, 10, 50, 50)
    Render2D.colorize(255, 255, 255, 150)
    Render2D.drawRect(9, 9, 51, 51, false)
    Render2D.postDrawRect()
})
```
And it'll work as intended due to this register/event being a 2D context event