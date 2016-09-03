* **PingTimeout**(`TimeSpan`): If not `Timeout.InfiniteTimeSpan`, each connection issue `PING` commands to Redis during idle periods, and if Redis does not present activity for the indicated time, the connection is disconnected (and [it will reconnect automatically](//github.com/vtortola/RedisClient/wiki/Connection-management#individual-connection-management). Default `Timeout.InfiniteTimeSpan`.

* **ReadBufferSize**(`Int32`): Size of the buffer used for reading from the sockets. Default `8192`.

* **WriteBufferSize**(`Int32`): Size of the buffer used for writing to the sockets. Default `8192`.

* **QueuesBoundedCapacity**(`Int32?`): Capacity of the internal queues for pipelining. Default `null` (unbounded).

* **UseExecutionPlanCaching**(`Boolean`): Enables the execution plan caching, which improves performance if [parameter binding](//github.com/vtortola/RedisClient/wiki/Parameter-binding) is used properly. Default `true`.

* **UseNagleAlgorithm**(`Boolean?`): Enables or disables the [Nagle algorithm](https://en.wikipedia.org/wiki/Nagle%27s_algorithm). Default `null` (system default).

* **PreventPingIfActive**(`Boolean`): If the ping is enabled, it avoids sending `PING` commands if there is already activity in the socket. Default `true`.

* **Logger**(`IRedisClientLog`): Allows to pass a logger of type `IRedisClientLog` where the connection activity will be saved. Default `null`.

* **MultiplexPool**(`MultiplexPoolOptions`): Configuration options for the [shared commander and subscriber pools](//github.com/vtortola/RedisClient/wiki/Connection-management#connection-pools).
 * **CommandConnections**(`Int32`): Number of Redis connections in the shared commander pool. Default:`2`.
 * **SubscriptionOptions**(`Int32`): Number of Redis connections in the shared subscriber pool. Default:`2`.

* **ExclusivePool**(`ExclusivePoolOptions`): Configuration options for the [exclusive commander pool](//github.com/vtortola/RedisClient/wiki/Connection-management#exclusive-commander-pool).
 * **Minimum**(`Int32`): Minimum number of Redis connections in the exclusive commander pool. Default:`10`.
 * **Maximum**(`Int32`): Maximum number of Redis connections in the exclusive commander pool. Default:`50`.

* **Procedures**(`ProcedureLoader`): Allows to set the [procedures](//github.com/vtortola/RedisClient/wiki/Procedures) that will be used in Redis. [Read more about procedure management](//github.com/vtortola/RedisClient/wiki/Procedure-management).

* **InitializationCommands**(`List<PreInitializationCommand>`): Allows to add `PreInitializationCommand` that will be executed first in each Redis connection. [Read more about initialization commands](//github.com/vtortola/RedisClient/wiki/Connection-management#individual-connection-management).