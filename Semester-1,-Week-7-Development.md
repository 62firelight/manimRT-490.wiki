## Finished Features

These features were implemented with a new version of ManimRT that integrates more deeply into Manim's internal code. 

For example, the `Ray3D` object is now descended from `Arrow3D` rather than being its own wrapper object that makes Arrow3D objects.

* As a user, I want to...
   * Create a camera with a projection point connected to an image plane
   * Shoot rays out of each part of a camera's image plane
   * Create a sphere in the scene centered at the origin
   * Detect whether a ray hits a sphere in the scene
   * Calculate where the ray hits a sphere and get the intersection coordinates
   * Apply a linear transformation to the ray (inverse of an object's transformation) 
       * **NOTE:** Only translations are supported at the moment. A bit more effort (i.e., creating a new object descended from Sphere) would be needed to support rotations and scaling, as Manim does not seem to keep track of any rotation or scaling changes by default.
   * Calculate where the transformed ray hits the sphere
   * Apply the transformation to the calculated hit point between a ray and a transformed sphere
   * Find a sphere's normal when calculating a ray's hit point
   * Apply a transformation to the hit point's normal on a sphere to find the actual normal
   * Show the LaTeX equation for a ray as text
   * Create a ray that can start and end anywhere in the scene

[Spreadsheet link](https://docs.google.com/spreadsheets/d/1fQ4K6VfOswEKYFRq-yYmgP1OUR6wt2G5JBmt43XXbCE/edit?usp=sharing)

## Feature Showcase

[RTCamera.py](https://github.com/62firelight/manimRT-490/blob/main/manim_rt/RTCamera.py) and [Ray3D](https://github.com/62firelight/manimRT-490/blob/main/manim_rt/Ray3D.py) were used to create the following images.

### [Camera](https://github.com/62firelight/manimRT-490/blob/main/CameraTest.py)
```python
class CameraTest(ThreeDScene):
    def construct(self):
        self.set_camera_orientation(phi=-45*DEGREES)
        camera = RTCamera([0, 0, 4], focal_length=5)
        red_ray = camera.draw_ray(8, 5, color=RED)
        self.add(camera, red_ray)
```

![CameraTest_ManimCE_v0 18 0](https://github.com/62firelight/manimRT-490/assets/54054879/c92f2dd8-c9ea-49ae-afdf-116ff757f62f)

**TODO:** Create a full white border around the image plane instead of only having the borders on the top and left edges

### [Ray Intersection for Spheres at the Origin](https://github.com/62firelight/manimRT-490/blob/main/RayIntersectionTest.py)

```python
class RayIntersectionTest(ThreeDScene):
    def construct(self):
        self.set_camera_orientation(phi=75 * DEGREES, theta=-95 * DEGREES)
        
        axes = ThreeDAxes()
        red_ray = Ray3D([-3, 0, 0], RIGHT, 5, color=RED)
        sphere = Sphere()
        
        hit_points = red_ray.get_intersection(sphere)
        
        for hit_point in hit_points:
            hit_point_obj = Dot3D(hit_point)
            self.add(hit_point_obj)
        
        self.add(axes, red_ray, sphere)
```

![RayIntersectionTest_ManimCE_v0 18 0](https://github.com/62firelight/manimRT-490/assets/54054879/1ba98ccd-db05-4a5c-ac17-e60fab3e095c)

**TODO:** Maybe make the intersection dots larger or more visible? The `Dot3D` are just created for showing where the intersection points are in this instance, so there's probably no need.

## [Ray Intersection for Translated Spheres](https://github.com/62firelight/manimRT-490/blob/main/TransformedRayIntersectionTest.py)
```python
class TransformedRayIntersectionTest(ThreeDScene):
    def construct(self):
        self.set_camera_orientation(phi=75 * DEGREES, theta=-115 * DEGREES)
        
        axes = ThreeDAxes()
        red_ray = Ray3D([-3, 0, 0], RIGHT, 10, color=RED)
        sphere = Sphere([3, 1, 1], radius=2)
        
        hit_points = red_ray.get_intersection(sphere)
        
        for hit_point in hit_points:
            hit_point_obj = Dot3D(hit_point)
            self.add(hit_point_obj)
        
        first_hit_point_normal = red_ray.normals[0]
        green_ray = Ray3D(sphere.get_center(), first_hit_point_normal - sphere.get_center(), 5, color=GREEN)
        
        red_ray_equation = MathTex(red_ray.get_equation(), color=RED)
        green_ray_equation = MathTex(green_ray.get_equation(), color=GREEN)
        
        equations = VGroup(red_ray_equation, green_ray_equation).arrange(DOWN, center=False, aligned_edge=LEFT).to_corner(DL)
        
        self.add(axes, red_ray, green_ray, sphere)
        self.add_fixed_in_frame_mobjects(equations)
```

![TransformedRayIntersectionTest_ManimCE_v0 18 0](https://github.com/62firelight/manimRT-490/assets/54054879/3a7bcd5b-984c-47ff-a8ca-7c22d2c3e136)

**TODO:** Round numbers in LaTeX equation for ray and maybe remove the trailing .0 for whole float numbers

## Questions

1. Should the ray's direction be normalized? Should the choice to normalize the direction be left as a parameter?
2. What should the ray's default distance be? It is currently set to the camera's focal length, but sometimes the ray is not long enough to reach the center of the pixel it should be shooting through.
3. Should the origin on the camera image plane be located at the top-left of the plane?
4. Any obvious things that are not part of this current version of ManimRT? 

## To-Do List

From highest priority to lowest priority (italics indicate goals from earlier posts):

* Test this version of ManimRT more extensively
* Determine what to prioritize out of:
    * Adding rotation and scaling support for rays and transformed objects (which would likely involve making a new Mobject descended from Sphere to keep track of rotations and scaling)
    * Polishing the current version of ManimRT (e.g., the white border around the camera's image plane)
    * Planning and creating an animation to demonstrate ray-object intersections 
    * Moving on to show lighting calculations
* Create documentation so that support can be added for different types of objects, rather than just spheres
* Elicit requirements for lighting calculations (shadows, ambient, diffuse, and specular)
* _Generate spheres that intersect the ray at different points (2 intersection points + 1 intersection + no intersection)_
* _Add docstrings to created classes and their methods_
* _Add option to initialize camera grid with x value and aspect ratio_