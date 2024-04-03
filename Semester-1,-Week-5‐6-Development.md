## Showcase

![RayObjectIntersectionsPoC_ManimCE_v0 18 0](https://github.com/62firelight/manimRT-490/assets/54054879/03845ec9-8c23-4b89-bfa4-19e6348ca76b)

_Figure 1: A proof-of-concept image (source code [here](https://github.com/62firelight/manimRT-490/blob/main/RayObjectIntersectionsPoC.py)) produced using the [Camera](https://github.com/62firelight/manimRT-490/blob/main/manim_rt/Camera.py), [Ray](https://github.com/62firelight/manimRT-490/blob/main/manim_rt/Ray.py), [FreeRay](https://github.com/62firelight/manimRT-490/blob/main/manim_rt/FreeRay.py), and [Helper](https://github.com/62firelight/manimRT-490/blob/main/manim_rt/Helper.py) source files._

_The red ray is created using `camera_obj.draw_ray(9, 5, 2, RED)` and shoots through the center of (9, 5) on the camera's image plane._

_The green ray is created by initializing a `FreeRay` object with a starting point of `[0, 0, 6]`, direction of `[1, 0, 0]`, and distance of `1.5` units._

_The blue ray uses the same method call as the red ray and shoots through (15, 2)._


