Functions to be intercepted have to be registered by the plugin.
To this end, a pointer to a [registration function](https://github.com/parras/varan/blob/split-loader/includes/vx_api_defs.h#L49) is provided by the loader as the [third](https://github.com/parras/varan/blob/split-loader/includes/vx_api_defs.h#L59) argument to the initialisation function.
This registration function shall be called by the plugin once for each function to intercept.
It takes a single argument which is a pointer to a [structure](https://github.com/parras/varan/blob/split-loader/includes/vx_api_defs.h#L22) holding the information about the function to intercept (populated by the plugin):
* name of the library wherein the function is located
* name of the function
* pointer to the intercept callback

The [intercept callback](https://github.com/parras/varan/blob/split-loader/includes/vx_api_defs.h#L8) takes a single argument, which is a pointer to the intercepted function, and returns a pointer to the user-defined handler.
The intercept callback is called by [the rewriter](https://github.com/parras/varan/blob/split-loader/loader/library.c#L1743) when the associated registered function is rewritten.