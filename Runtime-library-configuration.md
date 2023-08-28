The __Library Configuration__ tab provides an interface for configuring the runtime library options such as locale support, multibytes in `printf()`, low-level interface implementation for `stdout/stderr`, etc.

* Open the project’s options with __Project__ → __Options__ (<kbd>ALT</kbd>+<kbd>F7</kbd>).
* Navigate to the __General Options__ category → __Library Configuration__ tab.
* Select a library type according to the requirement.

## [IAR Embedded Workbench for Arm](https://iar.com/ewarm)
Specifically for Arm targets,
* Select __Semihosted__ for _Library low-level interface implementation_.
* If the device has the SWO pin, set _stdout/stderr_ type to __Via SWO__. This will redirect the low-level output (from `printf()`, for example) to the _Terminal I/O window_.
> __Note__
> The default option is _stdout/stderr_: __Via semihosting__. Only devices with the SWO pin can use SWO to redirect output messages to the _Terminal I/O window_.

* Check the __Use CMSIS__ option to enable CMSIS support.

![project-options-library-config-cmsis](https://github.com/IARSystems/project-migration-tools/assets/54443595/e76d2797-c413-4423-a0ce-2b6cbaf724bd)

> __Note__
> CMSIS is a standard firmware library infrastructure has been created by Arm Ltd. along with semiconductor and toolchain vendors. The Cortex® Microcontroller Software Interface Standard (CMSIS) defines a hardware abstraction layer which is available as a firmware library integrated into the IAR Embedded Workbench for Arm.

