A key component of illustrating ray-tracing concepts is the ability to depict a camera. 

How this camera is depicted can vary. One example of how a camera might be depicted can be seen in Figure 1, which shows the default scene that is generated at run-time by Blender, a 3D modelling program (insert reference to something here?).

![image](https://github.com/62firelight/manimRT-490/assets/54054879/bdd88489-7f2b-424f-8ead-4afff2c32feb)

_Figure 1: The default scene in Blender 4.0 that consists of a camera, light source and cube (looking clockwise from the left side)._

There are 4 parts to this Blender camera -- the projection point, the frustum, the image plane, and an arrow. This version of a camera is fairly simple and can be recreated fairly easily in Manim using its built-in objects (reference?). Figure 2 shows a breakdown of the camera. Note that the arrow from the Blender camera has been omitted for the sake of simplicity, and may be added later in the future.

![CameraV2](https://github.com/62firelight/manimRT-490/assets/54054879/f14aa725-d5f0-4ecf-9040-0078dea993e6)

_Figure 2: A simple camera broken down into its 3 components, along with a corresponding Manim object that could be used to represent the component in parentheses._

[Camera.py](https://github.com/62firelight/manimRT-490/blob/main/manim_rt/Camera.py) has a function, **drawCamera** that takes in two optional parameters -- a list representing the coordinates of the projection point and a boolean value dictating whether a number plane will be used for the image plane. These parameters default to [0, 0, 5] and True, respectively. The location of the resulting camera ultimately depends on the coordinates of the projection point, as the two other components will be created based on those coordinates. If the number plane is not used, then a rectangle will be used rather than an image plane grid (similar to the Blender example in Figure 1).

![CustomCameraTest](https://github.com/62firelight/manimRT-dev-blog/assets/54054879/7985c46a-dff3-4104-9b6d-16de21b714ec)

_Figure 3: An animation produced using the default parameters of the drawCamera function that shows three rays shooting out from the projection point into the center of the camera's first three grid cells (i.e., pixels)._

The drawCamera function returns a [Group](https://docs.manim.community/en/stable/reference/manim.mobject.mobject.Group.html) of Manim objects that consists of the three components discussed in Figure 2. This group of Manim objects can be easily translated and rotated using the relevant Manim functions.
