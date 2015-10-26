You can use the glbinding library in any way your operating system supports, but we suggest using the build system of glbinding for a smooth integration: [CMake](https://cmake.org/)

## Using CMake

glbinding provides a find script that should be installed into your system or at least findable by CMake. In your CMakeLists.txt, add a line to find the glbinding project.
```
find_package(glbinding QUIET) # if you want to check for existance
find_package(glbinding REQUIRED) # if it is really required in your project
```
Optionally, check for existance of glbinding.
```
if (GLBINDING_FOUND)
    # Not found
endif ()
```
Then, set up the include directory/directories of glbinding (currently the same, but as it may change, we suggest using the second approach right away).
```
include_directories(${GLBINDING_INCLUDE_DIR}) # either this
include_directories(${GLBINDING_INCLUDE_DIRS}) # or preferably this
```
Last, link glbinding to your own library or executable.
```
target_link_libraries(${target} ${GLBINDING_LIBRARY}) # either this
target_link_libraries(${target} ${GLBINDING_LIBRARIES}) # or preferably this
target_link_libraries(${target} ${GLBINDING_LIBRARY_RELEASE}) # if you want to use the release build
target_link_libraries(${target} ${GLBINDING_LIBRARY_DEBUG}) # if you want to use the debug build
```
## General usage