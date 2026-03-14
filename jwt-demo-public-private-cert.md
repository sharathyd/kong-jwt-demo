# Kong JWT Demo with RS256 Public/Private Keys

This guide demonstrates how to configure Kong Gateway’s **JWT Plugin** with **RS256 (asymmetric encryption)**.  
It covers:

- Generating an RSA key pair (`private.pem` and `public.pem`)  
- Creating a consumer in Kong  
- Adding JWT credentials with the **public key**  
- Generating a JWT token using the **private key**  
- Testing the setup with `curl` and observing Kong’s behavior  

---

## 1. Generate an RSA Key Pair

Run the following commands on your machine:

```bash
# Generate private key (2048-bit)
openssl genrsa -out private.pem 2048

# Extract public key
openssl rsa -in private.pem -pubout -out public.pem
````

Output example:

```bash
admin@S-Y-M1 rsakeypairjwt % openssl genrsa -out private.pem 2048
admin@S-Y-M1 rsakeypairjwt % openssl rsa -in private.pem -pubout -out public.pem
writing RSA key
admin@S-Y-M1 rsakeypairjwt % ls
private.pem public.pem
```

* `private.pem` → used to **sign JWTs** (by your app or jwt.io).
* `public.pem` → given to **Kong** so it can **verify JWT signatures**.

---

## 2. Create a Consumer in Kong

```bash
curl -i -X POST http://localhost:8001/consumers \
  --data "username=demo-user2"
```

Response:

```http
HTTP/1.1 201 Created
Date: Sun, 14 Sep 2025 13:43:05 GMT
Content-Type: application/json; charset=utf-8
Connection: keep-alive
...

{"updated_at":1757857385,"created_at":1757857385,"type":0,"id":"1c17fb51-a363-43e2-acde-93878fc10853","custom_id":null,"tags":null,"username":"demo-user2","username_lower":"demo-user2"}
```

---

## 3. Add JWT Credentials with Public Key

Attach the **public key** to the consumer:

```bash
curl -i -X POST http://localhost:8001/consumers/demo-user2/jwt \
  --data "algorithm=RS256" \
  --data "key=demo-issuer2" \
  --data-urlencode "rsa_public_key=$(cat public.pem)"
```

Response:

```http
HTTP/1.1 201 Created
Date: Sun, 14 Sep 2025 13:45:59 GMT
Content-Type: application/json; charset=utf-8
...

{"created_at":1757857559,"id":"3fd36118-19fe-4af1-a3ff-449e1e43e876","secret":"Gd1nvrZMNFfRevWpUzniJJfM66m1aIMW","algorithm":"RS256","tags":null,"key":"demo-issuer2","rsa_public_key":"-----BEGIN PUBLIC KEY-----\nMIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAzcpgUqYE/VbhKPR7lr23\n4TU62bDz5k3Zy5M0w6OGid5UHr2iGvCdbQ2sC5iraPKUsQK0F8gpAbECfbRDclZx\nqo/i+I2DyQJl/rfA74NxjYP1tvLc3pFuVTb1XH3bjZNP4AfNfwZ3UtBxs8+x6itB\nOa7cHKAK4IIZSlCjsQj/RymO/Pxwmgt3qOOjmZdVIDzTizuqFy5KXv4rI+kkePbY\nFwJV+A4zLwNAHY3tWmK5y1WkzwtiqDIsYJyeHdaKC6Ct+CdA+MDq0ZhgOvK6AdnM\nesoB4h1n1dicPm3OayIx0bwHu318MLd4liUnJD3kQcibaQv6GIIe40sBgoGkszlf\nTwIDAQAB\n-----END PUBLIC KEY-----","consumer":{"id":"1c17fb51-a363-43e2-acde-93878fc10853"}}
```

---

## 4. Generate a JWT Token

Go to [jwt.io](https://jwt.io/) and configure:

### Header

```json
{
  "alg": "RS256",
  "typ": "JWT"
}
```

### Payload

```json
{
  "sub": "1234567890",
  "name": "John Doe",
  "admin": true,
  "iat": 1757858929,
  "iss": "demo-issuer2"
}
```

### Signing Key

Use the **private key** (`private.pem`) you generated earlier.
⚠️ Note: **Kong consumer secret is not needed** here since RS256 uses the key pair.

---

## 5. Test JWT Authentication

Send the signed JWT in the `Authorization` header:

```bash
curl -i http://localhost:8000/demo-jwt \
  -H "authorization: Bearer eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiYWRtaW4iOnRydWUsImlhdCI6MTc1Nzg1ODkyOSwiaXNzIjoiZGVtby1pc3N1ZXIyIn0.pQaxj1IRSxpewAgNGMqq9f6qjV0DD_zxN-HjNQPetvKu9t4kaUeqJvReQr8EQplmElpeXrjoRADRYsddzatFqGKj2sd3KNldWUuWr3zUlv2r7vC1cn_2VWIXMtvMRpibN8JOiYRr71_rNKp1cT6F7Z6BvQsg7yblL1FkOwmfGrQiRKpZaNh0uBxPLkOkSaRSViX-yWuPZn8vO2ka5Y0oFXj7UdHmH0bHvXn-LjraySB6GU8vh5Lh6zP9OB8GbKOkpQ3Rojjan3QXz6Rn1EUJfH6kyV8ZmWNedMg6Db7l0eCxfKfFtBFhIiOV41W96kUpDh4hIR2obsoCc-JzzlLrcQ"
```

Response:

```http
HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 1172
Connection: keep-alive
Server: gunicorn/19.9.0
Date: Sun, 14 Sep 2025 14:16:03 GMT
Access-Control-Allow-Origin: *
Access-Control-Allow-Credentials: true
X-Kong-Upstream-Latency: 316
X-Kong-Proxy-Latency: 20
Via: 1.1 kong/3.11.0.2-enterprise-edition
X-Kong-Request-Id: 21b00922165d965004b67e7731de2106

{
  "args": {},
  "data": "",
  "files": {},
  "form": {},
  "headers": {
    "Accept": "*/*",
    "Authorization": "Bearer eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...",
    "Connection": "keep-alive",
    "Host": "httpbin.konghq.com",
    "User-Agent": "curl/8.7.1",
    "X-Consumer-Id": "1c17fb51-a363-43e2-acde-93878fc10853",
    "X-Consumer-Username": "demo-user2",
    "X-Credential-Identifier": "demo-issuer2",
    "X-Forwarded-Host": "localhost",
    "X-Forwarded-Path": "/demo-jwt",
    "X-Forwarded-Prefix": "/demo-jwt",
    "X-Kong-Request-Id": "21b00922165d965004b67e7731de2106"
  },
  "json": null,
  "method": "GET",
  "origin": "192.168.65.1",
  "url": "http://localhost/anything"
}
```

---

## 6. Key Points

* **RS256 is asymmetric**:

  * Tokens are **signed** using the **private key** (`private.pem`).
  * Tokens are **verified** using the **public key** (`public.pem`) configured in Kong.

* `iss` claim in JWT must **match the consumer key** (`demo-issuer2`).

* Kong validates:

  * JWT signature (using public key).
  * Claims such as `iss`, `sub`, `exp` (if enabled).

---
