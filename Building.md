Now that you have configured the project to your liking, it's time to build it so you can actually use it on your Pico!

- To get started, install the Pico toolchain.
  - Note that downloading the Pico SDK is not required, it will be downloaded automatically if needed in the next step.
  - See [Raspberry Pi's guide](https://datasheets.raspberrypi.com/pico/getting-started-with-pico.pdf#page=7) on how to do this--start reading from the beginning of page 7 if the link doesn't bring you there already (the steps differ based on your OS).
- Once you have all the necessary tools installed, navigate back to your `pico-fbw` directory.
- The following command, similar to the pre-built program, differs based on your board. **This step is crucial, selecting the incorrect board type can result in damages!!**
  - For the standard Pico: `cmake -B build -DPICO_SDK_FETCH_FROM_GIT=ON -DPICO_BOARD=pico && cmake --build build`
  - For the Pico W: 
    - Compiling the for Pico W may throw some errors along the lines of _unused parameter_ and/or _"CYW43_LWIP" redefined_--these can be safely ignored as they are part of the Raspberry Pi dependencies and not the project itself.
    - If you want Wi-Fly: `cmake -B build -DPICO_SDK_FETCH_FROM_GIT=ON -DPICO_BOARD=pico_w -DWIFLY_ENABLED=ON && cmake --build build`
    - If you don't want Wi-Fly: `cmake -B build -DPICO_SDK_FETCH_FROM_GIT=ON -DPICO_BOARD=pico_w -DWIFLY_ENABLED=OFF && cmake --build build`
- This will automatically download the Pico SDK if you haven't already, set everything up for your specific board, and then build the project.
  - If you have followed all prior steps correctly, the build will succeed, and you can access your built program in `pico-fbw/build/src/`. You can now take the `pico-fbw.uf2` file and transfer it to your Pico to start running your newly reconfigured program!
