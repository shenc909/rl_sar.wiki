# Start Here

## Cloning the Repo

HTTPS: `git clone -b staging --recursive https://github.com/shenc909/rl_sar.git`

SSH: `git clone -b staging --recursive git@github.com:shenc909/rl_sar.git`

## Switch to Working Branch

Current working branch: **`staging`** <https://github.com/shenc909/rl_sar/tree/staging>

`git switch staging`


## Build and Build Options

### Build with CMake
`./build.sh -m`

> Info: `CMAKE_BUILD_TYPE=Release`

### Build with ROS

**Building all/[specific] ROS packages**
`./build.sh [package_name]`

> Info: `CMAKE_BUILD_TYPE=Release`

Debug build options are supported for use with external debugging tools (e.g. `gdb`)

**Building all ROS packages with debug symbols**

`./build.sh -d [package_name]`

> Info: `CMAKE_BUILD_TYPE=RelWithDebInfo`

**Building all ROS packges with debug symbols (unoptimized binary)**

`./build.sh --full-debug [package_name]`

> Info: `CMAKE_BUILD_TYPE=Debug`

### Building for Deployment on Real Robot

**Building for Unitree Go2 (unitree_sdk2)**

`./build.sh -m -r go2`

**Building for Unitree Go2 (ROS 2 API)**

`./build.sh -r go2`