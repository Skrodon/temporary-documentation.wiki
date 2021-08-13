# Extract the `<link>` elements

Links have many different purposes, and more and more are added.  They also have a wide variety in attributes, as can be seen on
the [W3Schools page about 'link'](https://www.w3schools.com/tags/tag_link.asp).

## Extracted structure

Sometime webpages have a huge number of links.  The URIs themselves (when a `href` attribute is present) will also be listed in the references extractor, but this link extractor will take all attribute fields it finds.  The lower-case version of the attribute name is used as key.

Example output:
```json
     {  "canonical" : [ {
               "rel" : "canonical",
               "href" : "https://www.boatjump.com/en_us/rental-of/yacht/puerto-portals"
            }
         ],
         "shortcut icon" : [ {
               "type" : "image/x-icon",
               "href" : "https://www.boatjump.com/assets/favicon/favicon-70547ac514d320d1b83e85a1af44000e04e.ico",
               "rel" : "shortcut icon"
            }
         ],
         "alternate" : [ {
               "rel" : "alternate",
               "href" : "https://www.boatjump.com/es/alquiler-de/yate/puerto-portals",
               "hreflang" : "es"
            },
            {
               "rel" : "alternate",
               "href" : "https://www.boatjump.com/en/rental-of/yacht/puerto-portals",
               "hreflang" : "en"
            }
         ]
      }
```