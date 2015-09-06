## Create a new chat bot
```
from chatterbot import ChatBot
chatbot = ChatBot("Ron Obvious")
```
**Note:** The only required parameter for the `ChatBot` is a name. This can be any anything you want.

## Training
After creating a new ChatterBot instance it is also possible to train the bot. Training is a good way to ensure that the bot starts off with knowledge about specific responses. The current training method takes a list of statements that represent a conversation.

**Note:** Training is not required but it is recommended.

```
conversation = [
    "Hello",
    "Hi there!",
    "How are you doing?",
    "I'm doing great.",
    "That is good to hear",
    "Thank you.",
    "You're welcome."
]

chatbot.train(conversation)
```

## Get a response

```
response = chatbot.get_response("Good morning!")
print(response)
```

## Read only mode

Your ChatterBot will learn based on each new input statement it receives.
If you want to disable this learning feature after your bot has been trained, you can set `read_only=True` as a parameter when initializing the bot.

```
chatbot = ChatBot("Johnny Five", read_only=True)
```

# Adapters

ChatterBot uses adapters to handle three types of operations. All adapters for
ChatterBot fall into one of three categories: **storage**, **io**, and **logic**.

By default, ChatterBot uses the `JsonDatabaseAdapter` adapter for storage,
the `ClosestMatchAdapter` for logic, and the `TerminalAdapter` for IO.

Each adapter can be set by passing in the dot-notated import path to the constructor.

```
bot = ChatBot("My ChatterBot",
    storage_adapter="chatterbot.adapters.storage.JsonDatabaseAdapter",
    logic_adapter="chatterbot.adapters.logic.ClosestMatchAdapter",
    io_adapter="chatterbot.adapters.io.TerminalAdapter",
    database="../database.db")
```

## Storage adapters

Storage adapters allow ChatterBot to connect to connect to any type of storage
backend.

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

## IO adapters

IO adapters allow ChatterBot to communicate through various interfaces. The
default io adapter uses the terminal to communicate with the user.

### `TerminalAdapter`

```
"chatterbot.adapters.io.TerminalAdapter"
```

The terminal adapter allows the ChatterBot to communicate with you through your terminal.

### `JsonAdapter`

```
"chatterbot.adapters.io.JsonAdapter"
```

The json adapter allow ChatterBot to serialize and deserialize data in json format.
This is particularly useful when working with web based APIs which represent data in this format.

## Logic adapters

Logic adapters determine how ChatterBot selects responses to input statements.

### `ClosestMatchAdapter`

```
"chatterbot.adapters.logic.ClosestMatchAdapter"
```

The `ClosestMatchAdapter` selects a response based on the closest know match to a
given statement.