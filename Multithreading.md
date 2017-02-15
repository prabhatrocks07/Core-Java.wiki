### Can we start a thread twice?

No. After starting a thread, it can never be started again. If you does so, an _**IllegalThreadStateException**_ is thrown. In such case, thread will run once but for second time, it will throw exception.

### What if we call run() method directly instead start() method?

* Each thread starts in a separate call stack.
* Invoking the run() method from main thread, the run() method goes onto the current call stack rather than at the beginning of a new call stack.
*  There is no context-switching because here t1 and t2 will be treated as normal object not thread object. It becomes sequential call rather than a simultaneous call. It gets executed even before main thread execution. 