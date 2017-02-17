### Can we start a thread twice?

No. After starting a thread, it can never be started again. If you does so, an _**IllegalThreadStateException**_ is thrown. In such case, thread will run once but for second time, it will throw exception.

### What if we call run() method directly instead start() method?

* Each thread starts in a separate call stack.
* Invoking the run() method from main thread, the run() method goes onto the current call stack rather than at the beginning of a new call stack.
*  There is no context-switching because here t1 and t2 will be treated as normal object not thread object. It becomes sequential call rather than a simultaneous call. It gets executed even before main thread execution. 

* If we call run() method twice, thread gets executed twice without any exception.

### The join() method

* The join() method waits for a thread to die. In other words, it causes the currently running threads to stop executing until the thread it joins with completes its task.

`public void join()throws InterruptedException`

_when t1 completes its task then t2 and t3 starts executing._

`public void join(long milliseconds)throws InterruptedException`

_when t1 is completes its task for specified time i.e. 1500 miliseconds(3 times) then t2 and t3 starts executing._

### Daemon Thread in Java

* It provides services to user threads for background supporting tasks. It has no role in life than to serve user threads.
* Its life depends on user threads.
* It is a low priority thread.

> **Note:** If a user thread is set as Daemon after it is already started, it will throw IllegalThreadStateException.

> If you want to make a user thread as Daemon, it must be done before start().


### Thread Pool

* Java Thread pool represents a group of worker threads that are waiting for the job and reuse many times.

* In case of thread pool, a group of fixed size threads are created. A thread from the thread pool is pulled out and assigned a job by the service provider. After completion of the job, thread is contained in the thread pool again.

#### Advantage of Thread Pool

* Better performance. It saves time because there is no need to create new thread. 

#### Real time usage

It is used in Servlet and JSP where container creates a thread pool to process the request.

### ThreadGroup in Java

* Java provides a convenient way to group multiple threads in a single object. In such way, we can suspend, resume or interrupt group of threads by a single method call.

* **Note:** Now suspend(), resume() and stop() methods are deprecated.

* Java thread group is implemented by java.lang.ThreadGroup class.

### Java Shutdown Hook

* The shutdown hook can be used to perform cleanup resource or save the state when JVM shuts down normally or abruptly.

* Performing clean resource means closing log file, sending some alerts or something else. So if you want to execute some code before JVM shuts down, use shutdown hook.

### When does the JVM shut down?

The JVM shuts down when:

  * user presses ctrl+c on the command prompt

  * System.exit(int) method is invoked

  * user logoff

  * user shutdown etc.

### The addShutdownHook(Thread hook) method

* The addShutdownHook() method of Runtime class is used to register the thread with the Virtual Machine. Syntax:

`public void addShutdownHook(Thread hook){}  `


* The object of Runtime class can be obtained by calling the static factory method getRuntime(). For example:

`Runtime r = Runtime.getRuntime();`

* **Note:** The shutdown sequence can be stopped by invoking the halt(int) method of Runtime class.


### Java Garbage Collection

Garbage Collection is process of reclaiming the runtime unused memory automatically. In other words, it is a way to destroy the unused objects.

#### Advantage of Garbage Collection

* It makes java memory efficient because garbage collector removes the unreferenced objects from heap memory.

* It is automatically done by the garbage collector(a part of JVM) so we don't need to make extra efforts.

#### How can an object be unreferenced?

There are many ways:

  * By nulling the reference

  * By assigning a reference to another

  * By annonymous object etc.

#### 1) By nulling a reference:

    Employee e=new Employee(); 
    e=null;

#### 2) By assigning a reference to another:

    Employee e1 = new Employee();  
    Employee e2 = new Employee();  
    e1=e2; //now the first object referred by e1 is available for garbage collection

#### By annonymous object:

    new Employee();  

#### finalize() method

* The finalize() method is invoked each time before the object is garbage collected. This method can be used to perform cleanup processing. This method is defined in Object class as:

`protected void finalize(){}  `

* **Note:** The Garbage collector of JVM collects only those objects that are created by new keyword. So if you have created any object without new, you can use finalize method to perform cleanup processing (destroying remaining objects).

#### gc() method

* The gc() method is used to invoke the garbage collector to perform cleanup processing. The gc() is found in System and Runtime classes.

`public static void gc(){} `

* **Note:** Garbage collection is performed by a daemon thread called Garbage Collector(GC). This thread calls the finalize() method before object is garbage collected.

* **Note:** Neither finalization nor garbage collection is guaranteed.

### Java Runtime class

* Java Runtime class is used to interact with java runtime environment.

* Java Runtime class provides methods to execute a process, invoke GC, get total and free memory etc.

* There is only one instance of java.lang.Runtime class is available for one java application.

* The **Runtime.getRuntime()** method returns the singleton instance of Runtime class.


#### Runtime exec() method

* **Open Notepad using exec()** 

      Runtime.getRuntime().exec("notepad");//will open a new notepad

* **How to shutdown system in Java**

    * You can use shutdown -s command to shutdown system. For windows OS, you need to provide full path of shutdown command e.g. c:\\Windows\\System32\\shutdown.

    * Here you can use -s switch to shutdown system, -r switch to restart system and -t switch to specify time delay.

        Runtime.getRuntime().exec("shutdown -s -t 0");

* **How to shutdown windows system in Java** 

        Runtime.getRuntime().exec("c:\\Windows\\System32\\shutdown -s -t 0");  

* **How to restart system in Java**

        Runtime.getRuntime().exec("shutdown -r -t 0");  

#### Runtime availableProcessors() method 

* Returns the number of processors available to the Java virtual machine. 

        Runtime.getRuntime().availableProcessors();

#### Runtime freeMemory() and totalMemory() method

* **totalMemory()** -  Returns the total amount of memory in the Java virtual machine.

* **freeMemory()** - Returns the amount of free memory in the Java Virtual Machine


