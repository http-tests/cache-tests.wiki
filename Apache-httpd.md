[Apache httpd](https://httpd.apache.org) with [mod_cache](https://httpd.apache.org/docs/current/mod/mod_cache.html) and [mod_proxy](https://httpd.apache.org/docs/current/mod/mod_proxy.html) were tested [as packaged by Arch Linux]().

`mod_cache` configuration:

~~~
    CacheEnable socache /
    CacheSocache dbm:/tmp/socache
    CacheSocacheMaxSize 102400
    CacheIgnoreNoLastMod On
    CacheSocacheMinTime 0
    CacheNegotiatedDocs On
    UseCanonicalName On
~~~