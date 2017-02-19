As we build a system with numpy it helps to document `np` tricks/patterns in one place.

### repetition

[**repeat 🔗**](https://docs.scipy.org/doc/numpy/reference/generated/numpy.repeat.html)
```
a = np.array([0, 1, 2])
np.repeat(a, 2)
>>> [0, 0, 1, 1, 2, 2]
```
[**tile 🔗** ](https://docs.scipy.org/doc/numpy/reference/generated/numpy.tile.html)
```
a = np.array([0, 1, 2])
np.tile(a, 2)
>>> [0, 1, 2, 0, 1, 2]
```

### remapping a range

```python
current_range = [-10.0, 3.0]   # [np.min(some_1d_array), np.min(some_1d_array)]
new_range = [0.0, 1.0]
out = np.interp(some_1d_array, current_range, new_range)
```
