One of the two most valuable features of the debugger is its ability to log anything, and only showing it when compiling your program in debug-mode. To do so, the ```DLOG```-macro is defined:
```c++
DLOG(CppDebugger::Severity, const std::string& message);
```
The severity values that can be passed determine the prefix in front of the message, and allow the debugger to add extra information if applicable.  
A full list of supported severity values:
 - ```auxillary```: Just prints your message. The only thing that the library adds is proper indentation.
 - ```info```: Prints your message, prefixed by 'LOG', which is coloured white on supported terminals.
 - ```warning```: Prints your message, prefixed by 'WARNING' (which is yellow, if your terminal supports it). Also adds the function in the source where the warning occurred on a new line.
 - ```nonfatal```: Prints your message, prefixed by 'FAILURE' (red, if running on a supported terminal). Also prints the full stacktrace up to that point.
 - ```fatal```: The same as ```nonfatal```, except that it prefixes with 'ERROR' instead of 'FAILURE', and that it also throws a ```CppDebugger::Exception``` with the same error message as you gave it.

Any of these identifiers is defined as a member of the ```Severity```-enum in the ```CppDebugger``` namespace, and should thus be used as: ```CppDebugger::Severity::auxillary``` (for example). If you don't like this, you can also include the values to the top namespace by putting the following line at the top of your file:
```c++
using namespace CppDebugger::SeverityValues;
```
Alternatively, you can also add:
```c++
using Severity = CppDebugger::Severity;
```
on top of your file to just use ```Severity::auxillary```.

Because this library is designed a little with Vulkan in mind, there are also two other severity values that may be used:
 - ```vulkan_warning```: The same as ```warning```, except that it prefixes with: ```VK WARN```.
 - ```vulkan_error```: The same as ```nonfatal```, except that is prefixes with ```VKERROR```.

This allows for easy separation between user-defined errors and errors coming from the Vulkan debugger.

Do note that only ```std::string```s (and thus c-style ```char*```'s, as there exists an implicit conversion) can be passed as messages. Therefore, to add any other value, convert either the first or the second of those to a string and use C++'s ```+```-operator to append them together before passing them to the debugger. Especially the ```std::string```-constructor and ```std::to_string()``` are your friends. If you're concerned about performance, then remember that this extra overhead is only here if you're compiling for debugging; otherwise, the debugger is disabled, and all the expensive string operations will be left out.

A few examples of ```DLOG``` in use:
```c++
DLOG(CppDebugger::Severity::info, "Hello, world!");

int number_of_hellos = 42;
DLOG(CppDebugger::Severity::info, "We wish you " + std::to_string(number_of_hellos) + " hello's today!");

using namespace CppDebugger::SeverityValues;
DLOG(warning, "Look ma, no namespaces!");

using Severity = CppDebugger::Severity;
DLOG(Severity::nonfatal, "Look ma, only a few namespaces!");
```

## When the debugger is disabled
If you compile your own code with ```-DNDEBUG```, all normal debugger macros will be cleared out to the point where they'll do nothing, thus eliminating the overhead of the debugger. This also _mostly_ holds for ```DLOG```, with an exception for when the severity value is ```fatal```. In that case, the compiler will still throw a ```CppDebugger::Exception``` to make sure execution never resumes after a fatal message is logged.