Consider the following project:
```txt
┏ 📂 Project
┃ ┣ 📂 3rd-party-components
┃ ┃ ┣ 📂 array
┃ ┃ ┣ 📂 buffer
┃ ┃ ┃ ┣ 📄 buffer_typeA.c
┃ ┃ ┃ ┣ 📄 buffer_typeB.c
┃ ┃ ┃ ┗ 📄 buffer_typeC.c
┃ ┃ ┗ 📄 ring.c
┃ ┣ 📂 debug
...
```

For this fictitious example, the `buffer` component is supplied with 3 different implementations (`buffer_type?.c`) with different trade-offs whereas only one should be chosen at a time.

Let's say that you decide that the project needs `buffer_typeA.c`. Being so, `buffer_typeB.c` and `buffer_typeC.c` must be excluded from the current build configuration. 

There are at least a couple of ways of accomplish this in the __Workspace window__:

- __Remove the undesired files from the project layout__:
   - Highlight each of the undesired file nodes (`buffer_typeB.c` and `buffer_typeC.c`).
   - Remove them from the project layout by pressing the <kbd>DEL</kbd> key.
or...

- __Exclude the undesired files from the build__:
    -  For each of the undesired file nodes: right-click and select: __Options__ → __Exclude from build__.
or...

- __Create an "excluded" group__:
   - Create a new group (i.e. `excluded`) inside the desired group.
   - Right-click on the `excluded` group and select: __Options__ → __Exclude from build__.
   - While holding <kbd>SHIFT</kbd>, select multiple files (i.e. click on `buffer_typeB.c` followed by `buffer_typeC.c`).
   - Finally drag the selection and drop these files inside the `excluded` group. By consequence, they will be excluded from the current build configuration (the example depicts "Debug").

>![project-exclude-group](https://github.com/IARSystems/project-migration-tools/assets/54443595/2e1648d9-4c06-4c77-b55b-1909564e0baf)
>
>:warning: Notice that when a group or a file is __excluded from build__, its icon becomes grayed.
>
>:warning: Excluding sources from the current build configuration does not propagate to other build configurations.
>
>:bulb: Once the layout was customized, save the project by choosing __File__ → __Save All__. Alternatively, click the __Save All__ icon in the __Main toolbar__.
>
> ![ide-save-all](https://github.com/IARSystems/project-migration-tools/assets/54443595/757b47fd-baa2-4a50-830c-f6423dc3bd97)