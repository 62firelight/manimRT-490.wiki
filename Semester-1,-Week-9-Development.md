## What's New

### Finished Features

* As a user I want to...
    * print a LaTeX equation for the Phong Illumination Model so I can illustrate the main equation required for lighting in a ray tracer
    * get a normal vector with a unit length (n hat) to any surface that a ray hits so I can calculate diffuse lighting
    * create a Manim mobject representing a point light source so I can easily illustrate lighting concepts in a scene
    * get a normalized vector that points towards a light source (l hat) in a scene so I can calculate diffuse lighting and shadows
    * get a normalized vector that is the reflection of the vector that points towards a light source in a scene (r hat) so I can calculate specular lighting
    * get a normalized vector that points towards the viewer of a scene (v hat) so I can calculate specular lighting
    * print a LaTeX equation for the Phong Illumination Model with multiple light sources so I can illustrate what happens when multiple light sources are used in a ray tracer
    * print a LaTeX equation for the Phong Illumination Model with multiple light sources and different light intensities so I can illustrate what happens with different colour intensities in a ray tracer
    * shoot a ray from a known hit point towards a light source to check for intersections so I can illustrate shadows
    * calculate the intensity of light from a light source for any point in the scene so I can calculate diffuse lighting

## Feature Showcase

These features are focused on the Phong Illumination Model (PIM), which can be used to approximate lighting in a ray tracer.

### PIM Equations

![PhongIlluminationModel_ManimCE_v0 18 0](https://github.com/62firelight/manimRT-490/assets/54054879/8751117a-85ff-4dab-bf73-aea715a10481)

<details>
  <summary>Code (click to reveal)</summary>

  ```python
from manim import *

class PhongIlluminationModel(Scene):
    def construct(self):
        phong = MathTex(r"I(\vec{p})=I_ak_a + I_dk_d(\hat{n} \cdot \hat{l}) + I_sk_s(\hat{r} \cdot \hat{v})^a")
        
        phong_multiple_lights = MathTex(r"I(\vec{p})=I_ak_a + \sum\limits_i(I_{d, i}k_d(\hat{n} \cdot \hat{l_i}) + I_{s, i}k_s(\hat{r_i} \cdot \hat{v})^a)")
        
        phong_multiple_lights_colours = MathTex(
        r"""
        \begin{pmatrix}
            R \\
            G \\ 
            B \\
        \end{pmatrix}
        = 
        \begin{pmatrix}
            A_rr_a \\
            A_gg_a \\ 
            A_bb_a \\
        \end{pmatrix}
        + 
        \sum\limits_i
        \begin{pmatrix}
            I_{r, i}(r_d(\hat{n} \cdot \hat{l_i}) + r_s(\hat{r_i} \cdot \hat{v})^a) \\
            I_{g, i}(g_d(\hat{n} \cdot \hat{l_i}) + g_s(\hat{r_i} \cdot \hat{v})^a) \\
            I_{b, i}(b_d(\hat{n} \cdot \hat{l_i}) + b_s(\hat{r_i} \cdot \hat{v})^a)
        \end{pmatrix}
        """)
        
        models = VGroup(phong, phong_multiple_lights, phong_multiple_lights_colours).arrange(DOWN)
        
        self.add(models)
        # self.play(Write(models))
  ```
</details>

### PIM Vectors

![RTPointLightSourceTest_ManimCE_v0 18 0](https://github.com/62firelight/manimRT-490/assets/54054879/a366dd30-ad62-49d8-a85a-b2809241838f)

<details>
  <summary>Code (click to reveal)</summary>
  
  ```python
from manim import *

from manim_rt.RTPointLightSource import RTPointLightSource
from manim_rt.RTSphere import RTSphere
from manim_rt.Ray3D import Ray3D
from manim_rt.RTCamera import RTCamera

class RTPointLightSourceTest(ThreeDScene):
    def construct(self):
        self.set_camera_orientation(phi=90 * DEGREES, theta=-90 * DEGREES, frame_center=[0, 0, 1], zoom=1.5)
        
        # Axes and X + Z labels
        axes = ThreeDAxes(x_length=8)
        x_label = MathTex("x").next_to(axes.get_x_axis().get_end())
        z_label = MathTex("z").next_to(axes.get_z_axis().get_end())
        
        # Camera
        camera = RTCamera([-3, 0, 3], focal_length=1, plane_width=3, plane_height=3, total_width=1, total_height=1)
        camera.rotate(-45 * DEGREES, UP, camera.projection_point_coords)
        
        # Ray
        ray = Ray3D(start=[-3, 0, 3], direction=[1, 0, -1], distance=4.5, color=RED)
        ray_text = MathTex("R=(-3, 0, 3) + \\lambda (1, 0, -1)").next_to(ray.get_start(), OUT, buff=0.375).shift(0.5 * RIGHT)
        
        # Sphere
        sphere = RTSphere([0, 0, -1])
        sphere.set_color(BLUE)
        
        # Light Source
        light = RTPointLightSource(center=[3, 0, 4], color=YELLOW)
        
        # Calculate hit points 
        hit_points = sphere.get_intersection(ray)
        
        # First hit point
        first_hit_point = hit_points[0]
        first_hit_point_dot = Dot3D(first_hit_point, color=PURPLE)
        
        # Second hit point
        second_hit_point = hit_points[1]
        second_hit_point_dot = Dot3D(second_hit_point, color=PURPLE)
        
        # Unit normal
        unit_normal = Ray3D(first_hit_point, ray.get_unit_normal(0), color=BLUE)
        unit_normal_text = MathTex("\\hat{n}").next_to(unit_normal.get_end(), RIGHT + OUT, buff=0.1)
        
        # Light vector
        light_vector = Ray3D(first_hit_point, ray.get_light_vector(0, light), color=YELLOW)
        light_vector_text = MathTex("\\hat{l}").next_to(light_vector.get_end(), RIGHT, buff=0.2)
        
        # Reflected light vector
        reflected_light_vector = Ray3D(first_hit_point, ray.get_reflected_light_vector(0, light), color=ORANGE)
        reflected_light_vector_text = MathTex("\\hat{r}").next_to(reflected_light_vector.get_end(), RIGHT + OUT, buff=0.1)
        
        # Viewer vector (points towards the viewer of scene)
        viewer_vector = Ray3D(first_hit_point, ray.get_viewer_vector(0, camera), color=GREEN)
        viewer_vector_text = MathTex("\\hat{v}").next_to(viewer_vector.get_end(), IN)
        
        # Shadow ray
        shadow_ray = ray.get_shadow_ray(0, light, color=LIGHT_BROWN)
        shadow_ray_text = VGroup(Tex("\\textbf{Shadow Ray}"), Tex("(no intersections)")).arrange(DOWN, aligned_edge=LEFT).next_to(shadow_ray.get_center(), RIGHT, buff=0.001)
        
        # This sphere will intersect with the shadow ray above
        blocking_sphere = RTSphere([2, 0, 2])
        blocking_sphere.set_color(LIGHT_GRAY)
        
        # Add all relevants objects and text to the image
        self.add(axes, sphere, light, camera, ray, first_hit_point_dot, second_hit_point_dot, unit_normal, light_vector, reflected_light_vector, viewer_vector, shadow_ray)
        self.add_fixed_orientation_mobjects(x_label, z_label, ray_text, unit_normal_text, light_vector_text, reflected_light_vector_text, viewer_vector_text, shadow_ray_text)
```
</details>

## Issues 

### Strange Layering Issue with Animation

https://github.com/62firelight/manimRT-490/wiki/Semester-1,-Week-8-Development#strange-layering-issue-with-animations

## Questions

1. Looking at the code for the feature showcases (from a glance, so not too deeply), is it easy to understand? (as in do the method calls make sense, should it be simplified further so less typing is required, should there be a method for automatically making mobjects out of vectors instead of needing to construct Ray3D objects, etc)
2. What academic sources should I be looking at for these fundamental ray tracing concepts? (Glassner's book is solid, but there must be more...)
3. How deeply should ManimRT go with refractions?

## What's Next

### To-Do List

From highest to lowest priority:

* Decide what to do between implementing more features or doing other things
    * Check TODO comments in code and potentially make changes based on those
    * Start on interim report/presentation
    * Develop full animation video for illustrating ray-object intersections
    * Elicit requirements for either lighting (this sprint) or reflections and refractions (next sprint)
    * As a user, I want to create a Manim mobject representing a human eye so I can introduce ray-tracing by comparing it with how humans perceive light
    * As a developer I want to add a new object (other than spheres) that rays can intersect so that I can teach ray-tracing for different objects in my scene
* Add docstrings to created classes and their methods
* Add option to initialize camera grid with x value and aspect ratio
* Generate spheres that intersect the ray at different points (2 intersection points + 1 intersection + no intersection)