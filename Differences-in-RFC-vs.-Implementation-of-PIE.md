Following are the differences seen so far in *RFC* vs. *Implementation* of PIE:

+ *Implementation* lacks [Derandomization](https://tools.ietf.org/html/rfc8033#section-5.4).
+ *Implementation* lacks [Cap Drop Adjustment](https://tools.ietf.org/html/rfc8033#section-5.5)
+ params->tupdate is set as 30 milliseconds [line 83], the RFC says 15 milliseconds [here](https://tools.ietf.org/html/rfc8033#page-21)
+ vars->burst_time is set as 100 milliseconds [line 95], the RFC says 150 milliseconds [here](https://tools.ietf.org/html/rfc8033#page-21)
+ In function - pie_qdisc_enqueue() they are not updating q->vars.burst_time, but is done in calculate_prob() , if it satisfies the [condition](https://tools.ietf.org/pdf/rfc8033.pdf#page21) mentioned in RFC. 
  Also burst_time should decrease in calculate_prob(), but is not done in implementation. Instead, it is decreasing in dequeue().
+ Autotuning of drop probability has 3 cases in implementation vs. 6 cases in [RFC](https://tools.ietf.org/html/rfc8033#section-4.2)
+ In implementation [line 406] There is extra condition for exponential decay post congestion i.e. queue length should be zero. [RFC variant](https://tools.ietf.org/html/rfc8033#section-4.2)
+ DQ_THRESHOLD value does not match


[comment]: # (Done reading till line 135 of Implementation. Increment this comment when updated)
[comment]: # (no idea about alpha and beta )