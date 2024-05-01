Storing stuff here for future reference

## What's New

### Finished Features

### Resolved Issues

#### Strange Layering Issue with Animations

Original: https://github.com/62firelight/manimRT-490/wiki/Semester-1,-Week-8-Development#strange-layering-issue-with-animations

I found this [Reddit thread](https://www.reddit.com/r/manim/comments/tsx6ks/objects_jumping_in_front_of_each_other_in_3d_scene/) that ran into a similar issue. Apparently inserting an animation to make the camera move over time will cause intersecting objects to display correctly. The rate at which the camera moves can be set to 0 so the camera doesn't move, but any intersecting objects will have their intersections shown properly. Here is a revised animation with that fix in place:

https://github.com/62firelight/manimRT-490/assets/54054879/1ab9b81f-6ef4-4681-9bc4-dfed71e38e58

In the thread I linked, one of the commenters says that they still have no idea why this fix works after trudging through the source code for hours, which is a bit concerning... but at least it works.

