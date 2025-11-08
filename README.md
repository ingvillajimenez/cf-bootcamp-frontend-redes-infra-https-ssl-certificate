# Command to create a self-signed certificate

```
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
-keyout certs/key.pem -out certs/cert.pem \
-subj "/C=MX/ST=Veracruz/L=Veracruz/O=ClaseDeSSL/OU=Dev/CN=localhost"
```

# Docker compose commands

```
docker compose up -d
docker compose restart
```
