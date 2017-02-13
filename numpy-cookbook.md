As we build a system with numpy it helps to document `np` tricks/patterns in one place.

### repitition

[**repeat 🔗  **](https://docs.scipy.org/doc/numpy/reference/generated/numpy.repeat.html)
```
a = np.array([0, 1, 2])
np.repeat(a, 2)
>>> [0, 0, 1, 1, 2, 2]
```
[**tile** 🔗 ](https://docs.scipy.org/doc/numpy/reference/generated/numpy.tile.html)
```
a = np.array([0, 1, 2])
np.tile(a, 2)
>>> [0, 1, 2, 0, 1, 2]
```

