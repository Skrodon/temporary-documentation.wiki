# Extract Product information

After the filters have selected products which you want to receive, you should narrow the data down to what you really are interested in. The input of the Pipeline is more than 10 TeraByte per day, and you probably want to reduce that to a few GigaBytes per day to process yourself. The extraction can be formatted and packaged in many ways. Here we only focus on the content.

## Available data

At the moment, we only process CommonCrawl data.  For sources to be added in the future, we do not yet know what can be offered.

Data from the Crawl source:
* request as WARC record (HTTP request with additional WARC headers)
* request as HTTP (raw) request
* response as WARC record (HTTP response with additional WARC headers)
* response as HTTP (raw) response
* CommonCrawl specific metadata, as WARC record (metadata with WARC headers)
* CommonCrawl specific metadata, JSON string
* CommonCrawl extracted text, as WARC record (extracted text with WARC headers)
* CommonCrawl extracted text, multi-line file without any mark-up

Pipeline:
* Hits produced by the filter rules

HTML inspection:
* all produced URLs are [[normalized (canonical)|URL normalization rules]] with respect to the page they were found in.
* the [["classic" values|extract meta elements]] from `<meta>` elements: the relatively small traditional subset of meta fields.
* a table with [[all name values|extract meta names]] from `<meta>` elements, simple key values.
* a list of [[all meta records|extract meta all]] from `<meta>` elements, including all attributes.
* all kinds of [[external references|extract references]], like `href` and `src`
* facts from [[informational links|extract link elements]], via`<link>` elements
* [[OpenGraph|extract OpenGraph]] data extract