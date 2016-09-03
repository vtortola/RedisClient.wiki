Although is possible to use RedisClient composing strings dynamically, it is unrecommended. Providing command templates will increase the performance since then the command execution plan can be cached.

Parameter binding works passing an object which properties will be bind to the command parameters, identified by a starting '@'. Supported property types are:

## Simple binding

 * [Integral types](https://msdn.microsoft.com/en-us/library/exx3b86w(v=vs.80).aspx).
 * `String`.
 * `DateTime`.
 * Enums.
 * Collections (`IEnumerable<>`) of the already cited. 

### Integral types

Values are formatted and parsed according to Redis, so for example independently of which culture is your system running, `Double` values will be formatted without number group separator and with dot as the decimal symbol.
```cs
channel.Execute("incrbyfloat mykey @value", new { value = 3.52D });
``` 

### Strings
`Strings` are saved as is in UTF8.
```cs
channel.Execute("setex @url @seconds @html", 
                new { url = "cache:" + Request.Url.RawUrl, seconds = 20, html = response });
``` 

### DateTime
`DateTime` values are serialized using [`.ToBinary()`](//msdn.microsoft.com/en-us/library/system.datetime.tobinary(v=vs.110).aspx) and deserialized using [`.FromBinary()`](//msdn.microsoft.com/en-us/library/system.datetime.frombinary(v=vs.110).aspx). This way the Kind info is also preserved.
```cs
channel.Execute("hset mykey @field @value", new { field = "ModifiedOn", value = DateTime.Now });
``` 

### Enums
When working with enums as parameters, **RedisClient** works with the underlying type and not with the string representation.
```cs
channel.Execute("hset mykey @field @value", new { field = "Status", value = Status.Closed });
``` 

### Collections
Any `IEnumerable<>` of the already cited types is supported. Collection items are sequenced.
```cs
channel.Execute("sadd @setKey @data",
                new { setKey = "myset", data = new [] { "a", "b", "c" } })
                .ConfigureAwait(false);
``` 
This command will save the values "a", "b" and "c" as part of the set named `mySet`.

## Advanced binding

Object's properties, `IEnumerable<Tuple<,>>` and `IEnumerable<KeyValuePair<,>>` can be sequenced with the `Parameter` helper. This is handy for example saving objects as hashes:
```cs
using (var channel = _client.CreateChannel())
{
    await channel.ExecuteAsync("hmset myObject @data",
                               new { data = Parameter.SequenceProperties(myObjectInstance))
                               .ConfigureAwait(false);
}
```