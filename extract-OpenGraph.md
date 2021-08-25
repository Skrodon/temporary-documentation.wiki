# OpenGraph

## Output rules

* We only support structures which are described on [[https://ogp.me]].  This looks like the best description.
* We do not monitor discussion fora about OpenGraph
* We do handle non-standard prefixes, when they are correctly declared via `prefix` attributes in the HTML (but probably no-one else does)
* When a property MAY have attributes (like `og:image`) we will always return it as a structure (a HASH)
* When a property MAY repeat (be an array, like `og:image`) it will always either be missing or an ARRAY, even when only found once.

TODO: include examples for each of the `og.type` variations.
## Currently not supported

Extensions on OpenGraph may be included, when used by multiple parties. We currently know
about the following proposals:
* [Yoast WooCommerce SEO extensions](https://developer.yoast.com/features/opengraph/extensions-and-addons/), uses own `product` and some `ya:ovs`
* [Yandex video extensions](https://yandex.com/support/video/partners/open-graph.html)  Their `ya:ovs:` metadata records need to be merged inside the preceding video structure.