[Apache httpd](https://httpd.apache.org) with [mod_cache](https://httpd.apache.org/docs/current/mod/mod_cache.html) and [mod_proxy](https://httpd.apache.org/docs/current/mod/mod_proxy.html) were tested [as packaged by Arch Linux](https://www.archlinux.org/packages/extra/x86_64/apache/).

`mod_cache` configuration:

~~~
    CacheEnable disk /
    CacheRoot /var/cache/apache
    CacheDirLevels 5
    CacheDirLength 3
    CacheDefaultExpire 0
    CacheIgnoreNoLastMod On
    CacheStoreExpired On
    CacheNegotiatedDocs On
    UseCanonicalName On
~~~