The IAR __EWPtool__ Utility detects source file types from the selected source tree by their extension. The file extensions that are automatically detected are specified in the table below.

| Source file type | Detected file extensions                                                                                      |
|------------------|----------------------------------------------------------------------------------------------------------|
|C sources         | `*.c`                                                                                                    |
|C++ sources       | `*.cc`, `*.cpp`, `*.cp`, `*.cxx`, `*.c++`                                                                                          |
|Assembly sources  | `*.s`, `*.asm`, `*.msa`,<br/>`*.s90` (AVR), `*.s51` (8051), `*.s43` (430), `*.s26` (78K), `*.s85` (V850) |

> [!TIP]
> If a project requires any pre-built static library (i.e., `<library-name>.a`), these must be manually added to the project (i.e., via __Project__ → __Options__ (<kbd>ALT</kbd>+<kbd>F7</kbd>) → __Linker__ → __Libraries__).