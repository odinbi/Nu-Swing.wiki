[`package NuSwing`](https://github.com/odinbi/Nu-Swing/wiki/NuSwing-(package))

# Class NuComponent

`NuSwing.NuComponent`

**Direct Known Subclasses:**

[`NuShape`](https://github.com/odinbi/Nu-Swing/wiki/NuShape), [`NuButton`](https://github.com/odinbi/Nu-Swing/wiki/NuButton), [`NuTextfield`](https://github.com/odinbi/Nu-Swing/wiki/NuTextfield)

***

`public abstract class NuComponent`

A `component` is an object having a graphical representation that can be displayed on the screen and that can interact with the user.

The `NuComponent` class is the abstract superclass of all `components` in `NuSwing`. To display a `NuComponent` object, it should be added to a [`NuWindow`](https://github.com/odinbi/Nu-Swing/wiki/NuWindow).

***

## Field Summary
Modifier and Type | Field and Description
------------------|----------------------
`protected boolean` | `visible`<br/>Indicates if `NuComponent` is visible or not.
`protected NuWindow` | `window`<br/>References the `NuWindow` displaying the `component`.

## Method Summary
Modifier and Type | Method and Description
------------------|-----------------------
void | [`setVisible(boolean visible)`](#setvisible)<br/>Sets visible of `NuComponent`.
boolean | [`remove()`](#remove)<br/>Removes component from `window`.

## Method Detail
### setVisible
`public void setVisible(boolean visible)`

Shows or hides this component depending on the value of parameter `visible`.

**Parameters:**

&nbsp;&nbsp;&nbsp;`visible` - if true, shows this component; if false, hides this component

### remove
`public boolean remove()`

Removes this component from `window`. Removed components will not be displayed in the `NuWindow` they were removed from.

**Returns:**

&nbsp;&nbsp;&nbsp;`boolean `- true if component was successfuly removed; otherwise false