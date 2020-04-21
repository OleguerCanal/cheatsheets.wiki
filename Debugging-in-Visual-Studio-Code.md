**OBS:** It uses system's compiler and debugger. In Ubuntu GCC and GDB.

## Steps:
In **Visual Studio Code**:
1. Open Debugger tab and set a new Debugger (all the defaults).
2. Click gear icon (Open launch.json). And change the following params:
`"program": "${workspaceFolder}/build/the_executable"`

When **building**:
1. If using CMakeLists build in Debug mode by adding:
`set(CMAKE_BUILD_TYPE Debug)`
`set(CMAKE_BUILD_TYPE RelWithDebInfo)`
2. If building using gcc, add `-g` flag.
3. Build the porject
4. You can run the debugger in Visual Studio Code now :+1: 

**REMEMBER TO COMPILE EVERY TIME!!!!!!!!!!!** 