Logic adapters determine the logic for how ChatterBot selects a responses to a given input statement.

The logic adapter that your bot uses can be specified by setting the `logic_adapter` parameter to the import path of the logic adapter you want to use. 
```python
chatbot = ChatBot(
    "My ChatterBot",
    logic_adapter="chatterbot.adapters.logic.ClosestMatchAdapter",
    database="../database.db"
)
```

### `ClosestMatchAdapter`

```python
"chatterbot.adapters.logic.ClosestMatchAdapter"
```

The `ClosestMatchAdapter` selects a response based on the closest know match to a given statement.

### `ClosestMeaningAdapter`

```python
"chatterbot.adapters.logic.ClosestMeaningAdapter"
```

The `ClosestMeaningAdapter` selects a response based on how closely two statements match each other based on the closeness of the synsets of each word in the word matrix formed by both sentences.

For this adapter to work you will need to install NLTK.
This can be done by running the command
```bash
pip install nltk
```