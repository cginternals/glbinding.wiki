# Examples

## cubescape

*cubescape* uses a heightmap and cubes/cuboids in combination with instanced drawing to render a tiny landscape. For the input textures, raw texture files are used (created with [glraw](https://github.com/hpicgs/glraw)). The number of cubes per side can be decreased and increased at runtime, thus providing an OpenGL rendering test, that can be arbitrarily scaled for, e.g., performance stress tests.

|  |  |
| ------------ | ------------ |
|  16² cubes (default) | 8² cubes |
| [[examples/cubescape-16.png|alt=cubescape-16]] | [[examples/cubescape-8.png|alt=cubescape-8]] |
|  64² cubes (default) | 2048² cubes |
| [[examples/cubescape-64.png|alt=cubescape-64]] | [[examples/cubescape-2048.png|alt=cubescape-2048]] |

## qt-cubescape

*qt-cubescape* creates a ```QMainWindow``` that embeds a ```QWindow``` with an ```QOpenGLContext``` and shows a cubescape, using *glbinding* and the exact rendering code of the *cubescape* example. Furthermore, it allows for toggling full screen and swap interval modes.

[[examples/qt-cubescape.png|alt=qt-cubescape]]

## compare

The comparison example shows that there is no significant overhead involved in using *glbinding* over GLEW.
It compares the execution times of identical rendering code, dispatched once with *glbinding* and once with GLEW. 

Various outputs of compare on different systems: 

#### Windows 8.1, GTX 680

Intel(R) Xeon(R) CPU W3530 @ 2.8GHz, 12GB RAM, compare.exe (release, x64):
```
test: initialize bindings ...
      glbinding : 5001.3 us
      glew      : 6941.4 us

OpenGL Version:  4.4
OpenGL Vendor:   NVIDIA Corporation
OpenGL Renderer: GeForce GTX 680/PCIe/SSE2

prep: warm-up ...
      glew
      glbinding

test: average call times for 8192 x 24 calls ...
      glew      : 14.5 us
      glbinding : 14.1 us

test: again, now with error checking ...
      glew      : 15.8 us
      glbinding : 15.6 us

glbinding/glew decrease:                -2.75862%
glbinding/glew decrease (error checks): -1.26582%

finalizing ...
Press any key to continue . . .
```

## callbacks

ToDo

## functions

ToDo

## meta

ToDo