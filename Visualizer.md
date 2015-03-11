Stuff it needs to do

keep track of number of threads
notify creation/deletion of threads
print all threads alive
tag events
allow thread innercommunication

Visualizer.showAllThreads
Visualizer.deleteAllThreads
Visualizer.startInfoDisplay(int timeInverval)
visualizer.stopInfoDisplay

visualizer.getLastSlice() //returns last overall activity slice
visualizer.getLastSlice(long id) returns last slice for specified thread
visualizer.getAllLastSlices() //returns array of last slices
visualizer.getAllSlices() //returns every slice available

visualizer.startActivityNotifications(long id) //start notifications for individual thread
visualizer.stopActivityNotifications(long id) //stop notifications for individual thread
visualizer.startActivityNotifications() //start notifications for all threads
visualizer.stopActivityNotifications() //stop notifications for all threads
