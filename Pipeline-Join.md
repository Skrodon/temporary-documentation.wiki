# Joining the Pipeline

You can join in different ways:
1. contributing WARC archives, produced by your crawler
2. become a data user: submit you Task
3. host a server which runs some pipeline processes

The easiest option is number 2: please use our data instead of processing CommonCrawl data
yourself.  Or even crawling yourself.  Let us reuse resources.

Contact mark@overmeer.net, Mark Overmeer (in English, Dutch, or German)

## Example project; Bavarian Food

One of the first Tasks for the Pipeline was contributed by the University of Passau (Germany).  It want to detect (and extract) websites in Bayern (county of Bavaria) which relate to local food.  In the first step, their Task contains all webpages written in German (under any domain) or in any language under TLD `.bayern`, which have an extracted text of at least 300 words.  It also report discovered city-names.

## Example project; link extract

For the use of other infrastructural projects, related to the Skrodon Project, there is link extractor Task.  For each HTML response, `<meta>`,
`<link>`, and href/src link data is collected for further processing.  Links and data are nicely normalized.