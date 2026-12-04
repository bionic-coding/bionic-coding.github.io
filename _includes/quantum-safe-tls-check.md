## Verify a fresh TLS connection

Use an OpenSSL client that lists `SecP384r1MLKEM1024` in `openssl list -tls-groups`. Substitute the certificate’s DNS name and the staging listener address. For a private CA, supply its trust bundle with `-CAfile`. This probe restricts both the group and cipher suite to test one combination.

```sh
openssl s_client -connect api.example.org:443 -servername api.example.org \
  -verify_hostname api.example.org -verify_return_error -tls1_3 \
  -groups SecP384r1MLKEM1024 -ciphersuites TLS_AES_256_GCM_SHA384 \
  -brief </dev/null
```

Record the verification result, group and cipher. For a documented CNSA 1.0 fallback, run the same test with `-groups P-384`. Repeat without the group and cipher restrictions to observe the client’s normal negotiation. Inspect the handshake signature and certificate chain separately. An ML-KEM-1024 exchange with classical authentication still has a signature migration outstanding. If neither profile works, use a verified alternative for covered traffic. [TLS hybrid groups](https://www.rfc-editor.org/rfc/rfc10024.html) · [OpenSSL client reference](https://docs.openssl.org/3.5/man1/openssl-s_client/)
