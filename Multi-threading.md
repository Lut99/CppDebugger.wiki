The Debugger can very well be used in applications that use multiple threads. Relevant functions are made thread-safe by using locks, and the debugger makes use of ```std::this_thread::get_id()``` to track separate traces for each thread. Additionally, when printing errors, the debugger also logs from which thread the error was thrown.

To make that last step more clear, a separate macro is defined that allows you to map the thread where it's called from to a name:
```c++
DSTART(const std::string& thread_name);
```
This name is stored internally, and then printed whenever an error occurs so you know which thread is referenced.

While the ```DSTART```-macro can be called multiple times (it overwrites the previous name), for obvious reasons, we advise you to call it as soon as possible in threat. We also advice you to mark the main thread, by placing one of these your program's main function.