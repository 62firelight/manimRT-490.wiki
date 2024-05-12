Objects supported by ManimRT are based off existing mobjects in Manim. This tutorial will go through how to add a new object by creating a new RT object that inherits an existing Manim mobject. Completely new RT objects are not currently supported.

An RTPlane will be implemented as part of this tutorial.

## Creating a ManimRT object

Create a new Python file and name it `RTObject.py`, replacing `Object` with the name of the object to be implemented.

As we are implementing a Plane, this new file will be named `RTPlane.py`.

## Testing the Manim mobject

It's a good idea to get an idea of how the object you're adding works before adding it into ManimRT.

This test scene can be used to test the Manim mobject.

![RTPlaneTest_ManimCE_v0 18 0](https://github.com/62firelight/manimRT-490/assets/54054879/6601540c-777d-43be-9139-8201f5833d5f)

```py
from manim import *

class RTObjectTest(ThreeDScene):
    def construct(self):
        self.set_camera_orientation(phi=45*DEGREES, theta=45*DEGREES)

        axes = ThreeDAxes()
        labels = axes.get_axis_labels()
        
        self.add(axes, labels)
```

For the plane mobject, Square is the closest mobject equivalent. However, it starts off like this:

![RTPlaneTest_ManimCE_v0 18 0](https://github.com/62firelight/manimRT-490/assets/54054879/a3b62814-5016-475c-b61d-9879a9497d56)

To make this Square resemble a typical X-Y unit plane, I looked into the Square class in the Manim source code.

The Square has one unique parameter in its constructor -- `side_length` which is set to 2 by default. While this is odd for a default value, having a default value of 2 actually makes the plane 1 unit long in both the X and Y direction when rendered.

Looking at the [Manim Reference manual](https://docs.manim.community/en/stable/reference.html), Square is descended from the VMobject class and therefore inherits the parameters in VMobject's constructor. We can change the parameters, but we'll need to know which ones are actually useful.

In this case, there are three parameters: `fill_color` (setting the plane's colour), `fill_opacity` (making sure the plane's colour is visible) and `stroke_opacity` (removing the white outline from the plane). 

Make sure to test the `stretch` (scaling), `rotate` (rotation) and `shift` (translation) methods on the object to test that it transforms as expected.