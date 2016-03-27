IO adapters allow ChatterBot to communicate through various interfaces. New IO adapters can be created to allow ChatterBot to communicate through almost anything including web APIs and even hardware.

The IO adapter that your bot uses can be specified by setting the `io_adapter` parameter to the import path of the IO adapter you want to use. 
```python
chatbot = ChatBot(
    "My ChatterBot",
    io_adapter="chatterbot.adapters.io.TerminalAdapter"
)
```

# Using Multiple IO Adapters
It is possible to enter any number of io adapters for your bot to use. If multiple adapters are used, then the bot will output responses to all adapters, and will take input from the first adapter passed.

Note the change of parameter from io_adapter to io_adapters.

```python
bot = ChatBot(
    "My ChatterBot",
    io_adapters=[
        "chatterbot.adapters.io.TerminalAdapter",
        "chatterbot.adapters.io.JsonAdapter"
    ]
)
```

In this case, the "chatterbot.adapters.io.TerminalAdapter" will take input, and the response will be passed to both adapters.

# Terminal Adapter

```python
"chatterbot.adapters.io.TerminalAdapter"
```

The terminal adapter allows the ChatterBot to communicate with you through your terminal.

# Json Adapter

```python
"chatterbot.adapters.io.JsonAdapter"
```

The json adapter allow ChatterBot to serialize and deserialize data in json format.
This is particularly useful when working with web based APIs which represent data in this format.

# No Output Adapter

```python
"chatterbot.adapters.io.NoOutputAdapter"
```

This is a basic adapter that reads a user's input from the terminal, and returns the text value of the chat bot's response.

# Speech recognition and speech synthesis

Check out the [`chatterbot-voice`](https://github.com/gunthercox/chatterbot-voice) module for more information on how to make your chat bot interact verbally with others.

# Creating a new IO adapter

It should be possible to create an IO adapter to allow your chat bot to interact with the world through nearly any endpoint.
```
from chatterbot.adapters.io import IOAdapter

class MyIOAdapter(IOAdapter):
    def __init__(self, **kwargs):
        """
        The __init__ method is optional.
        If you need to access any of the kwargs that were passed into
        the ChatterBot constructor this is where you can do so.
        (An API key might be an example of a parameter you would want to access here.)
        """

    def process_input(self):
        """
        Returns data retrieved from the input source.
        """

    def process_response(self, input_value):
        """
        Takes an input value.
        Returns an output value.
        """
```