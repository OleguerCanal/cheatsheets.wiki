[Basic tutorial](https://cmake.org/cmake-tutorial/)

## Install C++ Third party Repo Using CMake
**NOTE:** I assume the project can be compiled by CMake (Has CMakeLists.txt)

1. Clone thrid party repo (foo) to any directory

2.1. If repo HASN'T files such as (foo.cmake foo-config.cmake.in and foo-conif-version.cmake.in) you have to append it as submodule and do this kind of thing:
- `add_subdirectory(foo)`
- Append `foo/include` to `include_directories(...`
- Append `foo` to `target_link_libraries(...` of your library/executable.

2.2. If repo HAS files such as (foo.cmake foo-config.cmake.in and foo-conif-version.cmake.in), then you install it:
```BASH
mkdir build
cd build
cmake ..
make
make install
```
Then you do this kind of thing:
- Append `find_package(Foo REQUIRED)`
- Append `Foo` in `target_link_libraries(...` of your library/executable.

**NOTE:** Here Foo is the name of the library as stated in foo.cmake

## Uninstall package installed from source
From build/ folder run:
`xargs rm < install_manifest.txt`