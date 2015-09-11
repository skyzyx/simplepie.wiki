## Explicitly SUPPORTED use-cases

* [ ] Be lightweight, modern, memory-efficient, and really effin' fast.
* [ ] Caching feeds from the network with Doctrine Cache and an HTTP library.
    * [ ] Making this a standalone piece that is cron-compatible.
    * [ ] Continue supporting Content-Type lookups and HTTP response code lookups, but pushing more work to the HTTP and caching libraries.
* [ ] Given 1 or more feed sources, be able to:
    * [ ] Filter entries.
    * [ ] Sort entries.
    * [ ] Query entries by custom criteria.
* [ ] _Bozo mode_
    * [ ] Optional sanitization, broken-up into smaller, more-specific bits of middleware.
* [ ] Standalone, _discover-at-all-costs_ package that can be used alongside SimplePie.
    * [ ] At every step, feeds are minimally verified to make sure they are really feeds.
    * [ ] If the URI points to a feed, it is simply returned; otherwise the page is downloaded and the real fun begins.
    * [ ] [RSS Autodiscovery](http://www.rssboard.org/rss-autodiscovery)
    * [ ] [Atom Autodiscovery](http://www.intertwingly.net/wiki/pie/AutoDiscovery)
    * [ ] `<A>` links to feeds on the same server ending in `.rss`, `.rdf`, `.xml` or `.atom`.
    * [ ] `<A>` links to feeds on the same server containing `rss`, `rdf`, `xml` or `atom`.
    * [ ] `<A>` links to feeds on external servers ending in `.rss`, `.rdf`, `.xml` or `.atom`.
    * [ ] `<A>` links to feeds on external servers containing `rss`, `rdf`, `xml` or `atom`.
    * [ ] Try some guesses about common places for feeds (`index.xml`, `atom.xml`, etc.).

## Explicitly UNSUPPORTED use-cases

* People who only understand arrays and not objects.
* Cheap shared hosting plans.
* Versions of PHP which are EOL.
