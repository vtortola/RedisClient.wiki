**SimpleQA** is a proof of concept of a _Q&A_ site using [procecures](//github.com/vtortola/RedisClient/wiki/Procedures). It based on the example provided in the book [Redis in Action](//amzn.com/1617290858), and also <strike>a poor imitation of</strike> inspired by [StackExchange](//stackexchange.com/) sites.

> This app is in development process. I develop this application to learn Redis myself and try different things.

Its purpose is to test **vtortola.RedisClient**'s procedures in diverse scenarios in a web application, like:
 * Leaderboard.
 * Pagination.
 * Session validation.
 * Tag driven taxonomy.
 * Auto-complete inputs.
 * Editable content.
 * Push notifications via websockets.

Because this is just a proof of concept, the app totally lacks a business/domain layer and all is centered around getting data in and out of Redis with RedisClient.

The app is divided in read and write controllers:
 * Read controllers use `IModelBuilder<TRequest,TModel>`: to build the view models that are used in MVC to render the views. They are read only operations, and in a production system using CQRS they **may** look as they look in this demo. Essentially they just go to the read database (in this case, Redis) and gets the data that is going to be used to render views.
 * Write controllers use `ICommandExecuter<TCommand, TResult>`: to cause changes in the data. They are read/write operations, and in a production system **WON'T** look like the ones in this demo. Usually this changes are executed in another type of database directly or indirectly (eg: through an event store) and later on those changes are replicated to Redis, directly or indirectly. However, for the sake of simplicity the changes are executed directly in Redis.

In big web applications, data maybe inserted in Redis on demand as a cache, giving it a expire time. For sake of simplicity, this POC assumes the data in Redis is not transient.

The [key names used in SimpleQA](//github.com/vtortola/RedisClient/blob/master/TestApplications/SimpleQA/SimpleQAModel.txt) using [hashtags](http://redis.io/topics/cluster-spec#keys-hash-tags) thinking in the upcoming [Redis Cluster](http://redis.io/topics/cluster-spec) support in vtortola.RedisClient.

[Source code is located here](//github.com/vtortola/RedisClient/tree/master/TestApplications/SimpleQA). A [helper application](//github.com/vtortola/RedisClient/tree/master/TestApplications/SimpleQA/StackExchangeDumpLoader) to upload [StackExchange data dumps](https://archive.org/details/stackexchange) into **SimpleQA** is also available. Please note that the purpose of this helper application is to put some data to play with in **SimpleQA**, not to upload a dump of 500Mb. A small data dump like [crafts.stackexchange.com.7z](https://archive.org/download/stackexchange/crafts.stackexchange.com.7z) will do.

### Screenshots

<a target="_blank" href="http://vtortola.github.io/SimpleQA/Home.png"><img src="http://vtortola.github.io/SimpleQA/Home.png" width="600" /></a> 

<a target="_blank" href="http://vtortola.github.io/SimpleQA/HomeTag.png"><img src="http://vtortola.github.io/SimpleQA/HomeTag.png" width="600" /></a>

<a target="_blank" href="http://vtortola.github.io/SimpleQA/Question.png"><img src="http://vtortola.github.io/SimpleQA/Question.png" width="600" /></a>

<a target="_blank" href="http://vtortola.github.io/SimpleQA/Post.png"><img src="http://vtortola.github.io/SimpleQA/Post.png" width="600" /></a>

<a target="_blank" href="http://vtortola.github.io/SimpleQA/Push.png"><img src="http://vtortola.github.io/SimpleQA/Push.png" width="600" /></a>



