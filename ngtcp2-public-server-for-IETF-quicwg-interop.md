# Endpoints

- https://nghttp2.org:4433 (preferred address :4435)
- https://nghttp2.org:4434 (forcing Retry)

The all endpoints only speak HTTP/3.

# Special Requests

- `/<N>`: Returns `<N>` bytes of NUL (e.g., `/1000`).
- `<PATH>?push=<PATH_1>&push=<PATH_2>&...&push=<PATH_N>`: Push resources specified by `<PATH_1>`, `<PATH_2>`, ... and `<PATH_N>`, where `<PATH_I>` must start with `/` (e.g., `/?push=/bar`)
- `<PATH>?u=<URGENCY>&i=<INCREMENTAL>`: Specify HTTP priority urgency and incremental for server to override priority requested in HTTP request header field.  `<URGENCY>` must be in range of [0, 7], inclusive, and the lower the value, the higher the priority.  `<INCREMENTAL>` must be 0 or 1 (e.g., `/?u=1&i=1`).  The default urgency is 1 and incremental is 0.  Refer to https://httpwg.org/http-extensions/draft-ietf-httpbis-priority.html for details about HTTP prioritization.

# Supported Cipher Suites

- TLS_AES_128_GCM_SHA256
- TLS_AES_256_GCM_SHA384
- TLS_CHACHA20_POLY1305_SHA256
- TLS_AES_128_CCM_SHA256

# Supported Groups

- X25519
- P-256
- P-384
- P-521

# Downloading qlog

Server side qlog is available at `https://nghttp2.org/qlog/<SERVER SCID>.qlog`.
Please note that they may be deleted at any time without any notice.
