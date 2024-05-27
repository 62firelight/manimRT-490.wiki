# What's New

## Overview

* Added a method to colour in pixels
* Reduced the size of the "projection point" in the default camera mobject
* From the TODO list in code comments:
    * Ensured that exceptions are thrown whenever appropriate during the methods for the lighting-related vectors
    * Moved clamp method from Ray3D.py to Utility.py
    * Cleaned up formatting when printing ray equations

## Feature - Colouring in Pixels

This was mainly accomplished by using the Square mobject (which the RTPlane class is based on).

The main challenge here was getting the scale of the Square just right.

![CameraTest_ManimCE_v0 18 0](https://github.com/62firelight/manimRT-490/assets/54054879/54c64911-397d-4250-a61e-dc39286afa42)

<details>
<summary>Code (click to reveal)</summary>

```py
from manim import * 
from manim_rt import *
from manim_rt.RTCamera import RTCamera
from manim_rt.Ray3D import Ray3D
 

class CameraTest(ThreeDScene):
    def construct(self):
        self.set_camera_orientation(phi=65*DEGREES, theta=-95*DEGREES, zoom=8)
        
        axes = ThreeDAxes()
        labels = axes.get_axis_labels()
        
        camera = RTCamera([0, 0, 1])
        
        red_ray = camera.draw_ray(8, 5, color=RED, distance=1.5, thickness=0.01)
        green_pixel = camera.colour_pixel(8, 5, color=GREEN)
        
        self.add(axes, labels, camera, red_ray, green_pixel)
```
</details>

## Cosmetic - Ray Equation Formatting

For ray equations, floating point numbers are now rounded and integers no longer have a trailing dot.

**Before**

![image](https://github.com/62firelight/manimRT-490/assets/54054879/3bc53c2b-bc62-405c-91ad-6b5cf445aa12)

**After**

![image](https://github.com/62firelight/manimRT-490/assets/54054879/77075d5d-8024-476f-8b5e-aeb3bff95e07)

# What's Next

## Issues

### Pixel square doesn't transform with camera

![BasicRayTracingAlgorithm_ManimCE_v0 18 0](https://github.com/62firelight/manimRT-490/assets/54054879/92a1ca49-bc0f-4df5-bca1-b8a696fceb75)

The camera doesn't keep track of its transformations like the RT objects do, so the coloured pixels won't be rotated (and scaled from what I'm assuming) correctly by default (as seen above).

A quick fix to this is to just apply the same transformations to the coloured pixel (resulting in the image below), but this is not an ideal solution.

![BasicRayTracingAlgorithm_ManimCE_v0 18 0](https://github.com/62firelight/manimRT-490/assets/54054879/53837e9d-f992-47ac-9cff-8a6ed3cbde68)

A more ideal solution may be to allow the camera to keep track of its own transformations (similar to RTSphere and RTPlane), so that any method calls using the same camera object will account for those transformations.

## Questions

## To-Do List