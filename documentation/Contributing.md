## Contributing

### pico-fbw (firmware)

If you find a bug or have a suggestion for a new feature, [open an issue](https://github.com/pico-fbw/pico-fbw/issues/new/choose) and we'll take a look!
Read on to learn how to contribute to pico-fbw yourself.

The pico-fbw firmware is programmed almost exclusively in C using the Raspberry Pi Pico SDK.
The source code is commented, but a good knowledge of both C and the SDK is necessary to understand and work with the codebase.

After forking/cloning into pico-fbw, you should...

- Install the Pico toolchain.
  - Note that downloading the Pico SDK is not strictly required, it will be downloaded automatically later if needed.
  - See [Raspberry Pi's guide](https://datasheets.raspberrypi.com/pico/getting-started-with-pico.pdf#page=7) on how to do this.
  Start reading from the beginning of page 7 if the link doesn't bring you there already--the steps differ based on your OS.
- Once you have all the necessary tools installed, navigate back to the `pico-fbw` directory.
- The following command differs based on your board. **This step is crucial, selecting the incorrect board type can result in damages!!**
  - For the standard Pico:
    - `cmake -B build -DPICO_SDK_FETCH_FROM_GIT=ON -DPICO_BOARD=pico && cmake --build build`
  - For the Pico W:
    - Compiling the for Pico W may throw some errors along the lines of _unused parameter_ and/or _"CYW43_LWIP" redefined_--these can be safely ignored as they are part of the Raspberry Pi dependencies and not the project itself.
    - `cmake -B build -DPICO_SDK_FETCH_FROM_GIT=ON -DPICO_BOARD=pico_w && cmake --build build`
- This will automatically download the Pico SDK if you haven't already, set everything up for your specific board, and then build the project.
  - If you have followed all prior steps correctly, the build will succeed, and you can access your built program (`pico-fbw.uf2`) in the `build` folder.

Feel free to experiment, but do so at your own risk! pico-fbw is not responsible for your aircraft or the safety of those around you.

With that being said, if you make changes that you think would benefit the pico-fbw community, please submit a pull request!

### pico-fbw.org (website)

If you find a bug, think something is missing from the wiki, or have an idea for how to improve the site,
[open an issue](https://github.com/pico-fbw/pico-fbw.org/issues/new/choose)!

The website is made using React + Tailwind.
You'll need to have [npm](https://www.npmjs.com/package/npm) and [Yarn](https://classic.yarnpkg.com/en/docs/install) installed.

Once you've forked/cloned the site assets, run `yarn install` to fetch the appropriate packages,
and you can use `yarn dev` to test out the site on your machine.

Once again, feel free to experiment, and if you make any changes that you think would benefit the community, please submit a pull request!
