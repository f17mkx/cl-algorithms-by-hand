# Computational linguistics algorithms, written by hand

Five small programs I wrote in the summer term of 2021 for the course "Angewandtes Programmieren in der Computerlinguistik" (Applied Programming in Computational Linguistics, taught by Helmut Schmid) at LMU Munich. Each one implements a classic algorithm from scratch in plain Python. No parsing libraries, no AI tools.

| Folder | Task | How it works |
|---|---|---|
| [01_anagrams_and_compounds](01_anagrams_and_compounds) | Find all anagram sets in a corpus. Split German compound nouns into their parts. | Hashing on the sorted letters of each word. Recursive generator over all possible splits, scored by the geometric mean of word frequencies (Koehn and Knight, 2003). |
| [02_recursive_descent_parser](02_recursive_descent_parser) | Parse and evaluate arithmetic expressions, report syntax errors with a marker at the position of the error. | One method per grammar rule. No `eval`, no regular expressions, no built-in string-to-number conversion. |
| [03_parent_annotation](03_parent_annotation) | Read parse trees in bracket notation, add the parent category to every node, and mark the path between a trace and its filler. | Hand-written recursive tree reader, a `Node` class, recursive output. |
| [04_earley_parser](04_earley_parser) | Decide whether a sentence is grammatical under a context-free grammar. | Earley's algorithm: predict, scan and complete on a chart of dotted rules. |
| [05_letter_tree](05_letter_tree) | Build a letter tree (trie) from a word list and look words up in it. | List of dictionaries, written out and read back as a list of edges. |

## Running the programs

Python 3.8 or newer, standard library only. Every folder has its own README with the task, the command to run and the output you should see.

```
cd 04_earley_parser
python3 earley.py grammar.txt lexicon.txt sentences.txt
```

## Original exercise sheets

The German exercise sheets of the course are in [assignments](assignments), one PDF per folder. They are course material by Helmut Schmid (CIS, LMU Munich) and are included so the tasks can be checked against the code. The folder READMEs summarise each task in English.

## About this repository

- The Python files are exactly as I wrote them in 2021. Comments and messages are partly in German because the course was.
- The course ran in small teams. This repository contains my own solutions.
- The READMEs and the small sample inputs were added in November 2026, with the help of an AI assistant, so that everything runs without the original course corpora. The code itself was not touched.
