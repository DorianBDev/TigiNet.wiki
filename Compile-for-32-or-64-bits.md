### Compile for 32 or 64 bits

To compile for *32* or *64 bits* you need :

On windows :

 - Build your project for *Visual Studio [VERSION]* for *x86*
 - Build your project for *Visual Studio [VERSION] WIN64* for *x64*

On linux :

 - Build your project with CMake normaly for *x64*
 - Build your project with CMake with the options :
 *-DCMAKE_CXX_FLAGS=-m32 -DCMAKE_C_FLAGS=-m32* for *x86*

(for linux care you have already the package to compile c++ in 32bits, otherwise you need this two packages : *sudo apt-get install libc6-dev-i386* and *sudo apt-get install g++-7-multilib*
 
You already got two folder in the *build/* directory for *x64* and *x86*.

### Other

 - **If you want to add a file with Visual Studio, add it manually and not in VS !**