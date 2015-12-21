http://www.journaldev.com/1069/java-thread-pool-example-using-executors-and-threadpoolexecutor
If you want to schedule a task to run with delay or periodically then you can use ScheduledThreadPoolExecutor class
Sometimes we need to execute a task periodically or after specific delay. Java provides Timer Class through which we can achieve this but sometimes we need to run similar tasks in parallel where creating multiple Timer objects will be an overhead to the system and we would like to have a thread pool of scheduled tasks.

Java provides scheduled thread pool implementation through ScheduledThreadPoolExecutor class that implements ScheduledExecutorService interface that defines the contract methods to schedule a task with different options.

Sometime back I wrote a post about Java ThreadPoolExecutor where I was using Executors class to create the thread pool. Executors class also provide factory methods to create ScheduledThreadPoolExecutor where we can specify the number of threads in the pool.

Let’s say we have a simple Runnable class like below.
http://www.journaldev.com/2340/java-scheduledthreadpoolexecutor-example-to-schedule-tasks-after-delay-and-execute-periodically


