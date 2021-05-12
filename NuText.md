[`package NuSwing`](https://github.com/odinbi/Nu-Swing/wiki/NuSwing-(package))

# Class NuText

[`NuSwing.NuComponent`](https://github.com/odinbi/Nu-Swing/wiki/NuComponent)<br/>
&nbsp;&nbsp;&nbsp;[`NuSwing.NuShape`](https://github.com/odinbi/Nu-Swing/wiki/NuShape)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`NuSwing.NuText`

***

`public class NuText`<br/>`extends NuShape`

The `NuText` class represents a [`String`](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html) drawn onto a carhtesian coordinate space.

***

## Field Summary
Modifier and Type | Field and Description
------------------|----------------------
private String | `text`<br/>The string drawn.
private int | `fontSize`<br/>The font size of `text`.

## Constructor Summary
| Constructor and Description |
|-----------------------------|
| `NuText(String text)`<br/>Creates a new text component with the text `text`. |
| `NuText(String text, NuPoint position)`<br/>Creates a new text component with the text `text` at the position `position`. |
| `NuText(String text, int fontSize)`<br/>Creates a new text component with the text `text` and font size `fontSize`. |
| `NuText(String text, int fontSize, NuPoint position)`<br/>Creates a new text component with the text `text` and font size `fontSize` at the position `position`. |

## Method Summary
Modifier and Type | Field and Description
------------------|----------------------
void | [`setFontSize(int pts)`](#setfontsize)<br/>Sets the font size to `pts`.
void | [`setText(String text)`](#settext)<br/>Sets the text to `text`.


## Method Detail
### setFontSize
`public void setFontSize(int pts)`

Sets `fontSize` to `pts`. The font size is measured in points, which is the common unit for most text editors.

**Parameters:**

&nbsp;&nbsp;&nbsp;`pts` - the specified font size

### setText
`public setText(String text)`

Sets `this.text` to `text`. Changes the text displayed by this `NuText`.

**Parameters:**

&nbsp;&nbsp;&nbsp;`text` - the specified text
