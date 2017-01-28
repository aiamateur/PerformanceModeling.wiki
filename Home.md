Welcome to the PerformanceModeling wiki!

# Question:
Why is it ensured that ServiceJobsQ1 pops the right job?
## Answer:
It is a First Come First Serve Queue. What comes first queues ahead of what comes later. Hence what comes first leaves first and what comes later leaves later(after first). This means that:
    
    * Job i can depart/leave only after Job i-1 departs/leaves
    * Job i must depart/leave only after Job i+1 departs/leaves

### PS: What comes first leaves first, what comes later (after first) queues after first
