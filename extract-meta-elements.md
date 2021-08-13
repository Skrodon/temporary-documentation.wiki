# Extraction of `<meta>` elements

The classic `<meta>` elements come in three forms:
* with attribute `name`
* with attribute `charset`
* with attribute `http-equiv`

## Produced data-structure

How and where the data-structure with the facts are transported is your decision, but the output looks like this:
```json
{
   "name" : {
      "description" : "The Open Graph protocol enables...",
      "generator" : "Хей, гиди Ванчо"
   },
   "charset" : "utf-8",
   "http-equiv" : {
      "content-type" : "text/html;charset=utf-8",
      "refresh" : "3;url=https://www.mozilla.org",
      "content-disposition" : ""
   }
}
```
Both the `name` and `http-equiv` can appear with multiple `<meta>`-elements, and have a unique label.  Therefore, they are produces as simple associative array (HASH) with only simple values.  Always UTF-8 and entity decoded. 