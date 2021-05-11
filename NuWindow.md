[`package NuSwing`](https://github.com/odinbi/Nu-Swing/wiki/NuSwing-(package))

# Class NuWindow

`NuSwing.NuWindow`

***

`public class NuWindow`

A `NuWindow` is a container that can display it's contents in a [`JFrame`](https://docs.oracle.com/javase/7/docs/api/javax/swing/JFrame.html). `NuWidndow` has an [`ArrayList`](https://docs.oracle.com/javase/8/docs/api/java/util/ArrayList.html) [`elements`](#field-summary) of type [`NuComponent`](https://github.com/odinbi/Nu-Swing/wiki/NuComponent).

The `elements` are automatically displayed by [`WindowRunner`](#nested-class-summary) that calls repaint on [`NuPanel`](#nested-class-summary) which draws the `elements`.

***

## Field Summary
Modifier and Type | Field and Description
------------------|----------------------
`private` [`ArrayList`](https://docs.oracle.com/javase/8/docs/api/java/util/ArrayList.html)[`<NuComponent>`](https://github.com/odinbi/Nu-Swing/wiki/NuComponent) | `elements`<br/>The list of all components displayed by `NuWindow`.
`private` [`NuColor`](https://github.com/odinbi/Nu-Swing/wiki/NuColor) | `color`<br/>Background color of `NuWindow`, fills the entire area of the `NuWindow`.

## Constructor Summary
|Constructor and Description |
|----------------------------|
`NuWindow(int x, int y)`<br/>Constructs a new window with the dimensions `x` and `y`.
`NuWindow(String title, int x, int y)`<br/>Constructs a new window with title `title`, and dimensions `x` and `y`.
`NuWindow(int x, int y, NuColor color)`<br/>Constructs a new window with dimensions `x` and `y`, and the background color `color`.
`NuWindow(String title, int x, int y, NuColor color)`<br/>Constructs a new window with title `title`, dimensions `x` and `y`, and background color `color`.

## Method Summary
Modifier and Type | Method and Description
------------------|-----------------------
`public void` | [`setColor(NuColor color)`](#setColor)<br/>sets background color of `NuWindow`.
`public void` | [`addComponent(NuComponent comp)`](#addcomponent)<br/>adds `comp` to the list of elemets.
`public boolean` | [`remove(NuComponent comp)`](#remove)<br/>removes `comp` from the list of elements.
`public ArrayList<NuComponent>` | [`getList()`](#getlist)<br/>retrieves a copy of the list of elements.
`public void` | [`setList(ArrayList<NuComponent> list)`](#setlist)<br/>sets the list of elements to a copy of `list`.

## Method Detail
### setColor
`public void` `setColor(`[`NuColor`](https://github.com/odinbi/Nu-Swing/wiki/NuColor)`color)`

Sets `color` of this `NuWindow` to `color`. Fills the entire area of this `NuWindow`.

**Parameters:**

&nbsp;&nbsp;&nbsp;`color` - the specified `NuColor`

---

### addComponent
`public void` `addComponent(`[`NuComponent`](https://github.com/odinbi/Nu-Swing/wiki/NuComponent)`comp)`

Adds `comp` to the list of elements. The elements of the list are displayed by `NuWindow`.

**Parameters:**

&nbsp;&nbsp;&nbsp;`comp` - the specified `NuComponent`

---

### remove
`public void` `remove(`[`NuComponent`](https://github.com/odinbi/Nu-Swing/wiki/NuComponent)`comp)`

Removes `comp` from the list of elements.

**Parameters:**

&nbsp;&nbsp;&nbsp;`comp` - the specified `NuComponent`

---

### getList
`public`[`ArrayList`](https://docs.oracle.com/javase/8/docs/api/java/util/ArrayList.html)[`<NuComponent>`](https://github.com/odinbi/Nu-Swing/wiki/NuComponent) `getList()`

Makes a shallow copy of the list of elements and returns the copy.

**Returns:**

&nbsp;&nbsp;&nbsp;a copy of the list of elemets

---

### setList
`public void` `setList(`[`ArrayList`](https://docs.oracle.com/javase/8/docs/api/java/util/ArrayList.html)[`<NuComponent>`](https://github.com/odinbi/Nu-Swing/wiki/NuComponent)`list)`

Sets the list of elements to a shallow copy of `list`.

**Parameters:**

&nbsp;&nbsp;&nbsp;`list` - the specified `ArrayList`