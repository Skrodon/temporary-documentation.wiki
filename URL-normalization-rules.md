# URL normalization rules

All extracts based on `HTML::Inspect` produce normalized (canonical) URLs.  The main rules are written down in RFC3986 and
explained on [Wikipedia page about URI normalization](https://en.wikipedia.org/wiki/URI_normalization).

  * Interesting real life [[HTML link statistics]]

Explicitly, our URIs are created according to the following rules:
  * As absolute base for relative URLs, it uses
    * the `<base href>` from the document, otherwise
    * the `Location:` header of the response,
    * otherwise the request URI
  * HTML formatting issues are circumvented
    * leading and trailing blanks are stripped
    * backslashes become forward slashes
    * tab, cr, lf, and vt are removed including following blanks
    * blanks are recoded to `%20`
    * utf8 auth, path and query characters are hex encoded and verified
    * utf8 in hostnames is converted into IDN
  * RFC3986 normalizations are applied by `HTML::Inspect::Normalize` (not on CPAN yet), like
    * `../`, and `./` removal
    * remove repeating slashes
    * `+` is recoded to `%20`
    * lower-casing scheme
    * upper-casing percent-encoded characters
    * unneeded percent encodings are removed
    * hostnames are lower-cased
    * remove trailing dot from hostname
    * superfluous port numbers are removed
    * The fragment is removed.
  * Probably most important: all url components are validated so do not need additional checks.
