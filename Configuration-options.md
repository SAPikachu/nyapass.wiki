## Common options

* `log_level`: Log level of `nyapass`, can be one of the [levels defined by logging module of Python](https://docs.python.org/3/library/logging.html#logging-levels). Set to `INFO` or higher to disable request logging.

* `password`: Password used for authentication. [PBKDF2](https://en.wikipedia.org/wiki/PBKDF2) with SHA512 is used to derive actual keys used internally.

* `salt`: Salt used in PBKDF2.

* `key_interval`: How often (in seconds) does `nyapass` change its internal key for signing requests.

* `pbkdf2_rounds`: Number of rounds of PBKDF2.

