When migrating from GNU to IAR you might face a major difference between the way both compilers present you with their diagnostics.

Where in GNU you need to enable all the warnings you want to have by compiling with `-W*` flags, IAR features a fully-fledged verbose from the start. The IAR C/C++ Compiler will give you all its compiling diagnostics (warnings -and- errors) regarding the C and/or C++ Language Standards, except for the ones you explicitly choose to suppress.

With IAR, diagnostics can be easily suppressed by using [`#pragma diag_suppress`][iccarm-suppress-pragmas] within the code, or else, via the [`--diag_suppress`][iccarm-suppress-opt] compiler option at your discretion.

<!-- links -->
[iccarm-suppress-pragmas]: https://docs.iar.com/ewarm/10.1x/en/iar-c-c---development/pragma-directives/descriptions-of-pragma-directives/diag_suppress.html
[iccarm-suppress-opt]: https://docs.iar.com/ewarm/10.1x/en/iar-c-c---development/compiler-options/descriptions-of-compiler-options/--diag_suppress.html

### Example
When a source file gives you `Warning[Pe177]: variable "dummy" was declared but never referenced`, you can suppress it using `icc<target> ... --diag_suppress=Pe177` during compilation.

### Related options
- The `--warnings_are_errors` will treat warnings as errors when [compiling][iccarm-warnings-as-errors] or [linking][ilinkarm-warnings-as-errors].

<!-- links -->
[iccarm-warnings-as-errors]: https://docs.iar.com/ewarm/10.1x/en/iar-c-c---development/compiler-options/descriptions-of-compiler-options/--warnings_are_errors.html
[ilinkarm-warnings-as-errors]: https://docs.iar.com/ewarm/10.1x/en/iar-c-c---development/linker-options/descriptions-of-linker-options/--warnings_are_errors.html

## Static Analysis
The C and C++ Language Specifications come with undefined behavior (UB). Embedded systems projects under certification burden might require subset of the C and/or C++ Languages which involves the language constructs that are safe to use, treating UB as a violation.

Over the years, the industry defined many coding standards scoped into safety, reliability and portability for the C and C++ languages, where some of the most popular are:
- MISRA (Motor Industry Software Reliability Association)
- CERT (Computer Emergency Response Team)

These coding standards span to hundreds of rules which would burden a programmer to check it manually. For that reason, static code analyzers were developed for automating such a task. IAR offers [C-STAT][web-cstat], which automates the task of analyzing source code and reporting with regards to coding standards compliance.

<!-- links -->
[web-cstat]: https://iar.com/cstat

The C-STAT analysis is generally performed as a 2nd pass, after the source code is, at the very least, compliant with the C and/or C++ Language Specification.



