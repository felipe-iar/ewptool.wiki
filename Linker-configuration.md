Once the [target device](https://github.com/IARSystems/project-migration-tools/wiki/Target-device-selection) is selected:
* Open the project’s options with __Project__ → __Options__ (<kbd>ALT</kbd>+<kbd>F7</kbd>).
* Navigate to the __Linker__ → __Config__ tab. 

The linker configuration file (`*.icf`) will automatically change according to the selected target. The target's default linker configuration should be generally ready to use with programs with no specific flash partitioning requirements.

![project-options-linker](https://github.com/IARSystems/project-migration-tools/assets/54443595/35db3372-1964-46e6-a56e-148a696cf728)

>[!TIP]
>Special applications, such as bootloaders, might require custom linker configuration. For applying a custom linker configuration to the application enable __Override default__ pointing to the customized (`*.icf`) file.