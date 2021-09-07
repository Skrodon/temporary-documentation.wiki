# URL normalization rules

All extracts based on `HTML::Inspect` produce normalized (canonical) URLs.  The main rules are written down in RFC3986 and
explained on [Wikipedia page about URI normalization](https://en.wikipedia.org/wiki/URI_normalization).

  * Interesting real life [[HTML link statistics]]

Explicitly, our URIs are created according to the following rules:
  * cleanup the HTML attribute
    * leading and trailing blanks are stripped
    * backslashes become forward slashes
    * tab, cr, and lf are removed
  * As absolute base for relative URLs, it uses
    * the `<base href>` from the document, otherwise
    * the `Location:` header of the response,
    * otherwise the request URI
  * RFC3986 normalizations are applied by [`URI::Fast`](https://metacpan.org/pod/URI::Fast), like
    * `../`, `./` removal
    * blanks and `+` are recoded to `%20`
    * lower-casing schema and hostname
    * upper-casing percent-encoded characters
    * unneeded percent encodings are removed
    * trailing empty `?` (query) and `#` (fragment) removed
    * superfluous port numbers (port numbers which are the default for the scheme) are remove

