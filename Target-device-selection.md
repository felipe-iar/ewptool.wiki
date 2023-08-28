The __Target__ tab will allow you to select the target device.

* Open the project’s options with __Project__ → __Options__ (<kbd>Alt</kbd>+<kbd>F7</kbd>).
* Navigate to the __General Options__ category → __Target__ tab.

## Some commented target-specific examples
This tab will present itself slightly different depending on the product in use.

### [IAR Embedded Workbench for Arm](https://iar.com/ewarm)
For Arm targets, the target device selection is devided into three major groups for generic (__Core__), vendor-specific (__Device__) and vendor-supplied (__CMSIS-Pack__):

![ewarm-options-target](https://github.com/IARSystems/project-migration-tools/assets/54443595/18582e30-6ef4-4c90-98de-77625bafbd8a)

### [IAR Embedded Workbench for RISC-V](https://iar.com/ewriscv)
For RISC-V targets, the target device selection tab provides a single group (__Device__) which covers both generic and vendor-specific. When a selection is made, the options for __Base ISA__ , ISA __Standard extensions__ and the __Non-standard extensions__ are updated accordingly.  

![ewriscv-options-target](https://github.com/IARSystems/project-migration-tools/assets/54443595/31822dcf-646d-450b-bf11-30ed43bafbf8)