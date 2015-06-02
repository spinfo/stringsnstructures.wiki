# Preprocessing

This is the first step in the chain of processing. To facilitate further processing, the text is first cleaned and then filtered to keep only sentences of a desired length.

## Cleaning

With the help of regular expressions the text is cleaned. By this step, all whitespace characters are normalized, numerical expressions are unified and characters like parantheses are removed.

### Details
Here's a list of all regexes currently used and the replacements for each match:

| Regex | Replacement| Comment |
| ------------- |-------------| -----|
|\\n[0-9]+  | "" | delete number at beginning of line (!) |
| [,\"\\«\\»]      | " "|   replace quoting characters with blank |
| [\\s]+ | " " |  replace multiple blanks with single blank |
| ([0-9])([,])([0-9]) |  $1#$3 | replace comma between numbers with hash |
| [\\(][^\\)]*[\\)] | " " | delete everything between parantheses (!) |
| [ ]+ | " " | replace multiple continous whitespaces with one blank |
| ([1-2][0-9]\|[3][0-1]\|[1-9])([\\.])([1-9]\|[1][0-2])([\\.]) | $1&$3& | replace dots in dates like 31.04. with & | ([1-2][0-9]\|[3][0-1]\|[1-9])([\\.]) | $1& | replace dots after numbers 01-31 (dates) with & |
| (a\|al\|B\|bzw\|ca\|Chr\|Dr\|Fr\|Hrg\|Hrsg\| I\|i\|Mill\|Mio\|Mr\|Mrd\|Nr\|O\|phil\|Prof\| s\|S\|St\|u\|usf\|usw\|v\|V\|z)([\\.]) | $1& | list of abbreviations - replace dot with & |
| ([0-9]+)([\\'])([0-9]+) | $1$3 | delete ' in between numbers |
| ([0-9]+)([ ])([0-9]+) | $1$3 | delete blank in between numbers |
| ([0-9])([:])([0-9]) | $1\|$3 | replace colon in between numbers with pipe |
| ([0-9])([.])([0-9]) | $1$3 | delete dot in between numbers |
| [ ]\*[.;!?;:][\\s]* | \\$ + System.lineSeparator() | replace punctuation characters with $ followed by linebreak (!) |
| & | \\. | replace & with dot (undo above replacement) |
| \| | \\: | replace pipe with colon (undo above replacement |
| # | \\, | replace hash with comma (undo above replacement) |

**Problems**

First of all we should discuss if all those rules are actually necessary. Maybe we don't have to reinvent the wheel - there are several good tools already out there that can achieve a very good result in normalizing a text and splitting it into sentences. 

The rules defined here have several problems of their own. For example it is not clear
- why we need to delete numbers at the beginning of a line
- why we want to replace comma between numbers if there is already a rule before that replaces comma with blank
- why we have two separate rules that concern multiple whitespace
- why we want to delete everything between parantheses
- why we define dates separately - what happens e.g. with IPs?
- if our list of abbreviations works as desired


## Filtering

According to the configuration, only those sentences whose number of words lies in a specific range are kept for further processing. "Words" are definied here as alphanumerical strings separated by whitespace.