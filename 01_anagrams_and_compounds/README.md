# 01 Anagrams and compound splitting

## Task

Input is a tagged corpus with one token per line: word, part-of-speech tag and lemma, separated by tabs. The course used a 10-million-token newspaper corpus.

1. `anagramme.py`: read all words that consist of letters only and print every set of anagrams (Lampe, Palme, Ampel). The solution has to run in linear time.
2. `split-compounds.py`: split German compound nouns with the method of Koehn and Knight (2003). Try every way of cutting a noun into known words of at least three letters, allow the linking element "s" between parts (Arbeit-s-amt), score each split by the geometric mean of the corpus frequencies of its parts, and print the best one.

## How it works

- Anagrams: every word is stored in a dictionary under its sorted, lower-cased letters. Words that share a key are anagrams of each other. One pass over the corpus.
- Compounds: a recursive generator walks through the word and yields every complete split. The unsplit word competes with its splits, so a compound is only split when its parts are more frequent than the compound itself.

## Run

```
python3 anagramme.py sample.tagged
python3 split-compounds.py sample.tagged
```

Output (the order of words within an anagram line can vary):

```
lampe ampel palme
stern ernst
```

```
Arbeitsamt 4.9 Arbeit Amt
Haustür 3.9 Haus Tür
Stammtisch 2.8 Stamm Tisch
Kindergarten 3.5 Kinder Garten
```

`sample.tagged` is a tiny hand-made corpus in the same format as the course data. It was added in 2026 so the programs can be run without the original corpus.
