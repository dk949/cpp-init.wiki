Packages are fetched with [vcpkg](https://vcpkg.io/).

In order to add a package to the project add its name to the `dependencies`
array in `vcpkg.json`. To packages run:

``` sh
./vcpkg/vcpkg install
```

Once the install is complete, it will print instructions for adding the package
to cmake. Instructions will be typically in the form

``` cmake
find_package(...)
target_link_libraries(main ...)
```

Paste these commands after `add_executable` in `src/CMakeLists.txt` and replace
`main` with `${EXE_NAME}` to link the library with your executable.
