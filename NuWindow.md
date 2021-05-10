`package NuSwing`

# Class NuWindow

`NuSwing.NuWindow`

***

`public class NuWindow`

A `NuWindow` is a container that can display it's contents in a [`JFrame`](https://docs.oracle.com/javase/7/docs/api/javax/swing/JFrame.html). `NuWidndow` has an [`ArrayList`](https://docs.oracle.com/javase/8/docs/api/java/util/ArrayList.html) [`elements`](#field-summary) of type `NuComponent`.

The `elements` are automatically displayed by [`WindowRunner`](#nested-class-summary) that calls repaint on [`NuPanel`](#nested-class-summary) which draws the `elements`.

***

## Nested Class Summary
Modifier and Type | Class and Description
------------------|----------------------
private class | `NuWindow.WidownRunner`  This class implements [`Runnable`](https://docs.oracle.com/javase/7/docs/api/java/lang/Runnable.html) support for the `NuWindow` class.
private class | `NuWindow.NuPanel`  This class extends [`JPanel`](https://docs.oracle.com/javase/7/docs/api/javax/swing/JPanel.html) and overwrites the `paintComponent` method to provide functionality for drawing.

## Field Summary
Modifier and Type | Field and Description
------------------|----------------------
`private ArayList<NuComponent>` | `elements`  the element list containing all children of `NuWindow`.
`private JFrame` | `frame`  provides a frame for `NuWindow`.
`private` [`NuColor`]() | `color`  the background color of `NuWindow`.
`private int` | `refreshRate`  defines the refresh rate of `WindowRunner`.
`private Thread` | `t`  the internal drawing `Thread` of `NuWindow`.
`private int` | `x`  the x-axis dimension of `NuWindow`.
`private int` | `y`  the y-axis dimenstion of `NuWindow`.

## Constructor Summary
Constructor and Description
---------------------------
`NuWindow(int x, int y)`  Constructs a new window with the dimensions `x` and `y`.
`NuWindow(String title, int x, int y)`  Constructs a new window with title `title`, and dimensions `x` and `y`.
`NuWindow(int x, int y, NuColor color)`  Constructs a new window with dimensions `x` and `y`, and the background color `color`.
`NuWindow(String title, int x, int y, NuColor color)`  Constructs a new window with title `title`, dimensions `x` and `y`, and background color `color`.

## Method Summary
 