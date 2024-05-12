Objects supported by ManimRT are based off existing mobjects in Manim. This tutorial will go through how to add a new object by creating a new RT object that inherits an existing Manim mobject. Completely new RT objects are not currently supported.

An RTPlane will be implemented as part of this tutorial.

## Creating a ManimRT object

Create a new Python file and name it `RTObject.py`, replacing `Object` with the name of the object to be implemented.

As we are implementing a Plane, this new file will be named `RTPlane.py`.

## Testing the ManiMRT object

This test scene can be used to test ManimRT objects:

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

