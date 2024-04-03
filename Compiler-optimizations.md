In the __Optimizations__ tab you can easily choose the optimization level from __None__ up to __High__.

* Open the project’s options with __Project__ → __Options__ (<kbd>ALT</kbd>+<kbd>F7</kbd>).
* Navigate to the __C/C++ Compiler__ category → __Optimizations__ tab.

When __High__ is selected, it is possible to select among 3 different optimization objectives:

- __Size__ means the smallest code size. This objective can be selected when minimizing the program memory consumption is more important than execution speed.

- __Balanced__ will use heuristics for making decisions on the transformations used for each piece of code. This objective can be selected to make the code run as fast as possible, whenever it doesn’t mean a toll in terms of code size.

- __Speed__ means code that executes faster. This objective can be selected when speed is more important than the code size.

![project-options-compiler-optimizations](https://github.com/IARSystems/project-migration-tools/assets/54443595/ee10ea90-41cf-45d5-8235-33696b0eccb8)

When the __High/Speed__ level is selected, the check box `No size constraints` can be enabled. This option will generate code that executes as fast as possible.

![project-options-compiler-no-constraints](https://github.com/IARSystems/project-migration-tools/assets/54443595/6633affb-235f-46f2-9c49-1987507f4c59)

The __Enabled Transformations__ can be cherry-picked when higher optimization levels are selected. When enabled, these transformations significantly affect the code generation for the better. 

>[!TIP]
>When __debugging__ code, it is recommended to leave the compiler optimization level on __None__ or __Low__, where those transformations do not happen, so the generated code will have a better correlation with the source code. A lower optimization level provides better visibility for debugging purposes. The "Debug" configuration uses the __Low__ level as default. 

>[!TIP]
>When the application is ready to be __released__, with its source code already debugged, the compiler optimization level can be raised to __High__ as in the "Release" build configuration. The __Workspace window__ offers a build configuration drop-down box which allows to quickly switch back and forth amongst the project’s build configurations:
>
>![workspace-build-configuration-switcher](https://github.com/IARSystems/project-migration-tools/assets/54443595/0d3b85f0-4e92-4fd4-89c7-0875792e9f56)
