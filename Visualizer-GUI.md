Left side will contain a column with buttons to select source of graph.
Examples:
Thread Sleep Time (out of time interval)
Critical Sections (# times in time interval)
CPU Usage for thread

Multi-Line Graph will be centered vertically on the right side with possibly a fixed interval of 10 values and a horizontal scroll bar. As values are populated into the graph, everything shifts to the left.

Threads will appear in a box along the bottom underneath the graph with a scroll bar. Checkboxes on the left of each will toggle threads from appearing on the graph.

Above the graph will be CPU and process information including total CPU usage, etc.

CPU/Memory chart will be a XYLineChart and will use XYSeriesCollection to store the data for the chart

Critical Sections graph will be XYBarChart and will use XYTaskDataset to store the data for the chart


_**Data We Still Need**_

Critical Section Enter Time

Critical Section Exit Time

Thread Sleep Start Time

Thread Sleep Stop Time

Thread CPU Usage (in ActivitySlice)

Thread Memory Usage (in ActivitySlice)


Processor Information (String that returns cpu information [# of cpu cores, clock rate, cpu name]) 

And whatever else seems appropriate to display to the user