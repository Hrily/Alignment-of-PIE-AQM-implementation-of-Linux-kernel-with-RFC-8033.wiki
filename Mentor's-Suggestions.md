Following suggestion were made by mentor:

+ Look into `Qdisc_ops` in `shc_pie.c`. It's the interface for AQM.
+ Look into `sch_api.c` for more information on the interface.
+ Learn about compiling and installing linux kernel
+ Find how linux handles Events for AQM.

### Why we need to CAP drop probability while TCP slow-start

In slow-start, window size is increased exponentially (1, 2, 4, 8, ...). So queue size increases exponentially. But this should not be mistaken with congestion, and so we need to cap drop probability.

### ECN - Explicit Congestion Notification

When both sender and receiver are ECN capable, they can themselves handle the data rates. So we should not interfere by dropping ECN capable packets unnecessarily. Instead mark ECN packets in case of congestion.

[comment]: # (Update this page whenever any of us get suggestions from Instructor/Mentor)