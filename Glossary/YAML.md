---
type: definition
aliases: []
source: ""
description: ""
---
## What is YAML?
a data serialization language designed to be human readable and computationally powerful
- used for configuration files as a cleaner alternative to the traditional options (json/xml)
- focuses on the concept of *Keys: Values* with the difference being how it's presented
as opposed to brackets, quotations, or other explicit syntax, YAML relies on spacing indentation
supports two ways to refer to the file type
1. .yaml
2. .yml

## How the hell do i configure this thing
Ticket `#1`: build system
1. Which variables sets the build type, and what do you get if you leave it unset with a single-config generator??
	CMAKE_BUILD_TYPE. Left unset, CMake compiles the code with *no optimization flags (-O0) & debug symbols (-g)*
2. Whats the difference between single-config and multi-config generators? Which one is default on Linux, and which on macOS?
	Single-config setups use `CMAKE_BUILD_TYPE`, while multi-config ignore and select configurations during the build step, both are single-config
3. How do you require C++20 in `CMakeLists.txt` without hard-coding `-std=c++20` as a raw flag?
	choose c++ standard: `set(CMAKE_CXX_STANDARD 20)`, should probably let the user know that there may be a silent fallback if they build on their system
4. Where do the warning flags go so they apply to your targets, and why on targets rather than globally?
	`target_compile_options()`, prevents strict rules from breaking third-party dependencies and gives you control over individual parts of your codebase 
5. Which flag makes warnings fail the build?
	`COMPILE_WARNING_AS_ERROR`
6. Sort into `CMakeLists.txt` or `CMakePresets.json`
	`CMakeLists` (Project Requirements):
	*C++ standard* -> source code relies on specific language features, every build must enforce the same minimum
	*Warning flags* -> Code-quality rules belong to your project targets so every developer and CI build checks for the same potential bugs
	`CMakePresets.json`(Build & Environment Choices):
	*compiler choice* -> `CMAKE_GENERATOR_TOOLSET`variable requires files to be saved as a .json, CMake must know which compiler to use before reading `CMakeLists.txt`
	*build type* -> switching between `Debug` and `Release` is a build-config choice, not property of source code
7. What is `CMakeCache.txt`, where is it created, and why is it the wrong place to author settings?
	When CMake is first run in an empty build tree, it creates `CMakeCache.txt` and populates it with customizable settings for the project. May be used to specify files from which to load cache entries before first pass through project's CMake listfiles (loaded entries take priority over proj. default value). Since this file has priority, access and modification of this file allows for unwanted behavior in your program