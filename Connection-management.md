**vtortola.RedisClient**  API has to main fundamental pieces:

 * `RedisClient` class handles the connection management. Usually you have one instance across all your AppDomain (or two instances if you have master/slave). It is a thread safe object, that usually is cached for the extend of your application lifetime.

 * `IRedisChannel` interface is used to execute commands. Channels are short lived, cheap to create, non-thread safe objects that represent virtual connections to Redis. Channels provide seamless access to commander and subscriber connections, analyze commands and decide how to route them through the three connection pools (multiplexed, exclusive and subscription).

### Connection pools

The client uses three connection pools:

  * Shared commander pool.
  * Exclusive commander pool.
  * Shared subscriber pool.

#### Shared commander pool
It is a pool of TCP connections that are shared across all channels. When a command needs to be executed, first TCP idle connection or the one with less load is selected to execute the command and handle the result to the caller. Commands from multiple channels can be executed safely through the same TCP connection thanks to [multiplexing](//en.wikipedia.org/wiki/Multiplexing) and [pipelining](//en.wikipedia.org/wiki/Pipeline_(computing)), so **thousands of channels may be operating through a handful of TCP connections seamlessly**.

The shared commander pool is configured through `RedisClientOptions.MultiplexPoolOptions.CommandConnections`, where an integer indicates how many connections you want to keep in the shared commander pool.

[Read more about available options](//github.com/vtortola/RedisClient/wiki/Options).

####Exclusive commander pool
It is a pool of TCP connections from which a connection can be selected for exclusive use, and return it when the use is done. There are situations where some commands, or sequence of commands, require to be executed in a individual connection. Channels are able of identifying these situations, hold a exclusive connection, and return to multiplex mode when done. Situations where an exclusive connection is used are:

   * The use or blocking operations, like `BRPOP`, `BLPOP` and `BRPOPLPUSH`. When the command returns the connection is returned to the exclusive pool.
   * Leaving open a transaction with `MULTI`. When `EXEC` or `DISCARD` is executed, the connection will be returned to the exclusive pool.
   * Leaving open a watch with `WATCH`. When `EXEC`, `DISCARD` or `UNWATCH` is executed, the connection will be returned to the exclusive pool.

Obviously using the exclusive pool is less performant than using the shared pool. The use of [procedures](//github.com/vtortola/RedisClient/wiki/Procedures) is preferred.

The shared commander pool is configured through `RedisClientOptions.ExclusivePoolOptions`, where two integers control the maximum and minimum number of connections you want to have in the shared pool.

[Read more about available options](//github.com/vtortola/RedisClient/wiki/Options).

#### Shared subscriber pool
It is another pool of TCP connections that are shared across all channels like the shared commander pool that also uses [multiplexing](//en.wikipedia.org/wiki/Multiplexing) and [pipelining](//en.wikipedia.org/wiki/Pipeline_(computing)). The statements that contains Redis commands about subscription management are executed in the first TCP idle subscriber connection or the one with less load. The channel holds this subscriber connection as **its assigned subscriber connection** for further subscription commands. Each subscriber connection manages which channels have subscriptions on going and is able to route the `MESSAGE` and `PMESSAGE` messages to the appropriate ones. 

[Read more about subscribing to topics](//github.com/vtortola/RedisClient/wiki/Subscribing).