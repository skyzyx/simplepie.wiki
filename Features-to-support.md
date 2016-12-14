* [ ] Namespaces and Interfaces for all!
* [ ] Embrace dependency injection.
    * [ ] Mocks for all injectable classes.
    * [ ] Injectable HTTP libraries using Adapters.
        * [ ] PSR-7 adapter.
        * [ ] Guzzle 5 adapter.
    * [ ] Injectable caching mechanisms using PSR-6.
    * [ ] Injectable logging mechanisms using PSR-3.
    * [ ] Injectable filtering middleware.
        * [ ] See if [PSR-15 http-middleware](https://github.com/http-interop/http-middleware) fits the bill.
* [ ] Fundamentally rewrite the core to address both speed and memory management issues.
    * [ ] Provide some kind of new internal storage model that leverages XPath queries, _temp_ streams and fast (de-)serialization.
    * [ ] Testing against Zend and HHVM engines.
* [ ] Sugar
    * [ ] Support some kind of queriable interface.
    * [ ] Support [PSR-11 container-interop](https://github.com/container-interop/container-interop) for a service container.
