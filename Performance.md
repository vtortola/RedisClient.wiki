A performance comparison application that can be found [here](//github.com/vtortola/RedisClient/tree/master/TestApplications/PerformanceComparison), compares **vtortola.RedisClient** to other two .NET Redis clients. 

Test machines:
 - Server: Intel Xeon with Redis 3.2.3 on Debian 8.
 - Client: Intel Core i7 with Windows 8.1.
 - Network: 1Gb switched.


The objective of these tests is not to figure out which is faster, but just to check if **vtortola.RedisClient** has an acceptable performance. Tests results may vary depending on network configurations, latency, etc... Also each client may perform better than the others in particular scenarios.

> **Note:**: I configured the clients to the best I could. If you know any other configuration please let me know.

### Single command test
The objective of this test is to check the performance running single commands.

<img src="http://vtortola.github.io/RCPerf/single.png">

In this test, each thread executes the following routine 10000 times:
```
INCR <Key>
```
The test is run with 10, 25, 50, 75 and 100 concurrent threads.

### Pipelined reads test
The objective of this test is to check the performance of running multiple Redis commands at the same time to get multiple data elements.

<img src="http://vtortola.github.io/RCPerf/pipeline.png">

In this test, each thread executes the following routine 10000 times:
```
SMEMBERS <Key>
SMEMBERS <Key2>
GET <Key3>
```
`<Key>` and `<Key2>` have been prepopulated with 10 values each, and `<Key3>` contains the string `this is a test`.
The test is run with 10, 25, 50, 75 and 100 concurrent threads. 

### Transaction test
The objective of this test is to check the performance running multiple commands as a transaction.

<img src="http://vtortola.github.io/RCPerf/transactions.png">

In this test, each thread executes the following routine 10000 times:
```
MULTI
INCR <Key>
SET <OtherKey> <Value>
HMSET <Anotherkey> <Member1> <Value1> <Member2> <Value2>
EXEC
```
The test is run with 10, 25, 50, 75 and 100 concurrent threads. 



