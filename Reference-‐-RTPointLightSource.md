<!-- markdownlint-disable -->

<a href="..\..\blob\main\manim_rt\RTPointLightSource.py#L0"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

# <kbd>module</kbd> `RTPointLightSource`

---

<a href="..\..\blob\main\manim_rt\RTPointLightSource.py#L7"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `RTPointLightSource`
A sphere that represents a light source within a scene. 



**Args:**
 
 - <b>`center`</b>:  The location of the light source's centre. 
 - <b>`intensity`</b>:  The intensity of the light source. 
 - <b>`color`</b>:  The color of the light source. By default, this is set to yellow. 
 - <b>`radius`</b>:  The radius of the light source. 

<a href="..\..\blob\main\manim_rt\RTPointLightSource.py#L16"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `__init__`

```python
__init__(
    center: Union[ndarray[Any, dtype[float64]], Tuple[float, float, float]] = array([0., 0., 0.]),
    intensity: float = 1,
    color: ManimColor = ManimColor('#FFFF00'),
    radius: float = 1,
    **kwargs
) → None
```








---

<a href="..\..\blob\main\manim_rt\RTPointLightSource.py#L40"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `get_illumination_at`

```python
get_illumination_at(point: ndarray | tuple[float]) → float
```








---

_This file was automatically generated via [lazydocs](https://github.com/ml-tooling/lazydocs)._
