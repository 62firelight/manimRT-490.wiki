# What's New

## Overview

* Added a method to colour in pixels
* Reduced the size of the "projection point" in the default camera mobject
* Reduced the thickness of the lines in the default camera mobject
* From the TODO list in code comments:
    * Ensured that exceptions are thrown whenever appropriate during the methods for the lighting-related vectors
    * Moved clamp method from Ray3D.py to Utility.py
    * Cleaned up formatting when printing ray equations

## Feature - Colouring in Pixels

This was mainly accomplished by using the Square mobject (which the RTPlane class is based on).

The main challenge here was getting the scale of the Square just right.

An interesting observation from this image is that the bottom of the cone in the ray does not seem to have a solid surface.

![CameraTest_ManimCE_v0 18 0](https://github.com/62firelight/manimRT-490/assets/54054879/5bf01b04-0b0f-4282-94cd-65943880e371)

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

For ray equations, floating point numbers are now rounded (to 1 decimal place by default) and integers no longer have a trailing dot.

**Before**

![image](https://github.com/62firelight/manimRT-490/assets/54054879/3bc53c2b-bc62-405c-91ad-6b5cf445aa12)

**After**

![image](https://github.com/62firelight/manimRT-490/assets/54054879/77075d5d-8024-476f-8b5e-aeb3bff95e07)

## Cosmetic - Camera Grid

The camera now looks like it is contained within a blue box, so it doesn't lack boundary lines on two of its sides.

It might be better to make these boundary lines white in future versions, but I think blue is fine for now.

**Before**

![CameraTest_ManimCE_v0 18 0](https://github.com/62firelight/manimRT-490/assets/54054879/5bf01b04-0b0f-4282-94cd-65943880e371)

**After**

![CameraTest_ManimCE_v0 18 0](https://github.com/62firelight/manimRT-490/assets/54054879/1f62351f-09df-404b-a8d5-59dd597d4b1a)

# Issues

## Pixel square doesn't transform with camera

![BasicRayTracingAlgorithm_ManimCE_v0 18 0](https://github.com/62firelight/manimRT-490/assets/54054879/92a1ca49-bc0f-4df5-bca1-b8a696fceb75)

The camera doesn't keep track of its transformations like the RT objects do, so the coloured pixels won't be rotated (and scaled from what I'm assuming) correctly by default (as seen above).

A quick fix to this is to just apply the same transformations to the coloured pixel (resulting in the image below), but this is not an ideal solution.

![BasicRayTracingAlgorithm_ManimCE_v0 18 0](https://github.com/62firelight/manimRT-490/assets/54054879/53837e9d-f992-47ac-9cff-8a6ed3cbde68)

A more ideal solution may be to allow the camera to keep track of its own transformations (similar to RTSphere and RTPlane), so that any method calls using the same camera object will account for those transformations.

## Known Limitations (so far)

* **The get_intersection method must be called after the ray has been constructed.** Maybe it would be better to tell ManimRT to calculate the intersections when we initialize a Ray3D object?
* **Rays can only intersect one object at a time.** For example, if I write `object2.get_intersection(ray)` after `object1.get_intersection(ray)`, then the ray will only store the intersections with object2 instead of combining the intersections from object1 and object2 together. This isn't an actual ray tracer so I don't know how big of a problem this may be. You can simply just do whatever you want with the intersections of object1 before moving onto doing whatever with the intersections of object2 and I think it should function just fine as long as you remember to add whatever objects or animations you want to the scene before doing more intersection calculations. If I wanted to illustrate Constructive Solid Geometry (CSG), then this may be a major problem as we will need to know all of the combined intersections with a given ray. 
* **Transformations to an already constructed RT object are not tracked.** If I make a plane that is 2 units big on the Y axis, I can't do anything else with it (at least not in an ManimRT-friendly way). I can still call the stretch, rotate, or shift methods to transform the object, but those further transformations won't be tracked. I think it would a be simple fix to address this, but I would need to know how much of a priority this would be.

# Questions

1. Which limitations are acceptable and which of them aren't? (see the text highlighted in bold from the section above)
2. How are meetings going to work between semesters?
3. How do people organize their 4th year project work between semesters?
4. What content would an outline of the potential SoME video look like? (maybe Introduction to Ray Tracing, Ray-Object Intersections, Lighting, Shadows + Reflections + Refractions)

# What's Next

## To-Do List