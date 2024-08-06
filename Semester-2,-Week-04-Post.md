# What's New

* Renamed the `distance` parameter to `length` in the Ray3D Mobject (and all scenes that refer to `distance`)
* Fixed typos in Ray3D's `get_equation` method
* Tested the distribution of ManimRT by "releasing" it on TestPyPI 

# Packaging ManimRT

## Release

I have tested releasing ManimRT as a package.  

You can find (and install) the ManimRT package on TestPyPI here -- https://test.pypi.org/project/manim-rt/ 

Make sure to uninstall ManimRT after using it, as this version will most likely be replaced later.

As part of "releasing" this package, I added some lines to the `__init__.py` file so that it imported everything from the classes (e.g., `RTSphere`, `Ray3D`, `RTCamera`) in the same directory. This addition ensured that I wouldn't have to add unnecessary notation when using ManimRT (e.g. `RTSphere.RTSphere` to refer to an RTSphere).

## Plugin Template

https://pypi.org/project/manim-plugintemplate/

The plugin template at this link was helpful in getting an idea of what to do for the file structure and what to do with the different files.

However, I thought there were some gaps in the documentation for how to do specific things (for example, it doesn't tell you how to authenticate yourself when you upload a package) as it seems to expect you to know how to do those things by default. I think it's a good guide if you're already familiar with uploading packages to PyPI, but not so much if you're a beginner (like me).

# Questions

## Big Question

Could you try installing the ManimRT package from TestPyPI and testing to see if it works (using the code below)? 

Remember to uninstall ManimRT after testing it. 

Use the following command to install ManimRT.

`pip install -i https://test.pypi.org/simple/ manim-rt`

Create a file called `ManimRTExample.py` and paste the following code:
```py
from manim import *

from manim_rt import *


class ManimRTExample(ThreeDScene):
    def construct(self):
        self.set_camera_orientation(phi=65*DEGREES, theta=-135*DEGREES, zoom=1.5)
        
        sphere = RTSphere(color=BLUE)
        
        ray = Ray3D([-5, 0, 0], length=10, color=RED)
        
        self.begin_ambient_camera_rotation(0)
        
        self.add(sphere)
        
        self.play(Create(ray, run_time=2))
        
        self.wait(2)
```

Open a command line interface and go to the directory with `ManimRTExample.py`. Use the following command to test the scene:

`manim -pql ManimRTExample.py`

After confirming if it works or not, uninstall ManimRT. `pip uninstall manimrt` should do the trick.

## Other Questions

1. Any experience using Sphinx and/or Furo (the same tools used to generate the documentation for Manim)? 
2. What would be the preferred format for ManimRT's documentation? Is the GitHub Wiki enough? Or should it look like the existing Manim documentation?

# What's Next