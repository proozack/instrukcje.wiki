# RSA256

```
ssh-keygen -t rsa -b 4096 -m PEM -f gp_jwtRS256.key
# Don't add passphrase
openssl rsa -in gp_jwtRS256.key -pubout -outform PEM -out gp_jwtRS256.key.pub
cat gp_jwtRS256.key
cat gp_jwtRS256.key.pub
```