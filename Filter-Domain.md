# Filter by domain name/website

With a list of domains, you can filter websites.  When you specify `.nl`, you get everything under TLD nl (Netherlands).  With `example.com`, you will get `example.com`, but also `www.example.com`.

## Hit information

When you have this Hit included in your results, it looks something like:
```json
{ "rule": "domain name", "name": "example.com" }
```
The _name_ lists the (first) filter pattern which matched the _host_ component of the response location URI.