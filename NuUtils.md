[`package NuSwing`](https://github.com/odinbi/Nu-Swing/wiki/NuSwing-(package))

# Class NuUtils

`NuSwing.NuUtils`

***

`public class NuUtils`

`NuUtils` implements various utility methods for the user, such as various setups for [`JFileChooser`](https://docs.oracle.com/javase/8/docs/api/javax/swing/JFileChooser.html), and [`Exception`](https://docs.oracle.com/javase/8/docs/api/java/lang/Exception.html) handling for [`sleep`](https://docs.oracle.com/javase/8/docs/api/java/lang/Thread.html#sleep-long-).

***

## Method Summary
Modifier and Type | Method and Description
------------------|-----------------------
`static void` | [`sleep(int ms)`](#sleep)<br/>Causes the currently executing thread to sleep (temporarily cease execution) for the specified number of milliseconds.
`static void` | [`sleep()`](#sleep-1)<br/>Causes the currently executing thread to sleep (temporarily cease execution) for 40 milliseconds.
`static` [`File`](https://docs.oracle.com/javase/8/docs/api/java/io/File.html) | [`fileSelector()`](#fileselector)<br/>Opens a file chooser dialogue and returns selected file.
`static File[]` | [`multiFileSelector`](#multifileselector)<br/>Opens a file chooser dialogue and returns all selected files.
`static File` | [`fileSaver`](#filesaver)<br/>Opens a file saver dialogue and returns the selected file.

## Method Details
### sleep
`public static void sleep(int ms)`

Causes the currently executing thread to sleep (temporarily cease execution) for the specified number of milliseconds. Handles Exception thrown by `Thread.sleep`.

**Parameters:**

&nbsp;&nbsp;&nbsp;`ms` - the specified amount of milliseconds

### sleep
`public static void sleep()`

Causes the currently executing thread to sleep (temporarily cease execution) for 40 milliseconds. Handles Exception thrown by `Thread.sleep`.

40 milliseconds is the gap between each refresh cycle in [`NuWindow`](https://github.com/odinbi/Nu-Swing/wiki/NuWindow). `NuWindow` has a refreshrate of 25 Hz.

### fileSelector
`public static File fileSelector()`

Opens a file chooser dialogue with the option to select a single file. The file must already exist. Returns the selected file.

**Returns:**

&nbsp;&nbsp;&nbsp;the selected file

### multiFileSelector
`public static File[] multiFileSelector()`

Opens a file chooser dialogue with the option to select multiple files. The files must already exist. Returns the selected files.

**Returns:**

&nbsp;&nbsp;&nbsp;the selected files

### fileSaver
`public static File fileSaver()`

Opens a file saver dialogue with the option to select a single file. Creates a new file if the file selected does not exist. Returns the selected file.

**Returns:**

&nbsp;&nbsp;&nbsp;the selected file