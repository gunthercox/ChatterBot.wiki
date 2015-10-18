IO adapters allow ChatterBot to communicate through various interfaces. New IO adapters can be created to allow ChatterBot to communicate through almost anything including web APIs and even hardware.

The IO adapter that your bot uses can be specified by setting the `io_adapter` parameter to the import path of the IO adapter you want to use. 
```python
chatbot = ChatBot(
    "My ChatterBot",
    io_adapter="chatterbot.adapters.io.TerminalAdapter",
    database="../database.db"
)
```

## Terminal Adapter

```python
"chatterbot.adapters.io.TerminalAdapter"
```

The terminal adapter allows the ChatterBot to communicate with you through your terminal.

## Json Adapter

```python
"chatterbot.adapters.io.JsonAdapter"
```

The json adapter allow ChatterBot to serialize and deserialize data in json format.
This is particularly useful when working with web based APIs which represent data in this format.

## No Output Adapter

```python
"chatterbot.adapters.io.NoOutputAdapter"
```

This is a basic adapter that reads a user's input from the terminal, and returns the text value of the chat bot's response.