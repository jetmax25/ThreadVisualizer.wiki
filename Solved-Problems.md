-getting all thread information
    
+ A subclass of the threadclass is made. Every call creates an "activity thread" that takes a snapshot of the         
      method

-Need to organize all thread information and make it easy to access
   
 + A static visualizer thread is created that takes all activity slices, it also allows the visualization GUI to      
      grab all threads information and send information between the threads

-visualize how threads enter and leave critical sections


-------------------------------------------------------------------------------------------------------------------
Problems Solved for VisualGUI

-Used swing to create UI elements such as JFrame, buttons, checkboxes, etc.
 
-Used third party library, JFreeChart, to implement all charts

-Charts used so far are XYLineChart and XYBarChart

-Right now only random data is being displayed on the chart. Displaying actual data in the charts is soon to come

