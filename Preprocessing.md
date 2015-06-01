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

(to be continued)

## Filtering

According to the configuration, only those sentences whose number of words lies in a specific range are kept for further processing. "Words" are definied here as alphanumerical strings separated by whitespace.