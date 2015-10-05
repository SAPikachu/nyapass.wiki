## Common options

* `log_level`: Log level of `nyapass`, can be one of the [levels defined by logging module of Python](https://docs.python.org/3/library/logging.html#logging-levels). Set to `INFO` or higher to disable request logging.

* `password`: Password used for authentication. [PBKDF2](https://en.wikipedia.org/wiki/PBKDF2) with SHA512 is used to derive actual keys used internally.

* `salt`: Salt used in PBKDF2.

* `key_interval`: How often (in seconds) does `nyapass` change its internal key for signing requests.

* `pbkdf2_rounds`: Number of rounds of PBKDF2.

## Client options

* `port`: Listening port of local HTTP proxy.

* `socks5_port`: Listening port of local Socks5 proxy.

* `shadowsocks_port`: Listening port of shadowsocks *server*. This is intended to be used on a server inside China to provide authenticated proxy service.

* `listen_host`: Listening host of all the local services.

* `server_host`: Host of `nyapass` server. Normally this should be the same as common name or subject alt name of certificate installed on your server, though IP address can be used if self-signed certificate is installed.

* `server_port`: Port of `nyapass` server.

* `divert_banned_requests`: Whether the client should directly connect to websites that are banned by server. This is used to implement `chnroutes`-like functionality.

* `socks5_hijack_http`: Normally Socks5/shadowsocks requests are implemented as HTTP CONNECT requests, if this option is `true`, Socks5/shadowsocks requests to port 80 are handled like going through HTTP proxy (IP address in Socks5 header is ignored), so that a round-trip is saved.

* `shadowsocks_password`: Password of shadowsocks *server*. Set to empty string or `null` to use the main password.

* `shadowsocks_method`: Encryption method of shadowsocks *server*.

* `ssl_verify`: Whether the client should verify certificate of `nyapass` server.

* `pin_server_cert`: Set to `true` to raise a critical error when certificate of server changes between requests, preventing MITM attack.

* `known_hosts_file`: Path to file saving fingerprints of server certificates.

## Server options

* `port`: Listening port of `nyapass` server. Should be 443 normally.