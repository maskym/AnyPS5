# libSceLibcInternal

## add Functional

- [posix_spawn child descriptors above 2 on Windows](../../../core/libs/prx/libSceLibcInternal/Spawn.cpp) (libSceLibcInternal): Windows file actions build the child's CRT descriptor table in the UCRT `lpReserved2` block, so open and duplication actions can target any child descriptor; descriptors no action names are not inherited above 2, and a duplicated guest socket, directory, random device or archived file arrives as `NUL`. Console equivalence is unverified.
