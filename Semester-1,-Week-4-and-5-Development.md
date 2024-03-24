A key component of illustrating ray-tracing concepts is the ability to depict a camera. 

How this camera is depicted can vary. One example of how a camera might be depicted can be seen in Figure 1, which shows the default scene that is generated at run-time by Blender, a 3D modelling program (insert reference to something here?).

![image](https://github.com/62firelight/manimRT-490/assets/54054879/bdd88489-7f2b-424f-8ead-4afff2c32feb)

_Figure 1: The default scene in Blender 4.0 that is comprised of a camera, light source and cube (looking clockwise from the left side of the image)._

There are 4 parts to this Blender camera -- the projection point, the frustum, the image plane, and an arrow. This version of a camera is fairly simple and can be recreated fairly easily in Manim using its built-in objects (reference?). Figure 2 shows a breakdown of the camera. Note that the arrow from the Blender camera has been omitted for the sake of simplicity, and may be added later in the future.

![CameraV2](https://github.com/62firelight/manimRT-490/assets/54054879/f14aa725-d5f0-4ecf-9040-0078dea993e6)

_Figure 2: A simple camera broken down into its 3 components, along with the relevant Manim object in parentheses._



![CustomCameraTest](https://github.com/62firelight/manimRT-dev-blog/assets/54054879/7985c46a-dff3-4104-9b6d-16de21b714ec)
