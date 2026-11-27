# 05 Letter tree (trie)

## Task

1. `build-tree.py`: read a word list and turn it into a letter tree. Every edge is labelled with one letter, and no node may have two outgoing edges with the same letter. A space is appended to every word as an end marker, so that a word can be a prefix of another word. The tree is written to stdout as a list of edges: start node, letter, target node, separated by tabs. The root has index 0.
2. `lookup.py`: read the tree back from that file, then read words from a second file and print for each whether it is in the tree.

## How it works

The tree is a list of dictionaries. Each dictionary is one node and maps a letter to the index of the child node. `build-tree.py` inserts each word recursively, letter by letter. `lookup.py` rebuilds the same structure from the edge list and follows the edges for every query word.

## Run

```
python3 build-tree.py wordlist.txt > tree
python3 lookup.py tree queries.txt
```

`wordlist.txt` holds the three words from the exercise sheet (reitet, reicht, riecht). Output of the lookup:

```
reicht 
known
reich 
unknown
riecht 
known
rot 
unknown
```

`reich` is unknown although it is a prefix of `reicht`: that is what the end marker is for.

The two sample files were added in 2026. The course used a list of 100,000 German words.
