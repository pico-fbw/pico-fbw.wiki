Now that you have configured the project to your liking, it's time to build it so you can actually use it on your Pico!

- To get started, install the Pico toolchain.
  - Note that downloading the Pico SDK is not required, only the tools.
  - See [Raspberry Pi's guide](https://datasheets.raspberrypi.com/pico/getting-started-with-pico.pdf#page=7) on how to do this--start reading from the beginning of page 7 if the link doesn't bring you there already (the steps differ based on your OS).
- Once you have all the necessary tools installed, navigate back to your `pico-fbw` directory and run the following command: `cmake -B build -DPICO_SDK_FETCH_FROM_GIT=ON . && cmake --build build`
  - This will automatically download the Pico SDK if you haven't already and then build the project.
  - If you have followed all prior steps correctly, the build will succeed, and you can access your built program in `pico-fbw/build/src`. You can now take the `pico-fbw.uf2` file and transfer it to your Pico to start running your newly reconfigured program!
