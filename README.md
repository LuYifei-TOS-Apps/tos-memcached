# Memcached for TOS 7

This package runs Memcached 1.6.45. It provides a 64 MiB in-memory cache and listens on port 19272.

1. Install the matching package and start it from App Center.
2. Open a Docker Manager terminal for the `memcached` service. In `/data/.tos-memcached-users`, the first line contains the username `toscache@memcached` and the generated password, separated by a colon.
3. Connect from the application that will use the cache. Configure the NAS address, port `19272` and a Memcached client that supports the binary protocol with SASL PLAIN. With the PHP Memcached extension, enable `OPT_BINARY_PROTOCOL`, then use `addServer` and `setSaslAuthData`. Set a temporary key and read it back to verify the connection. [PHP client authentication](https://www.php.net/manual/en/memcached.setsaslauthdata.php)

Keep the endpoint on a trusted private network. SASL authenticates the client and cache traffic travels over unencrypted TCP. Cache entries are transient and disappear when the service restarts. The app-data directory preserves authentication settings and the generated login across recreation. Protect it along with any retained backups.

[Privacy policy](PRIVACY.md) · [Memcached authentication and deployment guidance](https://github.com/memcached/memcached/wiki/SASLHowto) · [Upstream source and license](https://github.com/memcached/memcached)
