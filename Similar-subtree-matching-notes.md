**Goal:** Given a list of strings, find the most __similar__ matching sequence in a graph data structure.

- The found sequence may have additional strings or strings that are not in the one being searched for.
- An optimal solution will have the greatest number of strings that have a close match in the original sequence, and the fewest number of extraneous strings added.

## Ideas

1. Convert text to stemmed text
2. Compare stemmed strings

A "smarter" comparison algorithm could equate similar sentences by their actual meaning.
For example, sentences such as:

> Have a free sample of this frozen dairy beverage.
> Try a sample of ice cream at no charge.

These two statements have very different text but the same meaning.

## References

- See Algorithms book, page 380
  - Wildcard between each statement?
- Think of a sequence of strings in the graph as one long string?
- Tries data structure