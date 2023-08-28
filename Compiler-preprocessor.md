The preprocessor runs before the compiler and is used to do textual insertion of header files (`*.h` and `*.hpp`), and definitions along with [macro expansion](https://en.wikipedia.org/wiki/Macro_(computer_science)). Relying on compiler-specific definitions, you can write source files that are conditionally compiled.

By default, a project created with the _IAR Embedded Workbench_ will search for C/C++ header files in the toolchain's headers default locations ([`$TOOLKIT_DIR$`](Glossary#toolkit_dir)/inc) as well as in the project directory ([`$PROJ_DIR$`](Glossary#proj_dir)).

* Open the project’s options with `Project` → `Options` (<kbd>ALT</kbd>+<kbd>F7</kbd>).
* Navigate to the `C/C++ Compiler` → `Preprocessor` tab.

In this tab, it is possible to specify __Additional Include Directories: (one per line)__ here.

![options-compiler-preprocessor](https://github.com/IARSystems/project-migration-tools/assets/54443595/7591d18c-44c3-48be-912b-8027e22b2b65)

When one or more source folders are added to the project using the __EWPtool__, it will traverse the selected source folder(s) in search of header files. Then it will fill the C/C++ Preprocessor entries accordingly.

This tab also permits defining preprocessor symbols. If the original project uses `Makefile` or `CMakeLists.txt`, these might contain preprocessor definitions required by the application. Once you find them, it is just about bringing these symbols to the `Defined Symbols` box. For example: 

![project-options-compiler-preprocessor-symbols](https://github.com/IARSystems/project-migration-tools/assets/54443595/344d89e5-d31a-49f1-a2c6-a8c0a9415abb)
