**SimpleQA** is a proof of concept of a _Q&A_ site, inspired by the example provided in the book [Redis in Action](//amzn.com/1617290858), and also <strike>a poor imitation of</strike> inspired by [StackExchange](//stackexchange.com/) sites.

> This app is still in development process. I develop this application to learn Redis myself and try different things, so you may find parts that need more work than others.

Its purpose is to test **vtortola.RedisClient** in diverse scenarios in a web application, like:
 * Leaderboard.
 * Pagination.
 * Session validation.
 * Tag driven taxonomy.
 * Auto-complete inputs.
 * Editable content.
 * Push notifications via websockets.

Because this is just a proof of concept, the app totally lacks a business/domain layer and all is centered around getting data in and out of Redis with RedisClient.

The app has two main block types:
 * `IModelBuilder<TRequest,TModel>`: to build the view models that are used in MVC to render the views. They are read only operations, and in a production system using CQRS they may look as they look in this demo. Essentially they just go to the read database and gets the data that is going to be used to render views.
 * `ICommandExecuter<TCommand, TResult>`: to cause changes in the data. They are read/write operations, and in a production system **WON'T** look like the ones in this demo. Usually this changes are executed in another type of database directly or indirectly (eg: through an event store) and later on those changes are replicated to Redis. However, for the sake of simplicity the changes are executed directly in Redis.

### Screenshots

<a target="_blank" href="http://vtortola.github.io/SimpleQA/Home.png"><img src="http://vtortola.github.io/SimpleQA/Home.png" width="600" /></a> 

<a target="_blank" href="http://vtortola.github.io/SimpleQA/HomeTag.png"><img src="http://vtortola.github.io/SimpleQA/HomeTag.png" width="600" /></a>

<a target="_blank" href="http://vtortola.github.io/SimpleQA/Question.png"><img src="http://vtortola.github.io/SimpleQA/Question.png" width="600" /></a>

<a target="_blank" href="http://vtortola.github.io/SimpleQA/Post.png"><img src="http://vtortola.github.io/SimpleQA/Post.png" width="600" /></a>

<a target="_blank" href="http://vtortola.github.io/SimpleQA/Push.png"><img src="http://vtortola.github.io/SimpleQA/Push.png" width="600" /></a>

[Source code is located here](//github.com/vtortola/RedisClient/tree/master/TestApplications/SimpleQA). A [helper application](//github.com/vtortola/RedisClient/tree/master/TestApplications/SimpleQA/StackExchangeDumpLoader) to upload [StackExchange data dumps](https://archive.org/details/stackexchange) into **SimpleQA** is also available. Please note that the purpose of this helper application is to put some data to play with in **SimpleQA**, not to upload a dump of 500Mb. A small data dump like [crafts.stackexchange.com.7z](https://archive.org/download/stackexchange/crafts.stackexchange.com.7z) will do.

