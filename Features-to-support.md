* [ ] Namespaces and Interfaces for all!
* [ ] Embrace dependency injection.
    * [ ] Mocks for all injectable classes.
    * [ ] Injectable HTTP libraries using Adapters.
        * [ ] Guzzle 6 adapter.
        * [ ] Guzzle 5 adapter.
        * [ ] Requests adapter.
        * [ ] Buzz adapter.
        * [ ] Zend HTTP adapter.
    * [ ] Injectable caching mechanisms using Doctrine Cache.
    * [ ] Injectable logging mechanisms using PSR-3.
    * [ ] Injectable filtering middleware.
* [ ] Embrace event subscriptions.
    * [ ] Support Symfony EventDispatcher-based event subscribers.
* [ ] Fundamentally rewrite the core to address both speed and memory management issues.
    * [ ] Provide some kind of new internal storage model that leverages XPath queries, _temp_ streams and fast (de-)serialization.
    * [ ] Testing against Zend and HHVM engines.
* [ ] Sugar
    * [ ] Support some kind of queriable interface.
    * [ ] Support Pimple-based service providers.
