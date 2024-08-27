<!-- markdownlint-disable -->

<a href="..\blob\main\manim_rt\RTSphere.py#L0"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

# <kbd>module</kbd> `RTSphere`






---

<a href="..\blob\main\manim_rt\RTSphere.py#L10"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `RTSphere`
A sphere with transformations that are applied and tracked. 



**Args:**
 
 - <b>`translation`</b>:  The translation transformation to apply to the sphere. 
 - <b>`x_scale`</b>:  The scale of the sphere along the X axis. 
 - <b>`y_scale`</b>:  The scale of the sphere along the Y axis. 
 - <b>`z_scale`</b>:  The scale of the sphere along the Z axis. 
 - <b>`x_rotation`</b>:  The rotation of the sphere along the X axis. 
 - <b>`y_rotation`</b>:  The rotation of the sphere along the Y axis. 
 - <b>`z_rotation`</b>:  The rotation of the sphere along the Z axis. 
 - <b>`refractive_index`</b>:  The refractive index of the sphere. 
 - <b>`color`</b>:  The color of the sphere. 
 - <b>`opacity`</b>:  The opacity of the sphere. 

<a href="..\blob\main\manim_rt\RTSphere.py#L25"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `__init__`

```python
__init__(
    translation: Sequence[float] = [0, 0, 0],
    x_scale: float = 1,
    y_scale: float = 1,
    z_scale: float = 1,
    x_rotation: float = 0,
    y_rotation: float = 0,
    z_rotation: float = 0,
    refractive_index: float = 1,
    color=ManimColor('#FFFFFF'),
    opacity=1,
    **kwargs
) → None
```







---

<a href="..\blob\main\manim_rt\RTSphere.py#L150"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `generate_sphere`

```python
generate_sphere(
    ray: Ray3D,
    distance_along_ray: float = 1,
    x_scale: float = 1,
    y_scale: float = 1,
    z_scale: float = 1,
    x_rotation: float = 0,
    y_rotation: float = 0,
    z_rotation: float = 0,
    refractive_index: float = 1,
    color: Union[ManimColor, int, str, Tuple[int, int, int], Tuple[float, float, float], Tuple[int, int, int, int], Tuple[float, float, float, float], ndarray[Any, dtype[int64]], ndarray[Any, dtype[float64]]] = ManimColor('#FFFFFF'),
    opacity: float = 1
)
```

Generates a sphere along a given ray.  Useful for guaranteeing an intersection point with a ray. 



**Args:**
 
 - <b>`ray`</b>:  A Ray3D Mobject to use for generating a sphere. 
 - <b>`distance_along_ray`</b>:  The distance along the ray at which a sphere will be generated. 
 - <b>`translation`</b>:  The translation transformation to apply to the sphere. 
 - <b>`x_scale`</b>:  The scale of the sphere along the X axis. 
 - <b>`y_scale`</b>:  The scale of the sphere along the Y axis. 
 - <b>`z_scale`</b>:  The scale of the sphere along the Z axis. 
 - <b>`x_rotation`</b>:  The rotation of the sphere along the X axis. 
 - <b>`y_rotation`</b>:  The rotation of the sphere along the Y axis. 
 - <b>`z_rotation`</b>:  The rotation of the sphere along the Z axis. 
 - <b>`refractive_index`</b>:  The refractive index of the sphere. 
 - <b>`color`</b>:  The color of the sphere. 
 - <b>`opacity`</b>:  The opacity of the sphere. 

---

<a href="..\blob\main\manim_rt\RTSphere.py#L102"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `get_intersection`

```python
get_intersection(ray: Ray3D)
```

Calculates the intersection point(s) between this sphere and a given ray. 



**Args:**
 
 - <b>`ray`</b>:  A Ray3D Mobject to calculate intersection point(s) with. 



**Returns:**
 An array containing the intersection point(s) with the given ray.  The array is empty if there are no intersection points. 




---

_This file was automatically generated via [lazydocs](https://github.com/ml-tooling/lazydocs)._
