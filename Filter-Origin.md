# Filter based on Origin

The "Origin" of the crawled data is the (abstract) name of an organization which has provided the data for the pipeline.  The origin gives a license to use the data which you MUST comply to.  See the License page.

Currently defined origins:
* "CommonCrawl", about 350TB crawl results per month.  See https://commoncrawl.org

## Hit information

When this filter-rule matches, you may collect this hit:
```json
{ "rule": "origin", "origin": "CommonCrawl" }
```
