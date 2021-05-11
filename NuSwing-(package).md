This is the `NuSwing package` page

***

# Package NuSwing

This package provides a complete set of classes for a basic GUI toolkit. It contains classes provides functionality for simple object-oriented graphic displays, as well as functionality for dynamic drawing. It also contains classes that offer interactive functionalities such as buttons and text fiels.

## Class Summary
Class | Description
------|------------
[`NuWindow`](https://github.com/odinbi/Nu-Swing/wiki/NuWindow) | Provides a display for the classes of `NuSwing`.
[`NuUtils`](https://github.com/odinbi/Nu-Swing/wiki/NuUtils) | Provides utilit functions.
[`NuColor`](https://github.com/odinbi/Nu-Swing/wiki/NuColor) | Encapsulates colors.
[`NuComponent`](https://github.com/odinbi/Nu-Swing/wiki/NuComponent) | An object that has a graphical representation in `NuSwing`.
[`NuButton`](https://github.com/odinbi/Nu-Swing/wiki/NuButton) | Provides button functionality.
[`NuTextfield`](https://github.com/odinbi/Nu-Swing/wiki/NuTextfield) | Provides textfield functionality.
[`NuShape`](https://github.com/odinbi/Nu-Swing/wiki/NuShape) | The abstract representation of a geometric shape in `NuSwing`.
[`NuPoint`](https://github.com/odinbi/Nu-Swing/wiki/NuPoint) | Reresentation of a point in the carthesian coordinate system.
[`NuLine`](https://github.com/odinbi/Nu-Swing/wiki/NuLine) | A class with the graphical representation of line segment.
[`NuCircle`](https://github.com/odinbi/Nu-Swing/wiki/NuCircle) | A class with the graphical representation of a circle.
[`NuRectangle`](https://github.com/odinbi/Nu-Swing/wiki/NuRectangle) | A class with the graphical representation of a rectangle.
[`NuPolygon`](https://github.com/odinbi/Nu-Swing/wiki/NuPolygon) | A class with the graphical representation of an arbitrary polygon.
[`NuText`](https://github.com/odinbi/Nu-Swing/wiki/NuText) | A class with the graphical representation of a string.

## Pacage NuSwing Description

The standard approach of using the `NuSwing` package consist of the following steps:
1. Create a new `NuWindow`.
2. Create a new `NuComponent`, by making a new object of any of the `NuComponent` or `NuShape` subclasses.
3. Add the `NuComponent` to `NuWindow`.

This example program follows this outline to displays a red circle on a gray background.

```java
import NuSwing.*;

public class NuSwingCircleExample {
    public static void main(String[] args){
        NuWindow nw = new NuWindow("Simple Cricle", 300, 300, NuColor.GRAY);
        NuCircle nc = new NuCircle(50, new NuPoint(150, 150), NuColor.RED);
        nw.addComponent(nc);
    }
}
```

The complete class diagram of `NuSwing`:

![class hierarchy](https://github.com/odinbi/Nu-Swing/blob/main/examples/images/NuSwing%20Overview%20transparent.png)
