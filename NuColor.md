[`package nuswing`](https://github.com/odinbi/Nu-Swing/wiki/NuSwing-(package))

# Class NuColor
[`java.lang.Object`](https://docs.oracle.com/javase/7/docs/api/java/lang/Object.html)<br/>
&nbsp;&nbsp;&nbsp;[`java.awt.Color`](https://docs.oracle.com/javase/7/docs/api/java/awt/Color.html)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[`nuswing.NuColor`](https://docs.oracle.com/javase/8/docs/api/java/awt/Color.html)

***

`public class NuColor`<br/>`extends Color`

The `NuColor` class is used to encapsulate colors in the default sRGB space.

***

## Field Summary
Modifier and Type | Field and Description
------------------|----------------------
`static NuColor` | [`BLACK`](#black)<br/>The color Nero.
`static NuColor` | [`WHITE`](#white)<br/>The color White Smoke.
`static NuColor` | [`GRAY`](#gray)<br/>The color Dark Gray.
`static NuColor` | [`BLUE`](#blue)<br/>The color Light Slate Blue.
`static NuColor` | [`RED`](#red)<br/>The color Bittersweet.
`static NuColor` | [`YELLOW`](#yellow)<br/>The color Laser Lemon.
`static NuColor` | [`GREEN`](#green)<br/>The color Screamin' Green.

## Constructor Summary
| Constructor and Description |
|-----------------------------|
| `NuColor(int red, int green, int blue)`<br/>Creates an opaque sRGB color with the specified red, green and blue values in the range (0-255). |
| `NuColor(int hexRGB)`<br/>Creates an opaque sRGB color with the specified combined RGB value consisting of the red component in bits 16-23, the green component in bits 8-15, and the blue component in bits 0-7. Range (#000000 - #FFFFFF), decimal (0 - 16777215). |

## Field Detail
### BLACK
`public static NuColor BLACK`

The color Nero, sRGB = (32,32,32).

### WHITE
`public static NuColor WHITE`

The color White Smoke, sRGB = (245,245,245).

### GRAY
`public static NuColor GRAY`

The color Dark Gray, sRGB = (160,160,160).

### BLUE
`public static NuColor BLUE`

The color Light Slate Blue, sRGB = (102,102,255).

### RED
`public static NuColor RED`

The color Bittersweet, sRGB = (255,102,102).

### YELLOW
`public static NuColor YELLOW`

The color Laser Lemon, sRGB = (255,255,102).

### GREEN
`public static NuColor GREEN`

The color Screamin' Green, sRGB = (102,255,102).