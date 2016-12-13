# Specification status


This document is currently a work-in-progress. The specification for the future format of ChatterBot's corpus data files is still in the process of being researched.


# Design goals


The format for the ChatterBot dialog corpus should be flexible enough that it can accommodate the addition of new fields in the future while remaining backwards compatible with older versions of the corpus that still lack those fields.


# File extension


- Each corpus file should end with the `.corpus.json` file extension.


# JSON schema


```json
{
    "conversations": [
        [
            {"text": "Hello, how are you doing today?"},
            {"text": "I am doing well, thank you."}
        ],
        [
            {"text": "I cannot find my keys."},
            {"text": "Where was the last place you remember having them?"}
        ]
    ]
}
```
* Responses are indicated by consecutive statements in each list.

## Required attributes

- text: The text of each statement

## Optional attributes

- datetime: The datetime that the statement was spoken at.

# References


1. https://www.cs.cornell.edu/~cristian/Cornell_Movie-Dialogs_Corpus.html
2. https://github.com/rkadlec/ubuntu-ranking-dataset-creator