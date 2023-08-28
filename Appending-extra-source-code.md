Many embedded software projects use 3<sup>rd</sup> party source code to support the actual application. If these components were located within the project's source tree in the file system, they would have been already appended to the project layout in the IDE from the time the project's directory was selected in EWPtool.

Now let's consider a situation where pieces of the application's project might be located on a parent level directory, outside the project's directory. For this scenario, this happens because such components are used by other projects and are maintained separately.

* In similar scenarios, choose __Tools__ → __Browse for Folder__ a second time and select the desired folder.

For example, a folder named `3rd-party-components`, located at the same level where the project's directory (`$PROJ_DIR$/../3rd-party-components`):

![add-3rd-party-code](https://github.com/IARSystems/project-migration-tools/assets/54443595/a5fa7734-ee8a-4484-b44d-c8e40d5afb5f)

When selecting source folders located above the project's folder in the file system, one or more groups named `..` are created in the project. Those groups reflect their paths relative to [`$PROJ_DIR$`](Glossary#proj_dir) and can be [rearranged in the project layout](Customizing-the-project-layout).