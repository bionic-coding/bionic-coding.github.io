## Check a fresh handshake

From a machine with OpenSSL 3.5 or newer, replace the hostname and port with the TLS listener you changed. For a private CA, add its trust bundle with `-CAfile`. Use the service's certificate name for SNI and hostname verification.

```sh
openssl s_client -connect api.example.org:443 -servername api.example.org \
  -verify_hostname api.example.org -verify_return_error -tls1_3 \
  -groups X25519MLKEM768 -brief </dev/null
```

Look for successful verification, TLS 1.3, and negotiated group `X25519MLKEM768`. Limiting the client to one group proves the listener accepts it. Repeat without `-groups X25519MLKEM768` to see what that client chooses normally. A successful connection showing only an AES cipher tells you how the traffic was encrypted. You still need the key exchange group. [OpenSSL client reference](https://docs.openssl.org/3.5/man1/openssl-s_client/)
