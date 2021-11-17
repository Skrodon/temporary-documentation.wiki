# Extract Product information

After the filters have selected products which you want to receive, you should narrow the data down to what you really are interested in. The input of the Pipeline is more than 10 TeraByte per day, and you probably want to reduce that to a few GigaBytes per day to process yourself. The extraction can be formatted and packaged in many ways. Here we only focus on the content.

At the moment, we only process [CommonCrawl](https://commoncrawl.org) data.  For sources to be added in the future, we do not yet know what can be offered.

Useful information:
* [WARC specification v1.1](https://iipc.github.io/warc-specifications/specifications/warc-format/warc-1.1/)

## Available data

Standardized data:
* (raw) HTTP request (bytes sent)
* (raw) HTTP response (bytes received)

In standard WARC Format
* request as WARC record; raw HTTP request wrapped in WARC headers
* response as WARC record; raw HTTP response wrapped in WARC headers

CommonCrawl specific content
* [CommonCrawl specific metadata (WAT)](https://commoncrawl.org/the-data/get-started/#WAT-Format), JSON string
* CommonCrawl specific metadata; JSON wrapped in WARC headers
* [CommonCrawl extracted text (WET)](https://commoncrawl.org/the-data/get-started/#WET-Format); multi-line file without any mark-up
* CommonCrawl extracted text; wrapped in WARC headers

Pipeline:
* Hits produced by the filter rules; JSON or other serialization

HTML inspection (JSON or other serialization)
* all produced URLs are [[normalized (canonical)|URL normalization rules]] with respect to the page they were found in. You have various options to reduce the list of links, because there are so many!
* the [["classic" values|extract meta elements]] from `<meta>` elements: the relatively small traditional subset of meta fields.
* a table with [[all name values|extract meta names]] from `<meta>` elements, simple key values.
* a list of [[all meta records|extract meta all]] from `<meta>` elements, including all attributes.
* all kinds of [[external references|extract references]], like `href` and `src`
* facts from [[informational links|extract link elements]], via`<link>` elements
* [[OpenGraph|extract OpenGraph]] data extract

## Ideas for other extracts

Ask for them to be implemented, if you have a use for it:
* Various [Microformats](https://en.wikipedia.org/wiki/Microformat) like vcard, hMedia, ..
* [TwitterCards](https://developer.twitter.com/en/docs/twitter-for-websites/cards/)
* [AGLS Metadata Standard](https://agls.gov.au/), Australian governmental standard which shows as `<meta name="AGLSTERMS.*">`
* RDFa content in HTML
* DublinCore `<meta name="dc.*">` and `<meta name="dcterm.*">`
* Cookies set by the Response
* Which CMS framework is used
* Response time

More ideas? Please report them, even if you do not need them (yet).
