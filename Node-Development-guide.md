## Intro

This document is meant to guide developers and interested to write nodes for Sverchok Redux. A node in the system works on atomic parts of the data tree without direct awareness of the data tree, the node or access to the active layout.

The system creates, parses and executes the node on the leafs of the data tree managing complexity in a uniform way while keeping the code for the node simple and focused on their logic.

Also important to note is that redux relies heavily on numpy.

## Examples

The best way to learn is by example, the best way to actually test things is using the Script node. For some examples see [ScriptNode Cookbook](https://github.com/Sverchok/Sverchok/wiki/ScriptNode-RX-cookbook)

### 1 A topology creator

The first example is a mesh topology creator for a line, take a group of vertices and generate the mesh edge topology.

```python

@node_func(bl_idname="SvRxGeneratorTopology", multi_label="Topology", id=0)
def line(verts: Vertices = Required) -> (Vertices, Edges, Faces):
    count = len(verts)
    edges = np.array([np.arange(0, count - 1), np.arange(1, count)]).T
    return verts, edges, None
```

So a line by line breakdown.
```python
@node_func(bl_idname="SvRxGeneratorTopology", multi_label="Topology", id=0)

```
The @node_func decorator creates take a function and based on the signature creates a corresponding class, registers the class, adds in to the menu and annotates the function object with easy to parse info different parts of the system.

Required arguments are ```bl_idname``` (or ```id``` for multi mode nodes). As optional arguments one can set an explicit base class, providing overrides for the node class drawing functions among other things.


```python
def line(verts: Vertices = Required) -> (Vertices, Edges, Faces):
```  
The function definition line uses python function annotations to provide type information metadata to the system to describe both expected data type and which sockets to use.
For arguments the syntax is ```(name : Type = default)``` followed by ```->``` and a either a single return type like ```-> Float``` or a tuple ```(Vertices, Edges, Faces)```. By default the socket will take name of the type but if another name is needed the syntax is ```Vertices("Normals")``` and then ```Normals``` becomes the socket name.

The function body is standard python using the numpy library. Count the vertices, create an ```np.array``` as giving the edges index. (If count == 4 -> ```[[0, 1],[1, 2], [2, 3]]```). It also return the incoming vertices and uses ```None``` for an empty value for faces, this part is to keep an consistent function signature with other topology generators.
```python
    count = len(verts)
    edges = np.array([np.arange(0, count - 1), np.arange(1, count)]).T
    return verts, edges, None
```

### 2 A geometry generator

Creating geometry is almost always the first node people write, the following pattern below can reused for many things.

```python
@node_func(bl_idname="SvRxNodeCircle", label="Circle")
@generator
def circle_(nr_verts: Int = 24,
            radius: Float = 1.0
            ) -> ([Vertices],
                  [Edges],
                  [Faces]):
    return circle(radius, 0, nr_verts)
```

Here we have generator function circle using a function called circle that returns vertices, edges and faces. Since incoming data are ```np.array``` which is the atomic type of the system we provide an easy way to work is individual numbers. Example ```circle([32], [1.0, 3.0, 5.0])```, should produce three circles the ```@generator``` decorator takes care of this and and executes the function three times collecting the results. However this has consequences for the function signature which is:
```python
 ([Vertices], [Edges], [Faces])
 ```
Where the list wrapping describes that the output will be a list of ```Vertices``` and not just a single ```np.array``` of Vertices, and so on for the other types. The ```@generator``` is appropriate when the level of complexity goes up.

### Some notes

1. Never modify function arguments, make a copy as needed.
2. Use ```numpy``` instead of ```math```, specifically make it clear by using the convention ```import numpy as np```
3. Avoid, as far as possible, ```bpy``` and associated functions/operators.

### Helper functions

*In progress*


## Type system and data types

Note that the socket class isn't needed when writing nodes, rely on the type system and let it manage the socket types classes for you.

Type | Socket class | data description
--------|-----------|----
Number  |  SvRxFloatSocket | Generic number, either float or int
Int  |  SvRxIntSocket | np.int shape = (N,)
Float  |  SvRxFloatSocket | np.float64 shape = (N,)
Color  |  SvRxColorSocket | np.float64 shape=(N, 4) RGBA
Vector  |  SvRxVectorSocket | np.float64 shape=(N,4), used for when you want a vector input in the socket.
Vertices  |  SvRxVertexSocket | np.float64 shape=(N,4)
Edges  |  SvRxTopoSocket | np.uint, shape = (N, 2)
Faces  |  SvRxTopoSocket | SFaces class
TopoData  |  SvRxTopoSocket | Generic topological data, accepts both edges or faces.
SMesh  |  SvRxMeshSocket | SMesh a custom SvRx Mesh class under development
BMesh | SvRxMeshSocket | Bmesh blender messh module
Object  |  SvRxObjectSocket | Blender object reference
Matrix  |  SvRxMatrixSocket | np 4x4 Matrix
Anytype  |  SvRxAnySocket | Generic type
String  |  SvRxStringSocket | str

Apart from sockets node functions can specify the following data types corresponding to blender properties. These will by default be drawn in the node using the ```draw_buttons```, for specialized drawing, it is possible to either override the class or the provide just a ```draw_buttons``` function.

Type | Property | value
--------|-----------|----
IntP | IntProperty | int
FloatP | FloatProperty | float
VectorP | FloatVectorProperty | [float]
StringP | StringProperty | str
EnumP | EnumProperty | str in {enum values}
BoolP | BoolProperty | int in {0, 1}

## Advanced nodes

Some nodes are slightly more advanced than others.

### Multi mode nodes

Nodes that have separate modes that are logically group together.

Multi mode nodes are declared as follows:
The first node, which becomes the default, needs to set a ```multi_label``` and ```id```. The following calls to ```@node_func``` will need to set ```id``` and they will be automaticlly added as modes in a dropdown menu. There are no limits about matching function signatures or such things, the nodes will change when you change mode following the new function signature.

Any properties used by the multi mode node or class overrides have to be declared in the first node.

```python
@node_func(bl_idname='SvRxNodeBmeshGenerate', multi_label="Bmesh Gen", id=0)
def create_monkey() -> BMesh:
    bm = bmesh.new()
    bmesh.ops.create_monkey(bm)
    return bm


@node_func(id=2)
@generator
def create_cube(size: Float = 1.0) -> [BMesh]:
    bm = bmesh.new()
    bmesh.ops.create_cube(bm, size=size)
    return bm
```

### Stateful nodes

These are nodes that can store information and implement to special calls. Even though I think this won't change that much for now just look at [Mesh out](https://github.com/Sverchok/Sverchok/blob/master/nodes/output/mesh_out.py)
