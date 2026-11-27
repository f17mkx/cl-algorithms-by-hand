# 04 Earley parser

## Task

Write an Earley parser that reads a context-free grammar and a lexicon, then reads tokenised sentences, one per line, and prints for each whether it is grammatical. The grammar may be ambiguous and left-recursive (`NP -> NP PP`), which is exactly the case a simple top-down parser cannot handle.

The parser has four operations:

- `scan` reads the next word, looks up its parts of speech and enters them into the chart.
- `predict` is called with a non-terminal and a position and enters every rule that can build this non-terminal, with the dot at the start.
- `complete` is called when a constituent has been found and moves the dot forward in every chart entry that was waiting for it.
- `add` enters a dotted rule into the chart unless it is already there, and triggers `predict` or `complete` depending on what follows the dot.

## How it works

`earley.py` has a class `Parser`. Grammar and lexicon are dictionaries, so all rules for a non-terminal and all tags for a word are found without searching. The chart is a list with one entry per position in the sentence. A chart item is a named tuple of left-hand side, right-hand side, dot position and start position. A sentence is grammatical if the last chart entry contains a finished `S`.

`grammar.txt` and `lexicon.txt` are the small example files from the course.

## Run

```
python3 earley.py grammar.txt lexicon.txt sentences.txt
```

`sentences.txt` (added in 2026) contains four sentences:

```
I saw the man on the hill with the telescope
the girl saw a man
saw the the man
I saw the dog
```

Output, one verdict per sentence. The last sentence also triggers `unknown word: dog` on stderr:

```
the sentence is grammatical
the sentence is grammatical
the sentence is not grammatical
the sentence is not grammatical
```

## Profiling

The exercise also asked where the parser spends its time on long, highly ambiguous sentences ("I saw the man on the hill on the hill on the hill ..."). `cProfile_results` is my profiler run from 2021 with a short note on the result: the program spends most of its time in `add`.
