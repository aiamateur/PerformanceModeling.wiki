Welcome to the PerformanceModeling wiki!

### Question:
Why is it ensured that ServiceTimeQ* pops the right job?
### Answer:
ServiceTimeQ*  is a First Come First Serve Queue. What comes first queues ahead of what comes later. Hence what comes first leaves first and what comes later leaves later(after first). This means that:  
    * Job i can depart/leave only after Job i-1 departs/leaves  
    * Job i must depart/leave only after Job i+1 departs/leaves  
Therefore Jobs*(which is also a FCFS Queue) must be aligned with ServiceTimeQ*. That is, when Job i leaves through processDeparture*, the job dequeued(popped) by ServiceTimeQ* is also Job i.  
Remember, both serviceTimeQ* and Jobs* are driven by the same event, a process arrival. This means that when a process arrives, it 

### PS: What comes first leaves first, what comes later (after first) queues after first  

### Question:
Why do we need eventID?
### Answer:
We need to index the dictionaries that are recording the Waiting time and Service Time for each job.  


### Question:
Why is ToBeScheduledNextQ required at all? Why not pop/dequeue from Jobs* Queue?  
### Answer:  
We use ToBeScheduledNextQ to get eventID while scheduling service(scheduleService*). If we pop/dequeue from Jobs* Queue during processDeparture*, this scheme will work. However, if we schedule service via processArrival* route(when there are no jobs being serviced, hence the job that arrived just now can be serviced), that will immediately dequeue the job from Jobs* queue, but it should be dequeued/popped only after being serviced and scheduled for departure(when its turn for departure comes basically)


