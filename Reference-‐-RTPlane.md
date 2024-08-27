<!-- markdownlint-disable -->

<a href="..\..\blob\main\manim_rt\RTPlane.py#L0"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

# <kbd>module</kbd> `RTPlane`

---

<a href="..\..\blob\main\manim_rt\RTPlane.py#L7"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `RTPlane`
A plane with transformations that are applied and tracked. 



**Args:**
 
 - <b>`translation`</b>:  The translation transformation to apply to the plane. 
 - <b>`x_scale`</b>:  The scale of the plane along the X axis. 
 - <b>`y_scale`</b>:  The scale of the plane along the Y axis. 
 - <b>`z_scale`</b>:  The scale of the plane along the Z axis. 
 - <b>`x_rotation`</b>:  The rotation of the plane along the X axis. 
 - <b>`y_rotation`</b>:  The rotation of the plane along the Y axis. 
 - <b>`z_rotation`</b>:  The rotation of the plane along the Z axis. 
 - <b>`refractive_index`</b>:  The refractive index of the plane. 
 - <b>`color`</b>:  The color of the plane. 
 - <b>`opacity`</b>:  The opacity of the plane. 

<a href="..\..\blob\main\manim_rt\RTPlane.py#L22"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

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
)
```










---

<a href="..\..\blob\main\manim_rt\RTPlane.py#L99"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `get_intersection`

```python
get_intersection(ray: Ray3D)
```

Calculates the intersection point(s) between this plane and a given ray. 



**Args:**
 
 - <b>`ray`</b>:  A Ray3D Mobject to calculate intersection point(s) with. 



**Returns:**
 An array containing the intersection point(s) with the given ray.  The array is empty if there are no intersection points. 




---

_This file was automatically generated via [lazydocs](https://github.com/ml-tooling/lazydocs)._
