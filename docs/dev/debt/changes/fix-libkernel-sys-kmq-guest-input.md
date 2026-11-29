# libkernel_sys

## add Functional

- [kmq_open and kmq_unlink queue name](../../../core/libs/prx/libkernel_sys/Mqueue.cpp) (libkernel_sys) - the queue name is copied in with `CopyGuestString_nid_no_patch`, returning -1 with `EFAULT` (14) while preserving caller `errno` for unreadable memory; this is a host-safety fallback and retail console fault behavior has not been measured.
