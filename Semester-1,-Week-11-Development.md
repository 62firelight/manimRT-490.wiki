# What's New

## Finished Features

* As a user I want to find the intersection point between a ray and a plane so I can demonstrate ray-plane intersections
* As a developer I want to add a new object (other than spheres) that rays can intersect so that I can teach ray-tracing for different objects in my scene

## Tutorial - Adding a new object to ManimRT
https://github.com/62firelight/manimRT-490/wiki/Adding-a-new-object-to-ManimRT

## Script Update for Ray-Object Intersections

* Added a simple example that aims to calculates the intersection(s) between a ray and a transformed sphere

https://docs.google.com/document/d/1j2JA1Lx1HTZdF_F1Iu-l4CO_TiWdxt9ipMog1pYYnRw/edit#heading=h.vjxy6y5dgdf

# Feature Showcase

## Plane Implementation

Intersections between a ray and a plane (transformed in every possible way) can now be calculated.

![RTPlaneTest_ManimCE_v0 18 0](https://github.com/62firelight/manimRT-490/assets/54054879/c2ddec7a-eec6-4e0c-85c6-584d93493629)

<details>
<summary>Code (click to reveal)</summary>

```py
from manim import *

from manim_rt.RTPlane import RTPlane
from manim_rt.Ray3D import Ray3D

class RTPlaneTest(ThreeDScene):
    def construct(self):
        self.set_camera_orientation(phi=45*DEGREES, theta=45*DEGREES)
        
        axes = ThreeDAxes()
        labels = axes.get_axis_labels()
    
        plane_centre = [0.5, 0.5, -0.5]
        plane = RTPlane(plane_centre, 2, 4, 6, 45 * DEGREES, 45 * DEGREES, 45 * DEGREES)
        
        ray_start = [1, -1, 1]
        ray = Ray3D(ray_start, np.subtract(plane_centre, ray_start), 5, color=RED)
        
        hit_points = plane.get_intersection(ray)
        
        first_hit_point = hit_points[0]
        self.add(Dot3D(first_hit_point))
        
        unit_normal = Ray3D(first_hit_point, ray.get_unit_normal(0), color=GREEN)
        
        self.add(axes, labels, plane, ray, unit_normal)
```
</details>