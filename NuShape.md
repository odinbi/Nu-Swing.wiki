[`package nuswing`](https://github.com/odinbi/Nu-Swing/wiki/NuSwing-(package))

## Class NuShape

[`nuswing.NuComponent`](https://github.com/odinbi/Nu-Swing/wiki/NuComponent)<br/>
&nbsp;&nbsp;&nbsp;`nuswing.NuShape`

**Direct Known Subclasses:**<br/>
[`NuPoint`](https://github.com/odinbi/Nu-Swing/wiki/NuPoint),[`NuLine`](https://github.com/odinbi/Nu-Swing/wiki/NuLine),[`NuCircle`](https://github.com/odinbi/Nu-Swing/wiki/NuCircle),[`NuRectangle`](https://github.com/odinbi/Nu-Swing/wiki/NuRectangle),[`NuPolygon`](https://github.com/odinbi/Nu-Swing/wiki/NuPolygon),[`NuText`](https://github.com/odinbi/Nu-Swing/wiki/NuText)

***

`public abstract class NuShape`<br/>`extends NuComponent`

The `NuShape` is the abstract superclass of every shape in *Nu-Swing*.

***

## Field Summary
Modifier and Type | Field and Description
------------------|----------------------
`protected`[`NuColor`](https://github.com/odinbi/Nu-Swing/wiki/NuColor) | `color`<br/>The fill color of this `NuShape`.
`protected NuColor` | `outline`<br/>The outline color of this `NuShape`.
`protected int` | `linewidth`<br/>The line width of this `NuShape`.
`protected`[`NuPoint`](https://github.com/odinbi/Nu-Swing/wiki/NuPoint) | `position`<br/>The posistion of this `NuShape`.

## Method Summary
Modifier and Type | Field and Description
------------------|----------------------
void | [`setOutlineColor(NuColor color)`](#setoutlinecolor)<br/>Sets this `outline`.
void | [`setColor(NuColor color)`](#setcolor)<br/>Sets this `color`.
void | [`setLineWidth(int pts)`](#setlinewidth)<br/>Sets `linewidth`.
void | [`move(float x, float y)`](#move)<br/>Moves this `NuShape`.
voir | [`roatate(float degrees, NuPoint point)`](#rotate)<br/>Rotates this `NuShape`.

## Method Detail
### setOutlineColor
`public void setOutlineColor(NuColor color)`

Sets the outline color of this `NuShape` to `color`.

**Parametrs:**

&nbsp;&nbsp;&nbsp;`color` - the specified color.

### setColor
`public void setColor(NuColor color)`

Sets the fill color of this `NuShape` to `color`.

**Parameters:**

&nbsp;&nbsp;&nbsp;`color` - the specified color

### setLineWidth
`public void setLineWidth(int pts)`

Sets the outline width of this `NuShape` to `pts`.

**Parameters:**

&nbsp;&nbsp;&nbsp;`pts` - the specified width

### move
`public void move(float x, float y)`

Moves this shape allong the `(x,y)` vector.

**Parameters:**

&nbsp;&nbsp;&nbsp;`x` - the specified X-axis distance
&nbsp;&nbsp;&nbsp;`y` - the specified Y-axis distance

### rotate
`public void rotate(float degrees, NuPoint point)`

Rotates this `NuShape` counterclockwise by `degrees` degrees, with `point` as the center of rotation.

**Parameters:**

&nbsp;&nbsp;&nbsp;`degrees` - the specified amount of degrees
&nbsp;&nbsp;&nbsp;`point` - the specified center of rotation