# Memcached for TOS privacy policy

Memcached receives the keys, values and credentials that your applications send to it. It keeps cache records and expiration times in memory and discards them when they expire, are evicted or the service restarts. The local app-data directory stores the generated client credentials and SASL configuration. Service logs can contain runtime and error information. The package maintainer does not receive these records.

Docker Hub receives standard image pull and network metadata when Docker Engine obtains the upstream image. Memcached exchanges cache data and authentication requests with the clients you configure. Keep those requests on a trusted private network and restrict access to Docker Manager, the app-data directory and backups.

Your NAS administrator controls access and retention. An authorized client can read or delete its cached keys. Remove retained app data and backups when erasing local credentials. Contact the NAS administrator for data requests and omit credentials and cache values from package reports.
