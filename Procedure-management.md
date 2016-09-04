Procedures are loaded in the configuration, and they are automatically deployed to Redis when connecting the first time. If the connection is lost, the Redis connection automatically re-check again if the scripts are deployed, and deploy them otherwise.

The loader accepts a `TextReader` that may contain one or many [procedures](//github.com/vtortola/RedisClient/wiki/Procedures).

### Simple loading
```cs
var options = new RedisClientOptions();
options
  .Procedures
  .Load(new StringReader(@"
     proc Sum(a, b)
       return a + b
     endproc"));
var client = new RedisClient(new IPEndPoint(IPAddress.Loopback, 6379), options);
 ```

### Bulk loading
Multiple procedures can be uploaded from the same `TextReader`.
```cs
var options = new RedisClientOptions();
using ( var reader = new StreamReader(filePath))
    options.Procedures.Load(reader);
var client = new RedisClient(new IPEndPoint(IPAddress.Loopback, 6379), options);
 ```

[Example of multiple procedures in a file in SimpleQA](//github.com/vtortola/RedisClient/blob/master/TestApplications/SimpleQA/SimpleQA.RedisCommands/CommandExecuter/Question/Procedures/QuestionCreateProcedures.rcproc).

### Loading from embedded resources
It is possible to pass an assembly and load all the embedded resources with a particular extension as procedures.
```cs
var options = new RedisClientOptions();
options.Procedures.LoadFromAssembly(Assembly.GetExecutingAssembly(), ".rcproc");
var client = new RedisClient(new IPEndPoint(IPAddress.Loopback, 6379), options);
```