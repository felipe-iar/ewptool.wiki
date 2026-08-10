When migrating from GNU to IAR you might face a major difference between the way both compilers present you with their diagnostics.

Where in GNU you need to enable all the warnings you want to have by compiling with `-W*` flags, IAR features a fully-fledged verbose from the start. The IAR C/C++ Compiler will give you all its compiling diagnostics (warnings -and- errors) regarding the C and C++ Language Standards, except for the ones you explicitly choose to suppress.

With IAR diagnostics can be suppressed by using [`#pragma diag_suppress`][iccarm-suppress-pragmas] within the code,or else, via the [`--diag_suppress`][iccarm-suppress-opt] compiler option.

<!-- links -->
[iccarm-suppress-pragmas]: https://docs.iar.com/ewarm/10.1x/en/iar-c-c---development/pragma-directives/descriptions-of-pragma-directives/diag_suppress.html
[iccarm-suppress-opt]: https://docs.iar.com/ewarm/10.1x/en/iar-c-c---development/compiler-options/descriptions-of-compiler-options/--diag_suppress.html

For example:

When a source file gives you `Warning[Pe177]: variable "dummy" was declared but never referenced`
You can suppress it using `icc<target> ... --diag_suppress=Pe177` during compilation.

One related flag you should be aware, normally useful for (e.g.,) continuous integration would be the `--warnings_are_errors` compilation flag.
https://docs.iar.com/ewarm/10.1x/en/iar-c-c---development/compiler-options/descriptions-of-compiler-options/--warnings_are_errors.html
https://docs.iar.com/ewarm/10.1x/en/iar-c-c---development/linker-options/descriptions-of-linker-options/--warnings_are_errors.html
