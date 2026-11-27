# 03 Parent annotation of parse trees

## Task

Read one parse tree per line in bracket notation and print it again with two kinds of annotation.

1. Parent annotation: every node gets the category of its parent appended. The root gets `NONE`.

   ```
   in:  (S (NP (DT This)) (VP (VBZ is) (NP (DT a) (NN sentence))))
   out: (S-NONE (NP-S (DT-NP This)) (VP-S (VBZ-VP is) (NP-VP (DT-NP a) (NN-NP sentence))))
   ```

2. Trace features: in treebanks a moved phrase (the filler, for example `WHADVP-1`) is linked by an index to the empty position it came from (the trace, `*T*-1`). Every node on the path between the two is marked with the category of the filler: `/` on the side of the trace, `\` on the side of the filler.

   ```
   in:  (SBARQ (WHADVP-1 (WRB Where)) (SQ (VBZ is) (NP (DT the) (NN man)) (ADVP *T*-1)))
   out: (SBARQ-NONE (WHADVP-SBARQ\WHADVP (WRB-WHADVP Where)) (SQ-SBARQ/WHADVP (VBZ-SQ is) (NP-SQ (DT-NP the) (NN-NP man)) (ADVP-SQ/WHADVP *T*)))
   ```

No tree library was allowed for reading the input. Format errors have to be reported with the rest of the string from the position of the error, and the program then continues with the next line.

## How it works

`annotate.py` defines a class `Node`. Its constructor reads the bracket string recursively, the same way the recursive-descent parser in folder 02 reads expressions, and builds the tree. `__str__` walks the tree and prints it with the annotations.

## Run

```
python3 annotate.py trees.txt
```

`trees.txt` contains the two examples above and three variations, two of them malformed on purpose (a stray space inside a word, a trace without a filler). Output:

```
(S-NONE (NP-S (DT-NP This)) (VP-S (VBZ-VP is) (NP-VP (DT-NP a) (NN-NP sentence))))
(SBARQ-NONE (WHADVP-SBARQ\WHADVP (WRB-WHADVP Where)) (SQ-SBARQ/WHADVP (VBZ-SQ is) (NP-SQ (DT-NP the) (NN-NP man)) (ADVP-SQ/WHADVP *T*)))
Input Error! Rest of the string:   is))(VP(VBZ is)(NP(DT a)(NN sentence))))
Input Error: could not generate parse tree

Input Error: TraceID and FillerID count not matching: (SBARQ(WHADVP-1(WRB Where))(SQ(VBZ is)(NP(DT the)(NN man))(ADVP *T*)))
Input Error: could not generate parse tree

(SBARQ-NONE (WHADVP-SBARQ\AB (WRB-WHADVP Where) (AB-WHADVP\AB (CD-AB ef))) (SQ-SBARQ/AB (VBZ-SQ is) (NP-SQ (DT-NP the) (NN-NP man)) (ADVP-SQ/AB *T*)))
```
