[`package NuSwing`](https://github.com/odinbi/Nu-Swing/wiki/NuSwing-(package))

# Class NuButton

[`NuSwing.NuComponent`](https://github.com/odinbi/Nu-Swing/wiki/NuComponent)<br/>
&nbsp;&nbsp;&nbsp;`NuSwing.NuButton`

***
`public class NuButton`<br/>`extends NuComponent`


An implementation of a "push" button.

Buttons can be configured by [`Runnable`](https://docs.oracle.com/javase/8/docs/api/java/lang/Runnable.html). Using a `Runnable` with a button allows the button to perform an action when pushed.

Providing no `action` will result in an inactive button. Providing an empty `action`, an action that does nothing, makes the button clickable, but will not do anything. Providing an `action` with functionality will result in that fucntionality being invoked when the button is pushed.

***

## Field Summary
Modifier and Type | Field and Description
------------------|----------------------
`private Runnable` | `action`<br/>The action the button will perform when pressed.

## Constructor Summary
| Constructor and Description |
|-----------------------------|
| `NuButton(String name,`[`NuPoint`](https://github.com/odinbi/Nu-Swing/wiki/NuPoint)`positiong, int width, int height)`<br/>Crates a new button with the name `name`, at the position `position` with the dimensions `width` x `height`. |
| `NuButton(String name, NuPoint position, int width, int height, Runnable action)`<br/>Crates a new button with the name `name`, at the position `position` with the dimensions `width` x `height`, and the action `action`. |

## Method Summary
Modifier and Type | Method and Description
------------------|-----------------------
`void` | [`setAction(Runnable action)`](#setaction)<br/>Sets the action of this `NuButton`.
`void` | [`setVisible(boolean visible)`](#setvisible)<br/>Sets visible of this `NuButton`.

## Method Detail
### setAction
`public void setAction(Runnable action)`

Sets `this.action` to `action` of this `NuButton`.

**Parameters:**

&nbsp;&nbsp;&nbsp;If `action` is null the button will become inactive.<br/>&nbsp;&nbsp;&nbsp;If `action` is an empty method `() -> ();` then the button will perform no action when pushed.<br/>&nbsp;&nbsp;&nbsp;Otherwise, this `NuButton` will perform the method provided by `action` when pushed.

### setVisible
`public void setVisible(boolean visible)`

Shows or hides this `NuButton` depending on the value of parameter visible.

**Parameters:**

&nbsp;&nbsp;&nbsp;visible - if true, shows this component; if false, hides this component