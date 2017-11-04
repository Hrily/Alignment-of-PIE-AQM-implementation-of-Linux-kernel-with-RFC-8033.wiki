# Differences 

Following are the differences seen so far in *RFC* vs. *Implementation* of PIE:

### Constant updates

+ [x] params->tupdate is set as 30 milliseconds [line 83], the RFC says 15 milliseconds [here](https://tools.ietf.org/html/rfc8033#page-21).
+ [x] vars->burst_time is set as 100 milliseconds [line 95], the RFC says 150 milliseconds [here](https://tools.ietf.org/html/rfc8033#page-21).
+ [x] Change QDELAY_REF -> 15 milliseconds.
+ [x] DQ_THRESHOLD value does not match.

### Changes

+ [x] Autotuning of drop probability has 3 cases in implementation vs. 6 cases in [RFC](https://tools.ietf.org/html/rfc8033#section-4.2).
+ [x] Change weight calculation in [Dequeue Rate Estimation](https://tools.ietf.org/html/rfc8033#section-5.2).

### New Implementations

+ [ ] *Implementation* lacks [Active/Inactive](https://tools.ietf.org/html/rfc8033#section-5.3).
+ [ ] *Implementation* lacks [Derandomization](https://tools.ietf.org/html/rfc8033#section-5.4).


[comment]: # (Done reading till line 135 of Implementation. Increment this comment when updated)
