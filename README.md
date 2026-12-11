# Zephyr C++ example

A freestanding Zephyr application using C++20. The Zephyr checkout, its
modules, and toolchains live outside this repository.

## Prerequisites

Set up a Zephyr workspace, Python environment, and Zephyr SDK following the
[Zephyr getting started guide](https://docs.zephyrproject.org/latest/develop/getting_started/index.html).
Use a Zephyr version that supports all the desired boards and C++20. Activate
the workspace's Python environment and set `ZEPHYR_BASE` to its `zephyr`
checkout (or source `zephyr/zephyr-env.sh`). Install QEMU for emulated boards.

## Build and run

From this repository, configure with CMake and Ninja. For example, with the
Zephyr SDK (GCC):

```sh
cmake -S . -B build -GNinja -DBOARD=qemu_x86 \
  -DZEPHYR_TOOLCHAIN_VARIANT=zephyr
cmake --build build
cmake --build build --target run
```

Choose any of these Zephyr boards with `-DBOARD=`:

| Board | Run |
| --- | --- |
| `qemu_x86` | `cmake --build build --target run` (QEMU) |
| `native_sim` | `./build/zephyr/zephyr.exe` (Linux host) |
| `qemu_cortex_a53` | `cmake --build build --target run` (QEMU) |
| `rpi_4b` | Follow the [board's boot and serial console instructions](https://docs.zephyrproject.org/latest/boards/raspberrypi/rpi_4b/doc/index.html). |

`native_sim` defaults to 32-bit and requires host multilib support; use
`native_sim/native/64` for its 64-bit variant. Stop simulated applications
with Ctrl+C. Build in a fresh directory, or delete `build`, when changing
boards or toolchains.

### Clang

Zephyr selects the compiler through its toolchain rather than `CC`/`CXX`.
For example, with a compatible LLVM installation:

```sh
cmake -S . -B build -GNinja -DBOARD=qemu_x86 \
  -DZEPHYR_TOOLCHAIN_VARIANT=host/llvm \
  -DLLVM_TOOLCHAIN_PATH=/path/to/llvm
cmake --build build
```

For Arm boards use a compatible cross-target LLVM toolchain and runtime, such
as the [Arm Toolchain for Embedded](https://docs.zephyrproject.org/latest/develop/toolchains/arm_toolchain_for_embedded.html).
Toolchain and board support depends on the Zephyr version and installed
target libraries. The application uses Zephyr's minimal C++ library; enable
a supported full C++ library in `prj.conf` if your application needs the STL.

## VS Code

Open this folder in VS Code with the Microsoft C/C++ extension. After
configuring a build in `build`, the included settings use Zephyr's generated
`compile_commands.json` for IntelliSense. Run the commands above in the
integrated terminal with the Zephyr environment activated. Reconfigure after
changing boards so IntelliSense sees the corresponding generated headers and
compiler flags.
