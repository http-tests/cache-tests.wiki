[Fastly](https://fastly.com/) is tested as a "vanilla" service, with the following configuration changes:

* a shield (to exercise issues that might arise from shielding).
* `Fallback TTL` set to `0` (so that responses without a validator or explicit freshness aren't cached by default).
* Backend timeouts and connection limit increased.

See [this blog](https://www.fastly.com/blog/testing-http-freshness-in-cdns) for mitigations against some failures.