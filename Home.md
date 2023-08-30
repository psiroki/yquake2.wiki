## Building yquake2 for the PowKiddy X55

1. Clone out the [toolchain](https://github.com/psiroki/x55toolchain)
2. Create a `workspace` directory in the `x55toolchain` repo (it will be ignored by git)
3. Clone this repository with the `gles` branch checked out in the `workspace` directory: `git clone -b gles git@github.com:psiroki/yquake2.git`
4. Start a shell in the docker image: run `make shell` from the `x55toolchain` root
5. Enter the `yquake2` directory and run `make YQ2_ARCH=aarch64 YQ2_TARGETING=JELOS`
6. The binaries will be in the `release` directory.
