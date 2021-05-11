[`package NuSwing`](https://github.com/odinbi/Nu-Swing/wiki/NuSwing-(package))

# Class NuPoint

[`NuSwing.NuComponent`](https://github.com/odinbi/Nu-Swing/wiki/NuComponent)<br/>
&nbsp;&nbsp;&nbsp;[`NuSwing.NuShape`](https://github.com/odinbi/Nu-Swing/wiki/NuShape)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`NuSwing.NuPoint`

***

`public class NuPoint`<br/>`extends NuShape`

The `NuPoint` class represents a geometric point located in the carthesian coordinate system. It is the default positional reference to all `NuComponent` classes.

***

## Field Summary
Modifier and Type | Field and Description
------------------|----------------------
float | `x`<br/>The X-axis coordinate.
float | `y`<br/>The Y-axis coordinate.

## Constructor Summary
| Constructor and Description |
|-----------------------------|
| `NuPoint(float x, float y)`<br/>Creates a new point at location `(x,y)`. |

## Method Summary
Modifier and Type | Method and Description
------------------|-----------------------
float | [`x()`](#x)<br/>Returns the X-axis position.
float | [`y()`](#y)<br/>Returns the Y-axis position.
void | [`moveTo(float x, float y)`](#moveto)<br/>Moves point to location `(x,y)`.

## Method Detail
### x
`public float x()`

Returns the X-axis position of this `NuPoint`.

### y
`public float y()`

Returns the Y-axis position of this `NuPoint`.

### moveTo
`public void moveTo(float x, float y)`

Sets the location of this `NuPoint` to `(x,y)`.

**Parameters:**

&nbsp;&nbsp;&nbsp;`x` - the specified X-axis position<br/>
&nbsp;&nbsp;&nbsp;`y` - the specified Y-axis position