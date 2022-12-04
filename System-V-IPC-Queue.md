
System V IPC is the name given to three interprocess
       communication mechanisms that are widely available on UNIX
       systems: message queues, semaphore, and shared memory.

   Message queues
       System V message queues allow data to be exchanged in units
       called messages.  Each messages can have an associated priority,
       POSIX message queues provide an alternative API for achieving the
       same result; see [mq_overview(7)](https://man7.org/linux/man-pages/man7/mq_overview.7.html).

       The System V message queue API consists of the following system
       calls:

# IPCQueue ipcQueue(qid, type);
 qid = Qeueu ID;
 type = create or get Queue;

# ipcQueue.getQFirst<T>(&t, sizeof(T))
 get first item in queue 

# ipcQueue.putQ<T>(&t, sizeof(T))
 put to Queue

