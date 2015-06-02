# The American National Corpus

Extensive corpus with text from a lot of different genres. Language is American English (AE).

**OANC**: [Open ANC](http://www.anc.org/data/oanc/) - Subset of the ANC 2nd release. Contains about 15 million words and automatically produced annotations for several linguistic phenomena.

### Annotations
The following annotations are available in the OANC:

- structural mark-up for chapters, paragraphs etc.
- sentence boundaries
- part of speech tags and lemmata of words
   annotated with Penn Tagset
- noun chunks
- verb chunks
- proper names (persons, places, organizations, dates)

The annotations have been produced with the help of an extended version of [ANNIE](https://gate.ac.uk/sale/tao/splitch6.html#chap:annie) (GATE).

The annotations are available in stand-off format, so that each type of annotation is saved in a separate file and linked to the primary data (plain text, UTF-8). According to the specifications of the ISO Linguistic Annotation Format (LAF = [ISO 24612](http://www.iso.org/iso/catalogue_detail.htm?csnumber=37326)) or GrAF, the annotations are represented in a graph format.

## Use for this project
The OANC is extensive and open source.

The stand-off annotation is extremely useful for us because we can process a text in plain text (.txt) format and compare our results with the annotations we get from the XML files. (! Important: download the OANC in XML format, not in GrAF format !)

**Example:**

```xml
<struct type="VG" from="41" to="43">
     <feat name="voice" value="active"/>
     <feat name="tense" value="SimPre"/>
     <feat name="type" value="FVG"/>
</struct>
```

The token to which this annotation refers can be determined with the help of the "from" and "to" attributes.

### Problems
Verbs are annotated as verb chunks. Because our tokenization is very strict, we would not detect a match.

Maybe we can tokenize the verb chunks separately (with the help of ``Xyz-hepple.xml`` which lists the tokens with stem and affix).