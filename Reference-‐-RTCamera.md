<!-- markdownlint-disable -->

<a href="..\manim_rt\RTCamera.py#L0"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

# <kbd>module</kbd> `RTCamera`

---

<a href="..\manim_rt\RTCamera.py#L11"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `RTCamera`
A virtual camera that represents the observer of a scene. 



**Args:**
 
 - <b>`projection_point_coords`</b>:  The 3D coordinates of the projection point. 
 - <b>`image_width`</b>:  The grid width of the camera's 2D image plane. 
 - <b>`image_height`</b>:  The grid height of the camera's 2D image plane. 
 - <b>`total_width`</b>:  The width of the camera's 2D image plane. 
 - <b>`total_height`</b>:  The height of the camera's 2D image plane. 
 - <b>`focal_length`</b>:  The distance from the projection point to the image plane. 

<a href="..\manim_rt\RTCamera.py#L22"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `RTCamera.__init__`

```python
__init__(
    projection_point_coords: list = array([0., 0., 0.]),
    image_width: int = 16,
    image_height: int = 9,
    total_width: int = 1,
    total_height: int = 1,
    focal_length: int = 1,
    **kwargs: dict[str, typing.Any]
)
```


---

<a href="..\manim_rt\RTCamera.py#L276"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `RTCamera.colour_pixel`

```python
colour_pixel(
    x: float,
    y: float,
    color: Union[manim.utils.color.core.ManimColor, int, str, Tuple[int, int, int], Tuple[float, float, float], Tuple[int, int, int, int], Tuple[float, float, float, float], numpy.ndarray[Any, numpy.dtype[numpy.int64]], numpy.ndarray[Any, numpy.dtype[numpy.float64]]] = ManimColor('#58C4DD')
)
```

Creates a colored Square Mobject at the pixel specified by (x, y). 



**Args:**
 
 - <b>`x`</b>:  The x coordinate of the pixel. 
 - <b>`y`</b>:  The y coordinate of the pixel. 
 - <b>`color`</b>:  The color of the Square Mobject at the specified pixel. 



**Returns:**
 A Square Mobject at the pixel specified by (x, y). 

---

<a href="..\manim_rt\RTCamera.py#L237"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `RTCamera.draw_ray`

```python
draw_ray(
    x: float,
    y: float,
    length: float = 1,
    thickness: float = 0.02,
    color: Union[manim.utils.color.core.ManimColor, int, str, Tuple[int, int, int], Tuple[float, float, float], Tuple[int, int, int, int], Tuple[float, float, float, float], numpy.ndarray[Any, numpy.dtype[numpy.int64]], numpy.ndarray[Any, numpy.dtype[numpy.float64]]] = ManimColor('#58C4DD')
)
```

Creates a ray that goes through the centre of the pixel specified by (x, y). 



**Args:**
 
 - <b>`x`</b>:  The x coordinate of the pixel that the ray goes through. 
 - <b>`y`</b>:  The y coordinate of the pixel that the ray goes through. 
 - <b>`length`</b>:  The length of the ray. 
 - <b>`thickness`</b>:  The thickness of the ray. 
 - <b>`color`</b>:  The color of the ray. 



**Returns:**
 A Ray3D Mobject that goes through the centre of the pixel specified by (x, y). 




---

_This file was automatically generated via [lazydocs](https://github.com/ml-tooling/lazydocs)._
