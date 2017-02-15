### Can we start a thread twice?

No. After starting a thread, it can never be started again. If you does so, an _**IllegalThreadStateException**_ is thrown. In such case, thread will run once but for second time, it will throw exception.