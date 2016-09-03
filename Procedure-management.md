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
 ```

### Bulk loading
```cs
var options = new RedisClientOptions();
using ( var reader = new StreamReader(filePath))
    options.Procedures.Load(reader);
 ```

### Loading from embedded resources
It is possible to pass an assembly and load all the embedded resources with a particular extension as procedures.
```cs
var options = new RedisClientOptions();
options.Procedures.LoadFromAssembly(Assembly.GetExecutingAssembly(), ".rcproc");
```