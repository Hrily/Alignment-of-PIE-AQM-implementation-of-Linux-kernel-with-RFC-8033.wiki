Following are the differences seen so far in *RFC* vs. *Implementation* of PIE:

+ params->tupdate is set as 30 milliseconds [line 83], the RFC says 15 milliseconds [here](https://tools.ietf.org/html/rfc8033#page-21)
+ vars->burst_time is set as 100 milliseconds [line 95], the RFC says 150 milliseconds [here](https://tools.ietf.org/html/rfc8033#page-21)
+ QDELAY_REF -> 20 milliseconds
+ Autotuning of drop probability has 3 cases in implementation vs. 6 cases in [RFC](https://tools.ietf.org/html/rfc8033#section-4.2)
+ drop_prob extra conditions [First four conditions]
+ update_drop_prob() function
+ DQ_THRESHOLD value does not match
+ PIE_SCALE value does not match
+ Change and understand weight calculation
+ Active/Inactive - Check it
+ *Implementation* lacks [Derandomization](https://tools.ietf.org/html/rfc8033#section-5.4).


[comment]: # (Done reading till line 135 of Implementation. Increment this comment when updated)
