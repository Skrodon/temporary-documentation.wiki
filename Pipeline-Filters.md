# Pipeline filters

The "Crawl Pipeline" converts crawl results from third party crawlers into a standardized "Product".  Potentially, there are many kinds of products, but at the moment these are only successful HTTP-request/response/text results, produced by CommonCrawl.  The filters, however, are abstract enough to work with many other data providers and formats.  What do you need?  What data can you offer to other people?

## Available Filters

A Task can use the following Filters to select Products:
* [[Filter Status]], which response codes do you want to see
* [[Filter Origin]], restrict the source of the data
* [[Filter Language]], restrict the results based on the detected language of the response
* [[Filter Text Size]], restrict based on the size of the extracted text from the response
* [[Filter Content Type]], restrict based on the content (mime) type of the response
* [[Filter Domain]], restrict to a set of websites or TLDs
* [[Filter Full Words]], one of the words must be present in the extracted text
* [[Filter Match Text]], one of the patterns (regular expressions) must be present in the extracted text

More filters will be created when the need arises.  Expensive filter actions are shared with other Tasks which run on the same Pipeline.

## Filter hit information

Each filter rule can provide you with the reason why it got triggered.  You may be interested to collect those facts (for instance for debugging purposes), but you may also not be interested.  The hit information has a standard format:
```json
  { "rule": "<some name>", "<fact>": "<data>" }
```
Each filter rule describes which name it uses, and which additional information it provides.

## Implementing Filters

Correctly implementing the filters requires deep understanding of the internals of the Pipeline (which also do change every once in a while), so that's a job we do for you. To be able to implement the filter, you need to give us a formal description of your need.

For each of the filter rules you need
* give it a label, like "A" or "lang_nl"
* tell the filter parameter, for instance "language NLD or FRY"
* tell whether you would like to get the 'hit' information in the result.

Then, use the labels to produce a formula.

Example:
```
html      = any HTML or XML
domain_nl = domain in .nl
lang_nl   = language NLD or FRY
cities    = words "Amsterdam", "Arnhem", "Gouda"; include hit
bike      = pattern "bike|bicycle|fiets.*; no filter, only include hit 

select when html AND ((domain_nl AND lang_nl) OR cities)
```
There is no strict formalism, so feel invited to use comments and other clarifying syntax.  But do use the two-step approach: separate filter steps from filter logic. Constructing the filter is an iterative process: you probably want to fine-tune your initial attempts.
