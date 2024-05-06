## What's New

### Finished Features

* As a user, I want to...
    * add an arc representing an angle between two vectors so I can demonstrate that lighting is dependent on angles between certain vectors
    * _create a Manim mobject representing a human eye so I can introduce ray-tracing by comparing it with how humans perceive light_ (need permission to complete)

Some progress has also been done on computing a refracted ray, but it is not in a state that I'm satisfied with yet.

### Resolved Issue - Strange Layering Issue with Animations

Original: https://github.com/62firelight/manimRT-490/wiki/Semester-1,-Week-08-Development#strange-layering-issue-with-animations

I found this [Reddit thread](https://www.reddit.com/r/manim/comments/tsx6ks/objects_jumping_in_front_of_each_other_in_3d_scene/) that ran into a similar issue. Apparently inserting an animation to make the camera move over time will cause intersecting objects to display correctly. The rate at which the camera moves can be set to 0 so the camera doesn't move, but any intersecting objects will have their intersections shown properly. Here is a revised animation with that fix in place:

https://github.com/62firelight/manimRT-490/assets/54054879/1ab9b81f-6ef4-4681-9bc4-dfed71e38e58

In the thread I linked, one of the commenters said that they still have no idea why this fix works after trudging through the source code for hours, which is a bit concerning... but at least it works.

## Feature Showcase

## Angle Between Vectors

Below is a zoomed in version of the image from last week, but with angles between some of the vectors (n and l, r and v).

![RTPointLightSourceTest_ManimCE_v0 18 0](https://github.com/62firelight/manimRT-490/assets/54054879/5a5954f0-76b9-453f-a7e9-9af3738dc053)

### Eye Image Test

I used an image mobject of an eyeball for this implementation, but I still have not gotten permission to use this.

https://github.com/62firelight/manimRT-490/assets/54054879/5e5b2e4f-a5c6-46d6-9d51-f09bcb7cf271

## Questions

1. Do I have permission to use the eyeball image in ManimRT?

## What's Next

### To-Do List

From highest to lowest priority:

* Develop full animation video for illustrating ray-object intersections
* Check TODO comments in code and potentially make changes based on those
* Start on interim report/presentation
* Elicit requirements for either lighting (this sprint) or reflections and refractions (next sprint)
* Feature - As a developer I want to add a new object (other than spheres) that rays can intersect so that I can teach ray-tracing for different objects in my scene
* Add docstrings to created classes and their methods
* Add option to initialize camera grid with x value and aspect ratio
* Generate spheres that intersect the ray at different points (2 intersection points + 1 intersection + no intersection)

