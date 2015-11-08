Logic adapters determine the logic for how ChatterBot selects a responses to a given input statement.

The logic adapter that your bot uses can be specified by setting the `logic_adapter` parameter to the import path of the logic adapter you want to use. 
```python
chatbot = ChatBot(
    "My ChatterBot",
    logic_adapter="chatterbot.adapters.logic.ClosestMatchAdapter"
)
```

# Closest Match Adapter

```python
"chatterbot.adapters.logic.ClosestMatchAdapter"
```

The `ClosestMatchAdapter` selects a response based on the closest know match to a given statement.

### How it works

The closest match algorithm determines the similarity between the input statement and a set of known statements. For example, there is a 65% similarity between the statements _"where is the post office?"_ and _"looking for the post office"_. The closest match algorithm selects the highest matching known statements and returns a response based on that selection.

# Closest Meaning Adapter

```python
"chatterbot.adapters.logic.ClosestMeaningAdapter"
```

The `ClosestMeaningAdapter` selects a response based on how closely two statements match each other based on the closeness of the synsets of each word in the word matrix formed by both sentences.

### How it works

The closest meaning algorithm uses the [wordnet](http://www.nltk.org/howto/wordnet.html) functionality of [nltk](www.nltk.org) to determine the similarity of two statements based on the path similarity between each token of each statement. This is essentially an evaluation of the closeness of synonyms. The statement that has the closest path similarity of synsets to the input statement is returned.

# Closest SVO Adapter

```python
"chatterbot.adapters.logic.ClosestSVOAdapter"
```

The `ClosestSVOAdapter` identifies and selects a response based on how closely two statements' subject, verb, and object match.

### How it works

The closest SVO adapter algorithm uses regex4dummies' Toolkit() class to identify parts of the sentence. Once parts of the sentence have been identified, the algorithm compares the input to each response, finding the one with the closest matching subject-verb-object triplet.

# Creating a new logic adapter

```python
from chatterbot.adapters.logic import LogicAdapter

class MyLogicAdapter(LogicAdapter):
    def __init__(self, **kwargs):
        """
        The __init__ method is optional.
        If you need to access any of the kwargs that were passed into
        the ChatterBot constructor this is where you can do so.
        (An API key might be an example of a parameter you would want to access here.)
        """

    def get(self, text, statement_list, current_conversation):
        """
        This method will receive the text of the input statement,
        a list of known statements, and the context of the current conversation.

        Establish custom response selection logic here.
        """
        return selected_statement
```