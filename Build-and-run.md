## Fetch and bootstrap vcpkg

This needs to be done once

* Unix-like

```sh
git clone "https://github.com/Microsoft/vcpkg.git"
./vcpkg/bootstrap-vcpkg.sh # -disableMetrics
./vcpkg/vcpkg install
```

* Windows

```sh
git clone "https://github.com/Microsoft/vcpkg.git"
.\vcpkg\bootstrap-vcpkg.bat # -disableMetrics
.\vcpkg\vcpkg install
```

See <https://github.com/Microsoft/vcpkg#telemetry> for details on `-disableMetrics`

## Setup cmake

You may need to do this after changing the cmake configurations, though sometimes cmake will do it automatically.

```sh
cmake -B build
```

## Build and run

```sh
cmake --build build
./build/bin/your_project_name
```

See [Configuration options](wiki/Configuration-options) to change executable name.