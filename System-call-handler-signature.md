[The signature for the syscall handler in the API](https://github.com/parras/varan/blob/split-loader/includes/vx_api_defs.h#L38) has the following arguments:
* 1 long for the syscall number
* 6 long for the syscall arguments
* 1 void* for `wrapper_sp`

`wrapper_sp` holds the address of the top of the stack frame holding saved registers: https://github.com/parras/varan/blob/split-loader/loader/handle_syscall.s

This is used by the `clone` syscall handler when restoring the state before resuming execution [as exemplified in the Varan plugin](https://github.com/parras/varan/blob/split-loader/plugins/varan/syscall/clone.c#L306).
More specifically, when appropriately cast to a [struct type describing the saved stack frame](https://github.com/parras/varan/blob/split-loader/loader/handle_syscall.h#L6), `wrapper_sp` can be used to [retrieve the original return address](https://github.com/parras/varan/blob/split-loader/loader/loader.c#L31).