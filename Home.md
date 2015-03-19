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

## Konfiguration

```xml
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
    <provider file="./providers.xml" />
    <connection provider="mysql" connectionString="Server=hostname;Database=database;Uid=username;Pwd=password;Pooling=true" />
    <statements>
        <include file="./sql.xml" />
    </statements>
</configuration>
```

```xml
<?xml version="1.0" encoding="utf-8" ?>
<providers>
    <provider 
        id="mysql" 
        assemblyName="MySql.Data" 
        connectionClass="MySql.Data.MySqlClient.MySqlConnection" 
    />
    <provider
        id="mssql2.0"
        assemblyName="System.Data, Version=2.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089"
        connectionClass="System.Data.SqlClient.SqlConnection"
    />
    <provider 
        id="oracle" 
        assemblyName="Devart.Data.Oracle" 
        connectionClass="Devart.Data.Oracle.OracleConnection" 
    />
    <provider 
        id="sqlite3" 
        assemblyName="System.Data.SQLite" 
        connectionClass="System.Data.SQLite.SQLiteConnection" 
    />
</providers>
```

```xml
<?xml version="1.0" encoding="UTF-8"?>
<statements>
    <statement id="getAllItems">
        <![CDATA[
        select
            *
        from
            table
        ]]>
    </statement>
    <statement id="getItem">
        <![CDATA[
        select
            *
        from
            table
        where
            id = @id
        ]]>
    </statement>
    <statement id="updateItem">
        <![CDATA[
        update
            table
        set
            name = @name
        where
            id = @id
        ]]> 
    </statement>
    <statement id="deleteItem">
        <![CDATA[
        delete from
            table
        where
            id = @id
        ]]> 
    </statement>
    <statement id="partSome">
        <![CDATA[
        and name like @term
        and number like @term
        ]]> 
    </statement>
</statements>
```