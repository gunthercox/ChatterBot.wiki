ChatterBot uses adapter modules to control the behavior of specific types of tasks. There are three distinct types of adapters that ChatterBot uses, these are [storage adapters](#storage-adapters), IO adapters, and logic adapters.

## Storage adapters

Storage adapters provide an interface that allows ChatterBot to connect to different storage backends.

### `JsonDatabaseAdapter`

```
"chatterbot.adapters.storage.JsonDatabaseAdapter"
```

The JSON Database adapter requires an additional parameter (`database`) to be
passed to the ChatterBot constructor. This storage adapter uses a local file
database so this parameter is needed to specify the location of the file.

### `MongoDatabaseAdapter`

```
"chatterbot.adapters.storage.MongoDatabaseAdapter"
```

The MongoDB Database adapter requires an additional parameter (`database`) to be
passed to the ChatterBot constructor. This value will be the name of the database
you choose to connect to.