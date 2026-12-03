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
	`CMAKE_BUILD_TYPE`. Left unset, CMake adds no build-type flags at all: no optimization and no debug symbols
2. Whats the difference between single-config and multi-config generators? Which one is default on Linux, and which on macOS?
	Single-config (Unix Makefiles, Ninja): one build tree holds one config, chosen at configure time with `CMAKE_BUILD_TYPE`
	Mutli-config (Ninja Multi-config, xcode, visual studio): one build tree holds several configurations, chosen at build time with `cmake --build build --config Release`
3. How do you require C++20 in `CMakeLists.txt` without hard-coding `-std=c++20` as a raw flag?
	`target_compile_features(core PUBLIC cxx_std_20)` , error if unsupported
	`set(CMAKE_CXX_EXTENSIONS OFF)`, -std=c++20, not gnu++20
4. Where do the warning flags go so they apply to your targets, and why on targets rather than globally?
	`target_compile_options(core PRIVATE -Wall -Wextra -Wpedantic)`, prevents strict rules from breaking third-party dependencies and gives you control over individual parts of your codebase 
5. Which flag makes warnings fail the build?
	`COMPILE_WARNING_AS_ERROR`
6. Sort into `CMakeLists.txt` or `CMakePresets.json`
	`CMakeLists` (Project Requirements):
	*C++ standard* -> source code relies on specific language features, every build must enforce the same minimum
	*Warning flags* -> Code-quality rules belong to your project targets so every developer and CI build checks for the same potential bugs
	`CMakePresets.json`(Build & Environment Choices):
	*compiler choice* -> CMake must know which compiler to use before reading `CMakeLists.txt`
	*build type* -> switching between `Debug` and `Release` is a build-config choice, not property of source code
7. What is `CMakeCache.txt`, where is it created, and why is it the wrong place to author settings?
	Created in the build directory on the first configure, stored every cached setting: compiler, build type, options, path CMake found. Its the wrong place to write settings because it is:
	- Generated: a fresh clone or CI runner doesn't have it, anything set dissapears
	- Local: it's gitignored, nobody reviews or gets it
	- Sticky: once an entry exits, changing default in `CMakeLists.txt` doesn't update it. Stale values stay until deleted from build folder or run `cmake --C <file>`
8. Once presets exists, how to configure, build, and test?
	- **Configure:** `cmake --preset <configure-preset-name>`
	- **Build:** `cmake --build --preset <build-preset-name>`
	- **Test:** `ctest --preset <test-preset-name>`