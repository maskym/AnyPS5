# libSceLibcInternal

## remove _ZNKSt7num_putIcSt19ostreambuf_iteratorIcSt11char_traitsIcEEE5_FputES3_RSt8ios_basecPKcm](

## add Functional
- [num_put<char>::_Fput](../../../core/libs/prx/libSceLibcInternal/FacetPut.cpp) (libSceLibcInternal, NID `ll99KkqO6ig`) takes the prototype from its mangled name and pads, groups and writes the already formatted text through the same code as `libc`'s `num_put<char>::do_put`, whose floating tail follows the SDK 7.00 `libc.prx` (see the `num_put<char>::do_put` entry of `libc.md`); the facet argument is unused. The console's `libSceLibcInternal.sprx` body was not read, so its equality with that tail is assumed. No title was seen calling it.
