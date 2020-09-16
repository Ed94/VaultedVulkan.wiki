# Guide 2: Vulkan Application Handshake

Goes over setting up our skeleton for a rendering backend with Vulkan using a class we'll make called `VKGPU`. We'll setup a VKGPU to begin communication with the graphics api by creating an application instance, and starting to find out information about whats available on the machine graphics wise. Vulkan layers, and debug for vulkan will also be explained and setup.

## Our Implementation Canvas: Renderer Hpp/Cpp and the VKGPU

In your UserSpace, create two new files: Renderer.hpp, and Renderer.cpp. We'll be setting up our skeleton for the bulk of the code the rest of the guides will use.
![gif](https://i.imgur.com/UF0km45.gif)

Add the Utils and VT header to the top of Renderer.hpp
```cpp
#pragma once

// Utils
#include "Utils.hpp"

// VT
#include "VaultedThermals.hpp"
```### 