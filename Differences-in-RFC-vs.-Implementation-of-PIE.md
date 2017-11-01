Following are the differences seen so far in *RFC* vs. *Implementation* of PIE:

+ *Implementation* lacks [Derandomization](https://tools.ietf.org/html/rfc8033#section-5.4).
+ *Implementation* lacks [Cap Drop Adjustment](https://tools.ietf.org/html/rfc8033#section-5.5)
+ params->tupdate is set as 30 milliseconds [line 83], the RFC says 15 milliseconds [here](https://tools.ietf.org/html/rfc8033#page-9)
+ vars->burst_time is set as 100 milliseconds [line 95], the RFC says 150 milliseconds [here](https://tools.ietf.org/html/rfc8033#page-21)


[comment]: # (Done reading till line 135 of Implementation. Increment this comment when updated)