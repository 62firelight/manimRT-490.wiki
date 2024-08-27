# Example Gallery

This gallery is a collection of the scenes that I created to demonstrate ManimRT's capabilities during development. These are not meant to be the neatest images or animations, but will hopefully be useful as a starting point for different scenes. Feel free to use them as a template.

## Camera and Ray

![CameraTest_ManimCE_v0 18 0](https://github.com/user-attachments/assets/383a6337-672b-4672-8b4e-07409924456b)

```py
from manim import * 
from manim_rt import *

class CameraAndRay(ThreeDScene):
    def construct(self):
        self.set_camera_orientation(phi=-45*DEGREES, frame_center=[0, 0, 0.25], zoom=5.5)
        camera = RTCamera([0, 0, 1], focal_length=1)
        red_ray = camera.draw_ray(8, 5, color=RED, length=1.75, thickness=0.005)
        self.add(camera, red_ray)
```

## Ray-Sphere Intersection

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

## Ray-Sphere Intersections (Transformed Sphere)

![TransformedRayIntersectionTest_ManimCE_v0 18 0](https://github.com/user-attachments/assets/8af474a6-25e4-4445-b27b-5def6c14e9c5)

```py
from manim import *
from manim_rt import *

class RaySphereIntersectionTransformed(ThreeDScene):
    def construct(self):
        self.set_camera_orientation(phi=75 * DEGREES, theta=-90 * DEGREES)
        
        axes = ThreeDAxes()
        x_label = MathTex("x").next_to(axes.get_x_axis().get_end(), buff=0.25).shift([-0.5, 0.5, 0])
        z_label = MathTex("z").next_to(axes.get_z_axis().get_end(), buff=0.25).shift([0, 3, 0])
        red_ray = Ray3D([-4, 0, 0], RIGHT, 8, color=RED)
        camera = RTCamera([-4, 1.75, 0], image_width=3, image_height=3).rotate(90*DEGREES, RIGHT).rotate(90*DEGREES, IN)
        sphere = RTSphere([0, 0, 0], x_scale=2, y_scale=2, z_scale=2)
        sphere.set_color(BLUE)
        
        hit_points = sphere.get_intersection(red_ray)
        
        intersections_text = VGroup()
        intersections_text = VGroup(Tex("\\textbf{Hit Points}"), MathTex("(-2, 0, 0)"), MathTex("(2, 0, 0)"))
        
        for hit_point in hit_points:
            hit_point_obj = Dot3D(hit_point)
            self.add(hit_point_obj)
            
        intersections_text.arrange(DOWN).to_corner(DR, buff=1.5).scale(1.45).shift([0, -0.35, 0])
        sphere_text = VGroup(Tex("\\textbf{Sphere at Origin}"), Tex("Radius is 2")).set_color(BLUE).arrange(DOWN).to_corner(UR, buff=1.5).scale(1.45).shift([0.25, 0.5, 0])
        
        hit_point_normal = hit_points[0]
        
        red_ray_equation = MathTex(red_ray.get_equation(), color=RED).scale(1.25)
        
        equations = VGroup(red_ray_equation).arrange(DOWN, center=False, aligned_edge=LEFT).to_edge(LEFT).shift([0, -1.9, 0])
        
        self.add(axes, camera, red_ray, sphere)
        self.add_fixed_in_frame_mobjects(equations)
        self.add_fixed_in_frame_mobjects(intersections_text)
        self.add_fixed_in_frame_mobjects(sphere_text)
        self.add_fixed_in_frame_mobjects(x_label)
        self.add_fixed_in_frame_mobjects(z_label)
```

## ManimRT Example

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