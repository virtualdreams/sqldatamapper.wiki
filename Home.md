# Schnellstart

```csharp
using SqlDataMapper;

namespace Demo
{
    class Data
    {
        public int Id { get; set; }
        public string Name { get; set; }
    }

    class Sample
    {
        public void Demo()
        {
            // create a new config object
            var _config = new SqlConfig("configuration.xml");

            // create a context out of the config
            var _context = _config.CreateContext();

            // create a query from configuration
            var _query = _config.CreateQuery("getAllItems");
            
            // run the query on context
            var _result = _context.QueryForObjectList<Data>(_query);
        }
    }
}
```
