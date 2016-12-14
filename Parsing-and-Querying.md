* Network cache first.
* Additionally, Parse, _then_ cache.
    * Avoid network time.
    * Avoid re-parsing time.
    * Should we support caching to multiple formats?
        * Serialized PHP, always.
        * Also cache to XML so that we can retrieve it for XPath queries in the future?
        * Also cache to JSON so that we can retrieve it for JMESPath queries in the future?
        * Or do we just go all-in on XML, leverage XPath internally (because it's ≈100x faster), and only cache metadata as Serialized PHP?
* Custom handlers are applied in a feed/entry basis, not a `Multi` basis.
* Support known queries (e.g., `$entry->getContent()`), with a default priority that can be overridden at runtime.
* Support ad-hoc queries (e.g., like below, or with XPath, or with `CssSelector`).

  ```php
  // Only display items which match the query. `Query` methods always return a closure.
  $feed->getItems(
      Query::node('feed.entry[].title')->contains('/claim chowder/i'),
  )

  // Will return any items which match either of the expressions (more results)
  $feed->getItemsOr([
      Query::node('feed.entry[].title')->contains('/claim chowder/i'),
      Query::node('feed.entry[].pubDate')->greaterThan(strtotime('2007-01-01')),
  ])

  // Will return any items which match all of the expressions (fewer results)
  $feed->getItemsAnd([
      Query::node('feed.entry[].title')->contains('/claim chowder/i'),
      Query::node('feed.entry[].pubDate')->greaterThan(strtotime('2007-01-01')),
  ])
  ```
