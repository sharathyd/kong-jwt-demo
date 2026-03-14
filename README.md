
# JWT Token Verification with Kong

This repository demonstrates how to configure Kong Gateway for **JWT token verification** using a public key (or shared secret), while validating against claims such as:

- `iss` (issuer)  
- `sub` (subject)  
- `exp` (expiration)  

It also includes examples of passing JWT tokens via headers and query parameters, handling base64-encoded secrets, and verifying registered claims.

---

## 1. Export a Kong Service Configuration with decK

Instead of exporting the whole workspace, you can export only the service and related components.

### Step 1. Add Tags
Tag all components that belong to your service:
- Service
- Routes
- Plugins (service, route, global if required)
- Consumers and credentials

Example tag: `jwt-demo`.

### Step 2. Run decK Dump
```bash
deck gateway dump --select-tag jwt-demo --output-file jwt-demo-service-dump.yaml
````

This creates a file with only your service configuration.

### Step 3. Sync to Any Workspace

```bash
deck gateway apply --workspace <workspace-name> --state jwt-demo-service-dump.yaml
```

---

## 2. Generate a JWT Token

Go to [jwt.io](https://jwt.io/) and fill in the following:

### Header

```json
{
  "alg": "HS256",
  "typ": "JWT"
}
```

### Payload

```json
{
  "sub": "1234567890",
  "name": "John Doe",
  "admin": true,
  "iat": 1757939586,
  "iss": "demo-issuer"
}
```

### Secret

```
JrevJlgXdvK5RtqAa6N5wwoXg7MM8pBb
```

---

## 3. Verify JWT via Authorization Header

In the JWT plugin, set **Header Names** to `authorization`.

### Command

```bash
curl -i http://localhost:8000/demo-jwt \
  -H "authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiYWRtaW4iOnRydWUsImlhdCI6MTc1NzkzOTU4NiwiaXNzIjoiZGVtby1pc3N1ZXIifQ.06EWFdUCNV4QObDGNB_MwCqA77eCFJ7g97XgNlqJl4I"
```

### Output

```http
HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 870
Connection: keep-alive
Server: gunicorn/19.9.0
Date: Sun, 14 Sep 2025 12:35:17 GMT
Access-Control-Allow-Origin: *
Access-Control-Allow-Credentials: true
X-Kong-Upstream-Latency: 310
X-Kong-Proxy-Latency: 5
Via: 1.1 kong/3.11.0.2-enterprise-edition
X-Kong-Request-Id: 79677b351e68e321075cbd4d8eded121

{
  "args": {},
  "data": "",
  "files": {},
  "form": {},
  "headers": {
    "Accept": "*/*",
    "Authorization": "Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "Connection": "keep-alive",
    "Host": "httpbin.konghq.com",
    "User-Agent": "curl/8.7.1",
    "X-Consumer-Id": "2dd7dd08-129a-4902-bc4b-931736897c80",
    "X-Consumer-Username": "demo-user",
    "X-Credential-Identifier": "demo-issuer",
    "X-Forwarded-Host": "localhost",
    "X-Forwarded-Path": "/demo-jwt",
    "X-Forwarded-Prefix": "/demo-jwt",
    "X-Kong-Request-Id": "79677b351e68e321075cbd4d8eded121"
  },
  "json": null,
  "method": "GET",
  "origin": "192.168.65.1",
  "url": "http://localhost/anything"
}
```

---

## 4. Verify JWT via Query Parameter

In the JWT plugin, set **URI Param Names** to `jwt`.

### Command

```bash
curl --request POST \
  --url 'http://localhost:8000/demo-jwt?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJkZW1vLWlzc3VlciIsInN1YiI6IjEyMzQ1Njc4OTAiLCJuYW1lIjoiSm9obiBEb2UiLCJhZG1pbiI6dHJ1ZSwiaWF0IjoxNzU3ODMxNDAxfQ.bcrhV7pjojFanCG4eWX0-nxcwKl9sPHcr5ozF9CA_18'
```

### Output

```json
{
  "args": {
    "jwt": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
  },
  "data": "",
  "files": {},
  "form": {},
  "headers": {
    "Accept": "*/*",
    "Connection": "keep-alive",
    "Host": "httpbin.konghq.com",
    "User-Agent": "curl/8.7.1",
    "X-Consumer-Id": "2dd7dd08-129a-4902-bc4b-931736897c80",
    "X-Consumer-Username": "demo-user",
    "X-Credential-Identifier": "demo-issuer",
    "X-Forwarded-Host": "localhost",
    "X-Forwarded-Path": "/demo-jwt",
    "X-Forwarded-Prefix": "/demo-jwt",
    "X-Kong-Request-Id": "702fd10a397dd66bae4113484276a110"
  },
  "json": null,
  "method": "POST",
  "origin": "192.168.65.1",
  "url": "http://localhost/anything?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

---

## 5. Base64-Encoded Secret

Enable **Secret Is Base64** in the JWT plugin. Encode the secret:

```bash
echo -n "JrevJlgXdvK5RtqAa6N5wwoXg7MM8pBb" | base64
```

Update the consumer credential with the encoded secret.

### Command

```bash
curl -i http://localhost:8000/demo-jwt \
  -H "authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiYWRtaW4iOnRydWUsImlhdCI6MTc1NzkzOTU4NiwiaXNzIjoiZGVtby1pc3N1ZXIifQ.06EWFdUCNV4QObDGNB_MwCqA77eCFJ7g97XgNlqJl4I"
```

### Output

```http
HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 870
Connection: keep-alive
Server: gunicorn/19.9.0
Date: Sun, 14 Sep 2025 13:05:24 GMT
Access-Control-Allow-Origin: *
Access-Control-Allow-Credentials: true
X-Kong-Upstream-Latency: 329
X-Kong-Proxy-Latency: 4
Via: 1.1 kong/3.11.0.2-enterprise-edition
X-Kong-Request-Id: 0c7539734c76363d7c6f913794539452

{
  "headers": {
    "Authorization": "Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "X-Consumer-Username": "demo-user",
    "X-Credential-Identifier": "demo-issuer"
  }
}
```

---

## 6. Verify Registered Claims (`exp`)

Set **Claims to Verify** = `exp` in the plugin.

### Example Payload with 60s Validity

```json
{
  "iss": "demo-issuer",
  "sub": "1234567890",
  "name": "John Doe",
  "admin": true,
  "iat": 1757827025,
  "exp": 1757827085
}
```

---

### Valid Token (before expiry)

```bash
curl -i http://localhost:8000/demo-jwt \
  -H "authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiYWRtaW4iOnRydWUsImlhdCI6MTc1Nzg1NTYzMiwiaXNzIjoiZGVtby1pc3N1ZXIiLCJleHAiOjE3NTc4NTU3MzJ9.bl_bC5_bmyqNSHGnEY95C1bQG2s6MnFJZ6h5uloQXEo"
```

#### Output

```http
HTTP/1.1 200 OK
Content-Type: application/json
...

{
  "headers": {
    "Authorization": "Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "X-Consumer-Username": "demo-user",
    "X-Credential-Identifier": "demo-issuer"
  }
}
```

---

### Expired Token (after 60s)

```bash
curl -i http://localhost:8000/demo-jwt \
  -H "authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiYWRtaW4iOnRydWUsImlhdCI6MTc1Nzg1NTYzMiwiaXNzIjoiZGVtby1pc3N1ZXIiLCJleHAiOjE3NTc4NTU3MzJ9.bl_bC5_bmyqNSHGnEY95C1bQG2s6MnFJZ6h5uloQXEo"
```

#### Output

```http
HTTP/1.1 401 Unauthorized
Date: Sun, 14 Sep 2025 13:15:37 GMT
Content-Type: application/json; charset=utf-8
Connection: keep-alive
WWW-Authenticate: Bearer error="invalid_token"
Content-Length: 23
X-Kong-Response-Latency: 2
Server: kong/3.11.0.2-enterprise-edition
X-Kong-Request-Id: 432d7d02154b1d1e3df8dc5150a2b675

{"exp":"token expired"}
```

---

## 7. Summary

* Use jwt.io to generate tokens.
* Tokens can be passed in **headers** or **query params**.
* `iss` must match the consumer key.
* Supports **base64-encoded secrets**.
* Registered claims like `exp`, `nbf` can enforce token expiry.



---


