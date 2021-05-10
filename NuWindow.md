[`package NuSwing`](https://github.com/odinbi/Nu-Swing/wiki/NuSwing-(package))

# Class NuWindow

`NuSwing.NuWindow`

***

`public class NuWindow`

A `NuWindow` is a container that can display it's contents in a [`JFrame`](https://docs.oracle.com/javase/7/docs/api/javax/swing/JFrame.html). `NuWidndow` has an [`ArrayList`](https://docs.oracle.com/javase/8/docs/api/java/util/ArrayList.html) [`elements`](#field-summary) of type [`NuComponent`](https://github.com/odinbi/Nu-Swing/wiki/NuComponent).

The `elements` are automatically displayed by [`WindowRunner`](#nested-class-summary) that calls repaint on [`NuPanel`](#nested-class-summary) which draws the `elements`.

***

## Nested Class Summary
Modifier and Type | Class and Description
------------------|----------------------
private class | `NuWindow.WidownRunner`<br/>This class implements [`Runnable`](https://docs.oracle.com/javase/7/docs/api/java/lang/Runnable.html) support for the `NuWindow` class.
private class | `NuWindow.NuPanel`<br/>This class extends [`JPanel`](https://docs.oracle.com/javase/7/docs/api/javax/swing/JPanel.html) and overwrites the `paintComponent` method to provide functionality for drawing.

## Field Summary
Modifier and Type | Field and Description
------------------|----------------------
`private ArayList<NuComponent>` | `elements`<br/>the element list containing all children of `NuWindow`.
`private JFrame` | `frame`<br/>provides a frame for `NuWindow`.
`private` [`NuColor`]() | `color`<br/>the background color of `NuWindow`.
`private int` | `refreshRate`<br/>defines the refresh rate of `WindowRunner`.
`private Thread` | `t`<br/>the internal drawing `Thread` of `NuWindow`.
`private int` | `x`<br/>the x-axis dimension of `NuWindow`.
`private int` | `y`<br/>the y-axis dimenstion of `NuWindow`.

## Constructor Summary
|Constructor and Description |
|----------------------------|
`NuWindow(int x, int y)`<br/>Constructs a new window with the dimensions `x` and `y`.
`NuWindow(String title, int x, int y)`<br/>Constructs a new window with title `title`, and dimensions `x` and `y`.
`NuWindow(int x, int y, NuColor color)`<br/>Constructs a new window with dimensions `x` and `y`, and the background color `color`.
`NuWindow(String title, int x, int y, NuColor color)`<br/>Constructs a new window with title `title`, dimensions `x` and `y`, and background color `color`.

## Method Summary
 