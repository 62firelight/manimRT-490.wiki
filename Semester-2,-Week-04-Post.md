# What's New

* Renamed the `distance` parameter to `length` in the Ray3D Mobject (and all scenes that refer to `distance`)
* Fixed typos in Ray3D's `get_equation` method
* Tested the distribution of ManimRT by "releasing" it on TestPyPI 

# Testing ManimRT on TestPyPI

I have tested the release of ManimRT as a package (albeit it was painful).  

You can find (and install) the ManimRT package on TestPyPI here -- https://test.pypi.org/project/manim-rt/ 

Make sure to uninstall ManimRT after using it, as this version will most likely be replaced later.

As part of "releasing" this package, I added some lines to the `__init__.py` file so that it imported everything from the classes (e.g., `RTSphere`, `Ray3D`, `RTCamera`) in the same directory. This addition ensured that I wouldn't have to add unnecessary notation when using ManimRT (e.g. `RTSphere.RTSphere` to refer to an RTSphere).

# Questions

1. Any experience using Sphinx and/or Furo (the same tools used to generate the documentation for Manim)? 
2. What would be the preferred format for ManimRT's documentation? Is the GitHub Wiki enough? Or should it look like the existing Manim documentation?

# What's Next