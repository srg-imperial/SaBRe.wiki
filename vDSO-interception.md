The signature for the vDSO [callback](https://github.com/parras/varan/blob/split-loader/includes/vx_api_defs.h#L46) in the API has the following arguments:
* 1 long for the syscall number
* 1 generic pointer to the vDSO function originally called

and returns a generic pointer to the user-defined handler function.
The original function may be returned directly, or passed to the handler, or even discarded.

The vDSO callback is then called by the rewriter [while rewriting the vDSO segment](https://github.com/parras/varan/blob/split-loader/loader/library.c#L1552).