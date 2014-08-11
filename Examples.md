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
It compares the function execution times of identical rendering code, dispatched once with *glbinding* and once with GLEW. The rendering would yield the following image, but viewport height is not set and swap buffers not called:

[[examples/compare-behind-the-scenes.png|alt=compare-behind-the-scenes]]

Various outputs of compare on different systems: 

##### Windows 8.1, NVIDIA Geforce GTX 680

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
```

##### Windows 8.1, AMD Radeon™ HD 8570M

Intel(R) Core(TM) i5-3337U CPU @ 1.8GHz, 6GB RAM, compare.exe (release, x64):
```
test: initialize bindings ...
      glbinding : 1001.8 us
      glew      : 7005.2 us

OpenGL Version:  4.4
OpenGL Vendor:   ATI Technologies Inc.
OpenGL Renderer: AMD Radeon (TM) HD 8500M/8700M

prep: warm-up ...
      glew
      glbinding

test: average call times for 8192 x 24 calls ...
      glew      : 159.1 us
      glbinding : 159.6 us

test: again, now with error checking ...
      glew      : 159.9 us
      glbinding : 161.3 us

glbinding/glew decrease:                0.314268%

glbinding/glew decrease (error checks): 0.875547%

finalizing ...
```

##### Windows 8.1, Intel HD Graphics 4000

Intel(R) Core(TM) i5-3337U CPU @ 1.8GHz, 6GB RAM, compare.exe (release, x64):
```
test: initialize bindings ...
      glbinding : 1003 us
      glew      : 3002 us

OpenGL Version:  4.0
OpenGL Vendor:   Intel
OpenGL Renderer: Intel(R) HD Graphics 4000

prep: warm-up ...
      glew
      glbinding

test: average call times for 8192 x 24 calls ...
      glew      : 55.8 us
      glbinding : 55.2 us

test: again, now with error checking ...
      glew      : 57.7 us
      glbinding : 58.3 us

glbinding/glew decrease:                -1.07527%

glbinding/glew decrease (error checks):  1.03986%

finalizing ...
```

## callbacks

*callbacks* uses ```After``` and ```ParametersAndReturnValue``` callbacks for logging every function call while drawing the *compare* scene. The output is:
```
OpenGL Version:  4.0
OpenGL Vendor:   Intel
OpenGL Renderer: Intel(R) HD Graphics 4000
OpenGL Revision: 27590 (gl.xml)

glViewport(0, 0, 320, 240)
glClear(GL_DEPTH_BUFFER_BIT | GL_COLOR_BUFFER_BIT)
glGenVertexArrays(1, 0000000140013B0C)
glGenBuffers(1, 0000000140013B08)
glCreateProgram() -> 1
glCreateShader(GL_VERTEX_SHADER) -> 2
glShaderSource(2, 1, 0000000140013020, 0000000000000000)
glCompileShader(2)
glCreateShader(GL_FRAGMENT_SHADER) -> 3
glShaderSource(3, 1, 0000000140013028, 0000000000000000)
glCompileShader(3)
glAttachShader(1, 2)
glAttachShader(1, 3)
glLinkProgram(1)
glBindBuffer(GL_ARRAY_BUFFER, 1)
glBufferData(GL_ARRAY_BUFFER, 32, 000000014000D478, GL_STATIC_DRAW)
glBindVertexArray(1)
glGetAttribLocation(1, "a_vertex") -> 0
glEnableVertexAttribArray(0)
glVertexAttribPointer(0, 2, GL_FLOAT, GL_FALSE, 0, 0000000000000000)
glUseProgram(1)
glDrawArrays(GL_TRIANGLE_STRIP, 0, 4)
glDeleteProgram(1)
glDeleteBuffers(1, 0000000140013B08)
glDeleteVertexArrays(1, 0000000140013B0C)
```

## functions


```
[-.- EXTENSIONS]

GL_3DFX_multisample

GL_3DFX_tbuffer
	(0x0000000000000000) glTbufferMask3DFX

...

GL_EXT_gpu_program_parameters (supported)
	(0x000000005FBB10D0) glProgramEnvParameters4fvEXT
	(0x000000005FBB1650) glProgramLocalParameters4fvEXT
...

GL_ARB_map_buffer_range (supported)
	(0x000000005FBA5010) glMapBufferRange
	(0x000000005FB93E10) glFlushMappedBufferRange

...

[4.3 EXTENSIONS]

GL_ARB_ES3_compatibility (supported)

GL_ARB_arrays_of_arrays (supported)

GL_ARB_clear_buffer_object (supported)
	(0x000000005FB869D0) glClearBufferData
	(0x000000005FB86A50) glClearBufferSubData

GL_ARB_compute_shader (supported)
	(0x000000005FB90B50) glDispatchCompute
	(0x000000005FB90C50) glDispatchComputeIndirect

GL_ARB_copy_image (supported)
	(0x000000005FB8D850) glCopyImageSubData

GL_ARB_debug_output (supported)
	(0x000000005FB8EBD0) glDebugMessageControlARB
	(0x000000005FB8E9D0) glDebugMessageCallbackARB
	(0x000000005FB8EDD0) glDebugMessageInsertARB
	(0x000000005FB98190) glGetDebugMessageLogARB

GL_ARB_explicit_uniform_location (supported)

GL_ARB_framebuffer_no_attachments (supported)
	(0x000000005FB98C90) glGetFramebufferParameteriv
	(0x000000005FB94B10) glFramebufferParameteri

GL_ARB_internalformat_query2 (supported)
	(0x000000005FB99590) glGetInternalformati64v

GL_ARB_invalidate_subdata (supported)
	(0x000000005FBA1F90) glInvalidateFramebuffer
	(0x000000005FBA2010) glInvalidateSubFramebuffer
	(0x000000005FBA2090) glInvalidateTexImage
	(0x000000005FBA1F10) glInvalidateBufferSubData
	...

GL_ARB_multi_draw_indirect (supported)
	(0x000000005FBA6F10) glMultiDrawElementsIndirect
	(0x000000005FBA6B90) glMultiDrawArraysIndirect

GL_ARB_program_interface_query (supported)
	(0x000000005FB9C010) glGetProgramInterfaceiv
	(0x000000005FB9C810) glGetProgramResourceName
	(0x000000005FB9C710) glGetProgramResourceLocation
	(0x000000005FB9C790) glGetProgramResourceLocationIndex
	...

GL_ARB_shader_image_size (supported)

GL_ARB_shader_storage_buffer_object (supported)
	(0x000000005FBB9E50) glShaderStorageBlockBinding

GL_ARB_stencil_texturing (supported)

GL_ARB_texture_buffer_range (supported)
	(0x000000005FBBA7D0) glTexBufferRange

GL_ARB_texture_storage_multisample (supported)
	(0x000000005FBC14D0) glTexStorage3DMultisample
	(0x000000005FBC1350) glTexStorage2DMultisample

GL_ARB_texture_view (supported)
	(0x000000005FBC24D0) glTextureView

GL_ARB_vertex_attrib_binding (supported)
	(0x000000005FBCF950) glVertexAttribIFormat
	(0x000000005FB853D0) glBindVertexBuffer
	(0x000000005FBD1C50) glVertexBindingDivisor
	(0x000000005FBCE250) glVertexAttribBinding
	...

GL_EXT_debug_label
	(0x000000005FB9AC10) glGetObjectLabelEXT
	(0x000000005FBA3690) glLabelObjectEXT

...

[EXTENSIONS NOT COVERED BY GLBINDING]

GL_EXTX_framebuffer_mixed_formats
GL_EXT_Cg_shader
GL_EXT_import_sync_object
GL_EXT_texture_compression_dxt1
GL_EXT_texture_edge_clamp
GL_EXT_texture_lod
GL_EXT_texture_storage
GL_EXT_transform_feedback2
GL_KTX_buffer_region
GL_NVX_nvenc_interop
GL_NV_ES1_1_compatibility
GL_NV_gpu_program4_1
GL_NV_gpu_program_fp64
GL_WIN_swap_hint
WGL_EXT_swap_control


[NON-EXTENSION OR NOT-COVERED-EXTENSION FUNCTIONS]

	(0x00007FFF57922BF0) glStencilMask
	(0x000000005FBCB050) glVertexAttrib1f
	(0x00007FFF57922C50) glDepthMask
	(0x000000005FBCF450) glVertexAttribI4sv
	...

[SUMMARY]

# Functions:     2003 of 2651 resolved (648 unresolved)
                 2032 assigned to extensions.

# Extensions:    294 of 501 supported (15 of which are unknown to glbinding)
  # -.- assoc.:  175 / 378
  # 3.0 assoc.:  21 / 23
  # 3.1 assoc.:  6 / 7
  # 3.2 assoc.:  10 / 10
  # 3.3 assoc.:  9 / 9
  # 4.0 assoc.:  13 / 13
  # 4.1 assoc.:  6 / 6
  # 4.2 assoc.:  12 / 12
  # 4.3 assoc.:  19 / 20
  # 4.4 assoc.:  8 / 8

OpenGL Version:  4.4
OpenGL Vendor:   NVIDIA Corporation
OpenGL Renderer: GeForce GTX 680/PCIe/SSE2
OpenGL Revision: 27590 (gl.xml)
```

## meta

ToDo


