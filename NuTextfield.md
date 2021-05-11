[`package NuSwing`](https://github.com/odinbi/Nu-Swing/wiki/NuSwing-(package))

# Class NuTextfield

[`NuSwing.NuComponent`](https://github.com/odinbi/Nu-Swing/wiki/NuComponent)<br/>
&nbsp;&nbsp;&nbsp;`NuSwing.NuTextfield`

***

`public class NuTextfield`<br/>`extends NuComponent`

`NuTextfield` is a component that allows the editing of a single line of text.

***

## Constructor Summary
| Constructor and Description |
|-----------------------------|
| `NuTextfield(String text,`[`NuPoint`](https://github.com/odinbi/Nu-Swing/wiki/NuPoint)`position)`<br/>Creates a new text field with the text `text` at the position `position`. |
| `NuTextfield(String text, NuPoint position, int width, int height)`<br/>Creates a new text field with the text `text` at the position `position`, with the dimensions `width` x `height`. |

## Method Summary
Method and Type | Method and Description
----------------|-----------------------
String | [`getText()`](#gettext)<br/>Gets text from this `NuTextfield`.
void | [`setText(String text)`](#settext)<br/>Sets text to `text` in this `NuTextfield`.

## Method Detail
### getText
`public String getText()`

Retrieves the current text from the text field in this `NuTextfield`.

**Returns:**

&nbsp;&nbsp;&nbsp;the retrieved text

### setText
`public void setText(String text)`

Sets the current string in the text field to `text`.

**Parameters:**

&nbsp;&nbsp;&nbsp;`text` - the specified text