# Endpoints

- https://nghttp2.org:4433 (preferred address :4435)
- https://nghttp2.org:4434 (forcing Retry)

# Special Requests

- `/<N>`: Returns `<N>` bytes of NUL.
- `/<PATH>?push=/<PATH_1>&push=<PATH_2>&...&push=<PATH_N>`: Push resources specified by `/<PATH_1>`, `/<PATH_2>`, ... and `/<PATH_N>`.

# Supported Cipher Suites

- TLS_AES_128_GCM_SHA256
- TLS_AES_256_GCM_SHA384
- TLS_CHACHA20_POLY1305_SHA256
- TLS_AES_128_CCM_SHA256

# Supported Groups

- P-256
- X25519
- P-384
- P-521

# Downloading qlog

Server side qlog is available at `https://nghttp2.org/qlog/<SERVER SCID>.qlog`.
Please note that they may be deleted at any time without any notice.
