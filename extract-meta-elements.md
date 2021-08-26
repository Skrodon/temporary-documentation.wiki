# Extraction of "classic" `<meta>` elements

Many extensions have been made to the `<meta>` elements in HTML pages.  Not only have people be adding new values for `name`, but also various attributes where added, like `property`.  Let's call the official short list of possibilities "classic".  That subset of features found in the wild can be found at [Mozilla "standard metadata names"](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/meta/name)

The classic `<meta>` elements come in three forms:
* with attribute `name`, with a restricted set of names
* with attribute `charset`
* with attribute `http-equiv`

This extractor only takes `name` values for
```
application-name
author
creator
color-scheme
description
generator
googlebot
keywords
publisher
referrer
robots
theme-color
viewport
```
With convincing arguments, a few names MAY be added to this "classic" list later.

This extractor does take all `http-equiv` records, because so many and old extensions have been made to the list of W3Schools.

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