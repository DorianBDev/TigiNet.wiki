### Project Tree

    build/
    	|	- x86/
    	|	- x64/
		|  - .../
    inc/
    	|	- Module_A/
	    |	- Module_B/
	    |   - sharedHeaders.h
    src/
	    |	- Module_A/
	    |	- Module_B/
    thirdparty/
    	|	- inc/
    	|	- lib/
    	|		|	- x86/
    	|		|	- x64/
	docs/
	examples/
	res/

 - *build/* : where generate project with cmake.
 - *inc/* : your project headers.
 - *src/* : your project sources.
 - *thirdparty/* : all dependencies.
 - *docs/* : where are the documentations and the website.
 - *examples/* : where are some examples and all file form samples.
 - *res/* : all ressources for the library.

### Project organization
This sample project is organized in 'Module', each can be build separately. Each module need to have :

 1. His folder in *inc/*
 2. His folder in *src/*
 3. His *CMakeLists.txt* in *src/[YOUR MODULE NAME]/*

Each module can be configured in his *CMakeLists.txt*.

You can have *Shared Headers* in *inc/*.

### Other

 - **If you want to add a file with Visual Studio, add it manually and not in VS !**