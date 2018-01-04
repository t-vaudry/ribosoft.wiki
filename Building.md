# Building

**RibosoftAlgo must be built before Ribosoft!** Ribosoft uses the RibosoftAlgo shared library.

Prerequisites:

- mono (http://www.mono-project.com/download/)
- .NET Core 2.0 (https://www.microsoft.com/net/learn/get-started)
- cmake >=3.5 (https://cmake.org/download/)
- Visual Studio 2017 with .NET Core development enabled 

RibosoftAlgo uses CMake and can be built with any CMake-supported generator:

```sh
$ cd RibosoftAlgo/build
$ cmake .. -G "Visual Studio 15 2017 Win64" # set up the project with your favourite generator
$ msbuild # or make, or open the vcxproj, etc...
```

Ribosoft uses a Visual Studio .sln project and should be opened with Visual Studio 2017 or above.

```sh
$ dotnet build Ribosoft.sln # specifying Ribosoft.sln is optional
$ dotnet run # will run the actual Ribosoft project
```

# Unit tests

## RibosoftAlgo (Catch/C++)

Catch2 (https://github.com/catchorg/Catch2) has been integrated for unit testing the C++ library. Refer to its documentation for instructions on how to use it. 2 sample tests have been written under `test/main.cpp`.

A new target called `tests` was added which builds an executable that can run tests. It can be built with `make` or via whatever build system is being used.

```
$ RibosoftAlgo/build/bin/tests
===============================================================================
All tests passed (4 assertions in 2 test cases)
```

## Ribosoft (xUnit/C#)

The xUnit project is called Ribosoft.Tests. You can run it as follows:

```sh
$ dotnet test Ribosoft.Tests # Ribosoft.Tests is optional
```
  