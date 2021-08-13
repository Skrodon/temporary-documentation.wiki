# Filter on full words

Matches when one of the filtered words is found in the text extract of the page.  When you want to search for parts of words, you must use the filter which matches text.

This filter has one option: `case_sensitive` (default false).

## Characters with various notations

There is a big issue with none-ASCII characters: they usually have many different ways to write them.  For instance, when you would like to find the city of München in HTML, there are four options
```
  M\N{LATIN SMALL LETTER U WITH CIRCUMFLEX}nchen
  Mu\N{COMBINING CIRCUMFLEX ACCENT}nchen
  Muenchen
  Munchen           # lazy author
```
Some words have many of these, so only a regular expression can help you here.  Use the text match filter with a pattern like this:
```
  \bM(?:u|ue|\N{LATIN SMALL LETTER U WITH CIRCUMFLEX}|u\N{COMBINING CIRCUMFLEX ACCENT})nchen\b
```

## Hit information

The filter will produce a Hit for every word which is found in the text, removing duplicates.

When the match is case-sensitive (not the default), every word will be shown as this Hit:
```json
{ "rule": "full word", "word": "<word>" }
```

When your match is case-insensitive (the default behavior), then each Hit looks like this:
```json
{ "rule": "full word-i", "word": "<word>" }
```
where the `<word>` is using the same casing are used in your filter rule. 