Logic adapters determine how ChatterBot selects responses to input statements.

### `ClosestMatchAdapter`

```
"chatterbot.adapters.logic.ClosestMatchAdapter"
```

The `ClosestMatchAdapter` selects a response based on the closest know match to a given statement.

### `ClosestMeaningAdapter`

```
"chatterbot.adapters.logic.ClosestMeaningAdapter"
```

The `ClosestMeaningAdapter` selects a response based on how closely two statements match each other based on the closeness of the synsets of each word in the word matrix formed by both sentences.

For this adapter to work you will need to install NLTK.
This can be done by running the command
```
pip install nltk
```