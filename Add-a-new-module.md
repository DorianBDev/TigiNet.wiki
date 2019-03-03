### Add module/subproject/subdir
To add a module you need :

 1. Add folder in (name of the module) *inc/*
 2. Add folder in (name of the module) *src/*
 3. Add a *CMakeLists.txt* in *src/[YOUR MODULE NAME]/* (you can copy one *CMakeLists.txt* from another module and just change dependency list and target type (executable or library))

To configure you module you need to set the target type :

 Change this two lines : 
 
- *set(TARGET_TYPE "[YOUR TYPE]" CACHE STRING "Type of the target : EXE for executable and LIB:<type> for a library (<type> can be : SHARED or STATIC or MODULE)." FORCE)*
- set(TARGET_DEPENDENCIES "[YOUR DEPENDENCIES LIST]" CACHE STRING "List of others dependencies name." FORCE)
 
 [YOUR TYPE] can be :
 

 - *EXE* for create an executable.
 - *LIB:SHARED* for create a shared library.
 - *LIB:STATIC* for create a static library.

[YOUR DEPENDENCIES LIST] need to be like this : name_of_the_dependency_1;name_of_the_dependency_2... See the **Add dependencies** point for more.
**Write *NONE* if you have no dependencies**