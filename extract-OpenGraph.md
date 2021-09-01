# OpenGraph

## Output rules

* We only support structures which are described on [[https://ogp.me]].  This looks like the best description.
   * Some extensions do exist, but with unknown status in the community (see below)  We do not monitor discussion forums about OpenGraph.
* We do handle non-standard prefixes, when they are correctly declared via `prefix` attributes in the HTML anywhere. (But probably no-one else does handle this correctly).
* When a property MAY have attributes (like `og:image`) it is called a _Structure_.  We will always return it as a HASH (associative array) even when there are not attributes specified.
* When a property MAY repeat (be an array, like `og:image`) it will always either be missing from the returned data-set or an _Array_. Even when only found once, it will be returned as _Array_ of length one.

[TODO: include examples for each of the `og.type` variations. In JSON format]

## Currently not supported

Extensions on OpenGraph may be included, when used by multiple parties. We currently know
about the following proposals:
* [Yoast WooCommerce SEO extensions](https://developer.yoast.com/features/opengraph/extensions-and-addons/), uses own `product` and some `ya:ovs`
* [Yandex video extensions](https://yandex.com/support/video/partners/open-graph.html)  Their `ya:ovs:` metadata records need to be merged inside the preceding video structure.