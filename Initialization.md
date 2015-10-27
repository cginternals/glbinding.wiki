To use glbinding, it has to be initialized on the target OpenGL context first. The target OpenGL context is the context you want to use glbinding with. This function has to be called once while the target OpenGL context is currently active (using OpenGL language: is *current*). This is required to prepare the internals for the connection to the OpenGL library.

## Basic Usage

In the most simple case, you call ```glbinding::Binding::initialize``` once. This example is valid for applications that uses one context in one thread.
```cpp
#include <glbinding/gl/gl.h>
#include <glbinding/Binding.h>

using namespace gl;

int main()
{
  // create context, e.g. using GLFW, Qt, SDL, GLUT, ...

  glbinding::Binding::initialize();

  glBegin(GL_TRIANGLES);
  // ...
  glEnd();
}
```

## Multi-threaded OpenGL Context usage

If you want to use one OpenGL context in multiple threads, you have to call the initialize method once per thread. This is required because the *current* status of an OpenGL context is dependend on the current thread, i.e., you can have different contexts *current* in different threads. In order to allow for this, glbinding has to differentiate between registered OpenGL contexts per thread.

Beware of using one OpenGL context in multiple threads concurrently! Most likely, it won't result in a meaningful sequence of OpenGL calls. If you really want to use one OpenGL context in multiple threads, be sure to treat semantic groups of OpenGL calls as critical sections.

## Multiple OpenGL Contexts usage

OpenGL allows for multiple contexts per program/process to be created and used. The one limitation is that only one context can be *current* at a given time. As each context can correspond to a different feature set of OpenGL and the drivers are free to assign their function pointers, glbinding **cannot** assume any equalities of requested function pointers. This means a user *must* tell glbinding of all contexts he wants to use and when the switches of *current* contexts occured.
Concluding, a user have to call the initialize method once per OpenGL context (when it is current) and has to update the current context if it has changed.

```cpp
#include <glbinding/gl/gl.h>
#include <glbinding/Binding.h>

using namespace gl;

int main()
{
  // create first context, e.g. using GLFW, Qt, SDL, GLUT, ...
  // make first context current
  glbinding::Binding::initialize();
  
  // create second context, e.g. using GLFW, Qt, SDL, GLUT, ...
  // make second context current
  glbinding::Binding::initialize();

  // make first context current again
  glbinding::Binding::useCurrentContext();

  // make second context current again
  glbinding::Binding::useCurrentContext();
}
```

## Multiple OpenGL Contexts in multiple Threads

The combination of multiple OpenGL contexts and multiple threads for OpenGL usage is supported by glbinding. You must tell glbinding which OpenGL context is used in which thread by calling the initialize method once the context is used first (```glbinding::Binding::initialize()```) and if you want to switch the *current* context for one thread, you have to update the current context, too (```glbinding::Binding::useCurrentContext()```). We strongly discourage the use of one context in multiple threads and we don't see real added value in using multiple contexts in one thread, so the main use case would be to use one OpenGL context per thread. This means you mainly have to register the context you want to use per thread once and leave it as is.

## Parameterize Binding::initialize()

The ```initialize()``` method actually has two concrete instantations, one with one optional parameter and one with three parameters to support fine-grained behavior manipulation of glbinding. The method with one parameter allows to defer the function pointer resolution until their first use, which results in a short initialization time but an unpredictable runtime behavior during actual OpenGL usage as the functions pointer gets resolved in time. An optimal usage of this parameter is to disable the immediate function pointer resolution and call the ```resolveAddress()``` method on each OpenGL function object in ```glbinding::Binding``` you intend to use.

```cpp
#include <glbinding/gl/gl.h>
#include <glbinding/Binding.h>

using namespace gl;

int main()
{
  // create context, e.g. using GLFW, Qt, SDL, GLUT, ...

  glbinding::Binding::initialize(false);

  glbinding::Binding::Begin.resolveAddress();
  glbinding::Binding::End.resolveAddress();

  glBegin(GL_TRIANGLES);
  // ...
  glEnd();
}
```

The method with three parameters enables you to register an OpenGL context without any impact on the internal glbinding state. You submit the OpenGL context ID (platform dependent, can be queried by calling ```glbinding::getCurrentContext()```), a boolean flag if the context should be registered current in glbinding and the boolean flag from the one-parameter version, if the functions should be resolved immediately.