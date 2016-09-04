A rough performance comparison application that can be found [here](//github.com/vtortola/RedisClient/tree/master/TestApplications/PerformanceComparison), compares **vtortola.RedisClient** to other two .NET Redis clients. The test has been done in a Intel Xeon ES1660 v3 3GHz with 32Gb of RAM and Redis for Windows (I will update with Redis Linux when I can).

> **Note:**: I am not completely sure of the configuration parameters I have used in the other two. If you know a better way of configuring them to be faster, please let me know.

The test measures how long does it take to execute 1000 times the following operation:
```
MULTI
INCR <Key>
SET <OtherKey> <Value>
HMSET <Anotherkey> <Member1> <Value1> <Member2> <Value2>
EXEC
```
It tries with 10, 25, 50, 100, 200 and 500 concurrent users. For each user amount it tries 10 times, and it selects the minimal, considering that one the fastest the component can go (averaged times did not change much the shape of the graph).

<img style="display:block" src="http://vtortola.github.io/redisclientperf.png?what">

The objective of this test is not to figure out which is faster, but just to check if **vtortola.RedisClient** has an acceptable performance.