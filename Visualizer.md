### A static class that acts as intermediary between threads and visualization GUI

##### +addThread(Thread th):void
* call when a new thread is created. Gives visualizer reference to that thread

##### +removeThreads(long id):void
* removes reference to thread with id. Call when thread is destroyed

##### +removeThreads():void
* removes all thread references 

##### +getThread(long id):Thread th
* returns reference to thread with id

##### +addSlice(ActivitySlice as)
* stores the activity slice of a thread. Called upon thread methods

##### +printAll(Thread th):void
* prints all activity slices to the console
**ONLY FOR DEBUG MODE**

##### +getThreadCount():int
* returns number of threads currently active

##### +getTotalThreads():int
* removes total number of threads ever created

##### +getMaxThreads():int
* returns the maximum number of threads ever running concurrently 

##### +startActivityNotification():void
* tells threads to start recording activitySlices

##### +startActivityNotification(long id):void
* tells specific thread to start recording activitySlices

##### +stopActivityNotification():void
* tells threads to stop recording activitySlices

##### +stopActivityNotification(long id):void
* tells specific thread to stop recording activitySlices

##### +isAcceptingThread(long id):boolean
* tells if the threads acitivity slices are currently being accepted 

##### +getActivity():ActivityThread
* returns the last activity slice sent by any thread

##### +getActivity(long id):ActivityThread
* returns the last activity slice sent by a specific thread