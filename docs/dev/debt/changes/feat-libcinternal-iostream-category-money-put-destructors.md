# libSceLibcInternal

## remove `27Z-Cx1jbkU`

## add Functional

- [_ZNSt24_Iostream_error_categoryD1Ev](../../../core/libs/prx/libSceLibcInternal/ExceptionDestructors.cpp) (libSceLibcInternal, NID `27Z-Cx1jbkU`) follows `_ZNSt22_Future_error_categoryD1Ev`: `_Iostream_error_category` adds no member to `error_category`, so `D1` runs the `libc` export `_ZNSt14error_categoryD2Ev`, which frees nothing. The console's `libSceLibcInternal.sprx` was not read and no title was seen calling it. Closes when: compared with the module or a title's call
