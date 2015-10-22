# Anchored Text

This is a representation of a text segment, that preserves the information of the texts context numerically instead of e.g. preserving a full context window. (cf. [[KWIP]])

For example, in the sentences:

> 1. Peter reads a red book
> 2. Peter read a newspaper

segments of Anchored Text could be:

```
Peter reads
	1, 0, 10
Peter read
	1, 0, 9
	2, 0, 9
```

where 1/2 are the **sentence numbers** followed by the **start** (0) and **end indices** (9/10) of these segments in that sentences.

The corresponding output format then would be:

```
String
[Tabstop]Int, Int, Int
```

where the seconde line starting with a tab appears **at least once and possibly more often**.