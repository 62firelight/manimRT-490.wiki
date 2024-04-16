## Done

* As a user...
   * I want to create a camera with a projection point connected to an image plane
   * I want to shoot rays out of each part of a camera's image plane
   * I want to create a sphere in the scene centered at the origin
   * I want to detect whether a ray hits a sphere in the scene
   * I want to calculate where the ray hits a sphere and get the intersection coordinates
   * I want to apply a linear transformation to the ray (inverse of an object's transformation) 
       * **NOTE: Only translations are supported at the moment. A bit more effort would be needed to support rotations and scaling, as Manim does not 
       seem to keep track of any rotation or scaling changes by default.**
   * I want to calculate where the transformed ray hits the sphere
   * I want to apply the transformation to the calculated hit point between a ray and a transformed sphere
   * I want to find a sphere's normal when calculating a ray's hit point
   * I want to apply a transformation to the hit point's normal on a sphere to find the actual normal
   * I want to show the LaTeX equation for a ray as text
   * I want to create a ray that can start and end anywhere in the scene

## Feature Showcase

```python
class CameraTest(ThreeDScene):
    def construct(self):
        self.set_camera_orientation(phi=-45*DEGREES)
        camera = RTCamera([0, 0, 4], focal_length=5)
        red_ray = camera.draw_ray(8, 5, color=RED)
        self.add(camera, red_ray)
```

## To-Do List