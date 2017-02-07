### Icosphere

```python

import bmesh
from svrx.util.geom import vectorize
from svrx.util.mesh import rxdata_from_bm

@vectorize
def make_icosphere(subdiv, diam):
    bm = bmesh.new()
    bmesh.ops.create_icosphere(bm, subdivisions=subdiv, diameter=diam, calc_uvs=False)
    return rxdata_from_bm(bm)

@node_script
def sn_icosphere(subdiv: Int = 2, diam: Float = 1.0) -> ([Vertices], [Edges], [Faces]):
    return list(make_icosphere(min(subdiv, 5), diam))  
```

### Torus

** version 1 **

```python



from math import radians

import bmesh
from mathutils import Matrix

from svrx.util.geom import vectorize
from svrx.util.mesh import rxdata_from_bm

@vectorize
def make_torus(maj_segs, min_segs, maj_rad, min_rad, abso_maj_rad, abso_min_rad):
    space = Matrix()
    matrix_rotate = Matrix.Rotation(radians(90.0), 3, 'Y')
    axis = (0,0,1)
    dvec = cent = (0,0,0)
    angle = radians(360)
    
    bm = bmesh.new()
    bmesh.ops.create_circle(bm, cap_ends=False, diameter=min_rad*2, segments=min_segs)
    bmesh.ops.rotate(bm, cent=cent, matrix=matrix_rotate, verts=bm.verts[:], space=space)
    bmesh.ops.translate(bm, vec=(0,maj_rad,0), space=space, verts=bm.verts[:])
    bmesh.ops.spin(
        bm, geom=bm.verts[:]+bm.edges[:],
        cent=cent, axis=axis, dvec=dvec, angle=angle, 
        space=space, steps=maj_segs, use_duplicate=0
    )
    bmesh.ops.remove_doubles(bm, verts=bm.verts[:], dist=0.0001)
    
    return rxdata_from_bm(bm)

@node_script
def sn_make_torus(
    maj_segs: Int = 10,
    min_segs: Int = 6,
    maj_rad: Float = 1.0,
    min_rad: Float = 0.2,
    abso_maj_rad: Float = 0.8,
    abso_min_rad: Float = 0.2) ->  ([Vertices], [Edges], [Faces]):
    return list(make_torus(maj_segs, min_segs, maj_rad, min_rad, abso_maj_rad, abso_min_rad))  
```