### Add dependencies
To add a dependency you simply need : 
(*If the dependency is a module/subproject/subdir you can jump to 3. directly.*)

 1. Add all dependency headers in *thirdparty/inc/*
 2. Add the dependency **shared or static** lib in the *lib/[x86 AND x64]/*
 3. Go to your targeted module/subproject/subdir folder in *src/[YOUR MODULE]/* and open the CMakeLists.txt
 4. Add the name of the dependency to this line : *set(TARGET_DEPENDENCIES "name_of_the_dependency_1;name_of_the_dependency_2;[THE NAME HERE]" CACHE STRING "List of others dependencies name." FORCE)*
 5. Rebuild the project with CMake

### Build
To build with CMake you need :

 1. Go to *build/[x86 OR x64]/*
 2. Call cmake ../../ -G [YOUR TARGETED GENERATORS/IDE X86 OR X64]

e.g. : Visual studio :
*cmake ../../ -G "Visual Studio 15 2017"* (for x86)
*cmake ../../ -G "Visual Studio 15 2017 Win64"* (for x64)

**call : *cmake --help for generators list.***