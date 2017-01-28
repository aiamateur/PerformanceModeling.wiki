Welcome to the PerformanceModeling wiki!

## Question:
Why is it ensured that ServiceJobsQ1 pops the right job?
### Answer:
ServiceJobsQ1  is a First Come First Serve Queue. What comes first queues ahead of what comes later. Hence what comes first leaves first and what comes later leaves later(after first). This means that:  
    * Job i can depart/leave only after Job i-1 departs/leaves  
    * Job i must depart/leave only after Job i+1 departs/leaves  
Therefore JobsQueue(which is also a FCFS Queue) must be aligned with ServiceJobsQ1. That is, when Job i leaves through processDeparture, the job dequeued(popped) by ServiceJobsQ1 is also Job i.

### PS: What comes first leaves first, what comes later (after first) queues after first  

## Question:
Why do we need eventID?
### Answer:
We need to index the dictionaries that are recording the Waiting time and Service Time.  

## Question:
Why not pop/dequeue from JobsQueue?
### Answer:  
We will get the wrong job in  processDeparture.  

## Question:
Why is ToBeScheduledNextQ required at all? Why not just use the JobsQueue?  
### Answer:  
We use ToBeScheduledNextQ to get eventID. 


