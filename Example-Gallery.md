This gallery is a collection of the scenes that I created to demonstrate ManimRT's capabilities during development. Feel free to use them as a template in your own scenes.

# ManimRT Example

https://github.com/user-attachments/assets/8b971f01-36d9-4e0c-a136-2d750d31f42e

```py
from manim import *
from manim_rt import *

class ManimRTExample(ThreeDScene):
    def construct(self):
        self.set_camera_orientation(phi=65*DEGREES, theta=-135*DEGREES, zoom=1.5) 
        sphere = RTSphere(color=BLUE)
        ray = Ray3D([-5, 0, 0], length=10, color=RED)
        self.begin_ambient_camera_rotation(0)
        self.play(GrowFromCenter(sphere))
        self.play(Create(ray, run_time=2))
        self.wait(2)
```

# Ray-Sphere Intersection

![RayIntersectionTest_ManimCE_v0 18 0](https://github.com/user-attachments/assets/fae08dd0-48b9-469b-ae05-3ed11b054db1)

```py
from manim import *
from manim_rt import *

class RaySphereIntersection(ThreeDScene):
    def construct(self):
        self.set_camera_orientation(phi=75 * DEGREES, theta=-95 * DEGREES)
        axes = ThreeDAxes()
        red_ray = Ray3D([-3, 0, 0], RIGHT, 5, color=RED)
        sphere = RTSphere(color=BLUE)
        hit_points = sphere.get_intersection(red_ray)
        for hit_point in hit_points:
            hit_point_obj = Dot3D(hit_point)
            self.add(hit_point_obj)
        self.add(axes, red_ray, sphere)
```