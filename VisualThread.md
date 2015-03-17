A Wrapper of the Thread class. All thread methods are overridden so that they report the information to the Visualizer class

####+VisualThread()
 *initializes the threads information and sends a reference to the visualizer

####-addSlice(String):
 * gives visualizer information about the method that was just called

####+enterCriticalSection(String)
 *lets the user define a critical section that the thread is entering. 
 *the thread gives the visualizer the critical section information

-leavesCriticalSection(String)
 *lets the user define a critical section that the thread is leaving