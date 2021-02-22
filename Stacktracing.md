Arguably the most powerful thing the library does is adding stacktraces. This means that the debugger internally keeps track of which functions the control enters and leaves, and where they (roughly) are located in the source file. This means when [logging](Logging), the debugger is able to tell you in which function the error originates, and which functions were called to get there.

To do this, the debugger expects you to tell it when it enters a function and when it leaves again. To do this, it provides you with three functions:
 - ```DENTER(const std::string& func_name);```: When put in your code, adds a new frame with the given name to the stack of the debugger. While the function name may be any string, we advice you to keep it unique; some functions use this as a unique identifier for your function later on (see ()[]).
 - ```DRETURN <value>;```: Pops the topmost function frame from the debugger's stack. Since it's a macro, it ends with ```...; return```, so you can pass any value as if you were completing a normal return statement.
 - ```DLEAVE;```: The same as ```DRETURN```, except that it does not return but only pops the function frame. Thus, ```DRETURN 1;``` is exactly equivalent to ```DLEAVE; return 1;```.

This means that all your functions will roughy look like this:
```c++
int example_return_function() {
    DENTER("example_return_function");

    ...

    DRETURN 0;
```

Note that, although the library will crash if you do not follow a ```DENTER``` up with a ```DRETURN``` or ```DLEAVE```, it does not look at the actual stack and thus forgive you if you don't put this in for some function. However, remember that the more thorough you are, the better your stacktraces will be.

## When the debugger is disabled
If the debugger is disabled, it normally disables all macro's to the point where they do nothing. However, for obvious reasons, the ```DRETURN``` macro is only reduced to a normal ```return```, so your code doesn't break when you disable the debugger.