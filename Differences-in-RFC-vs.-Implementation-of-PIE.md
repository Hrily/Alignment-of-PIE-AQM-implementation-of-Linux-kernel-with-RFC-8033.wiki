Following are the differences seen so far in *RFC* vs. *Implementation* of PIE:

+ *Implementation* lacks [Derandomization](https://tools.ietf.org/html/rfc8033#section-5.4).
+ *Implementation* lacks [Cap Drop Adjustment](https://tools.ietf.org/html/rfc8033#section-5.5)
+ params->tupdate is set as 30 milliseconds [line 83], the RFC says 15 milliseconds [here](https://tools.ietf.org/html/rfc8033#page-21)
+ vars->burst_time is set as 100 milliseconds [line 95], the RFC says 150 milliseconds [here](https://tools.ietf.org/html/rfc8033#page-21)
+ In function - pie_qdisc_enqueue() they are not updating q->vars.burst_time, if it satisfies the [condition](https://tools.ietf.org/pdf/rfc8033.pdf#page21) mentioned in RFC. 

[comment]: # (Done reading till line 135 of Implementation. Increment this comment when updated)
[comment]: # (no idea about alpha and beta )