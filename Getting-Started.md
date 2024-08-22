# Requirements

* **[Python](https://www.python.org/) 3.12**

* **[Manim](https://www.manim.community/) v0.18.1**

# Installation

ManimRT can be installed with the following pip command:

`pip install -i https://test.pypi.org/simple/ manim-rt`

Other methods of installation are currently not supported.

# Example Scene 

An example scene can be used to test if ManimRT was installed correctly.

## Animating a ray

1. Open a text editor (such as Notepad) and paste in the following code:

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

2. Save this file as `ManimRTExample.py` in a folder that is easily accessible (e.g. the desktop). 

3. Using a command line interface (e.g. Command Prompt on Windows or the terminal on Linux), navigate to the folder where you created `ManimRTExample.py` and type in the following command to render the example scene:

`manim -pql ManimRTExample.py`

Manim will display some information as it renders the example scene and creates an MP4 file. Once finished, your default movie player will play the newly created MP4 file, which should appear the same as in the video below:

https://github.com/user-attachments/assets/76830c66-4a86-45c3-9a1b-3af2519661fc

If you see this video, then congratulations! You've just rendered your first ManimRT scene. 

If you get an error message, don't see the video, or if the video output appears differently to the video above, then something has gone wrong. Try double-checking that you've performed the above steps in the right order. The [Manim FAQ](https://docs.manim.community/en/stable/faq/index.html) may be useful for troubleshooting in this case.

## Explanation

Below is a brief explanation of the above code.

The first two lines import the contents of both Manim and ManimRT. Note that ManimRT is reliant on the existing Manim library.

```py
from manim import *

from manim_rt import *
```

According to Manim's own [Quickstart section](https://docs.manim.community/en/stable/tutorials/quickstart.html#explanation), this is the recommended way of using Manim, as it is very likely that you will end up using multiple names from the Manim and ManimRT namespace. The code uses `ThreeDScene`, `DEGREES`, `RED`, `BLUE`, and `Create` from Manim. `RTSphere` and `Ray3D` are both imported from ManimRT.

 

# Uninstallation

Assuming that ManimRT was initially installed with pip, ManimRT can be uninstalled with the following pip command:

`pip uninstall manim-rt`

