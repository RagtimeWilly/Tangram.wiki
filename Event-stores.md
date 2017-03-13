## Using an event store

The event store in Tangram is based on a simple [interface ](https://github.com/RagtimeWilly/Tangram/blob/master/src/Tangram/IEventStore.cs) that only contains methods for saving and loading aggregates.

Any aggregate you wish to save or load must implement the `IAggregate` interface included in the library (see [creating an aggregate](https://github.com/RagtimeWilly/Tangram/wiki/Creating-an-aggregate) for more information).

If you wish to make use of snapshotting to reduce loading time the aggregate must implement the `ISnapshotAggregate` interface (see [using snapshots](https://github.com/RagtimeWilly/Tangram/wiki/Using-snapshots) for more information).

### Saving

To save any uncommitted events simply call:

`_eventStore.Save(aggregate);`

Or with snapshotting:

`_eventStore.Save<TAggregate, TAggregateSnapshot>(aggregate);`

### Loading

To load an aggregate call:

`_eventStore.GetById<TAggregate>(id);`

Or with snapshotting:

`_eventStore.GetById<TAggregate, TAggregateSnapshot>(id);`

There are currently two implementations available for use.

## SQL Server

A Sql implementation is available on by downloading the package:

`PM> Install-Package Tangram.Sql`

This event store requires a database with event and snapshot tables with the following columns:

```
 - AggregateId (PK, VARCHAR(36), NOT NULL)
 - Version (PK, INT, NOT NULL)
 - UpdatedAtUtc (DATETIME, NOT NULL)
 - Type (VARCHAR(2500), NOT NULL)
 - Payload (VARCHAR(MAX), NOT NULL)
```

To create an instance of the event store you must provide an implementation of `IConnectionFactory`, `ISqlEventStoreConfiguration` and an `ISerializer`. 

An `ISqlEventStoreConfiguration` must include:

* **ConnectionString:** A valid connection string
* **EventsTableName:** The name of the table in the database used to store events
* **SnapshotsTableName:** The name of the table in the database used to store snapshots

There is a default implementation of the `ConnectionFactory` provided in the library which just requires a valid `ISqlEventStoreConfiguration`. And there is a JSON serializer available for use through the `Tangram.Json` package.

### Creating a Sql event store

```
var evtStoreConfig = new SqlEventStoreConfiguration()
{
    ConnectionString = ConfigurationManager.ConnectionStrings["Tangram:SqlConnectionString"].ToString(),
    EventsTableName = "events",
    SnapshotsTableName = "snapshots"
};

var sqlEventStore = new SqlEventStore(new ConnectionFactory(evtStoreConfig), evtStoreConfig, new JsonSerializer());
```

You can also provide a snapshot frequency value if you wish to use snaphotting:

```
var snapshotFrequency = 10;
var sqlEventStore = new SqlEventStore(new ConnectionFactory(evtStoreConfig), evtStoreConfig, new JsonSerializer(), snapshotFrequency);
```
## Redis

A Redis implementation is available by downloading the package:

`PM> Install-Package Tangram.Redis`

To create an instance of the event store you must provide an implementation of `IRedisConnectionManager` and an `ISerializer`. 

There is a default implementation of the `RedisConnectionManager` provided in the library which just requires a valid connection string. And there is a JSON serializer available for use through the `Tangram.Json` package.

### Creating a Redis event store

`var eventStore = new RedisEventStore(new RedisConnectionManager(_redisConnectionString), new JsonSerializer());`

You can also provide a snapshot frequency value if you wish to use snaphotting:

```
var snapshotFrequency = 10;
var eventStore = new RedisEventStore(new RedisConnectionManager(_redisConnectionString), new JsonSerializer(), snapshotFrequency);
```
