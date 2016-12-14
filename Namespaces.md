```php
use SimplePie\Adapter\Cache\(Doctrine|Psr6|...);
use SimplePie\Adapter\Http\(Buzz|Guzzle5|Guzzle6|Requests|Zend|...);
use SimplePie\Core\(Cacher|Logger|Merger|Parser|Querier|Serializer|...);
use SimplePie\Exception\(CacheException|HttpException|ParseException|...);
use SimplePie\Middleware\Format\(Atom10|RSS20|...);
use SimplePie\Middleware\Sanitize\(DetectMissingNamespace|...);
use SimplePie\Middleware\Spec\(CreativeCommons|DublinCore|OpenGraph|...);
use SimplePie\Type\(Channel|Entry|Copyright|Author|...);
```

* `SimplePie\Adapter`
    * Adapters adhere to an interface.
    * Custom adapters wrap native third-party objects so that they can be used by SimplePie.
    * This is where the first-party adapters will live, but any adapter that implements an interface can be used.

* `SimplePie\Core`
    * All of the core pieces are here.
    * The complete lifecycle of fetching, parsing, caching, and querying a feed.

* `SimplePie\Middleware`
    * Allow middleware to be executed against different steps in the lifecycle.
    * You can register middleware that you want to run against a feed or just an entry.
    * Middleware is executed in the order it's registered.
    * This is where the first-party middleware will live, but any middleware that implements an interface can be registered.
