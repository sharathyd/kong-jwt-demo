# JWT Payload Injection with Kong

This demo shows how to inject JWT token payloads into upstream requests using the **Kong pre-function plugin**.  
The plugin decodes the JWT payload, extracts claim values, and sets them as HTTP headers before forwarding the request downstream.

---

## Prerequisites

- Kong Gateway running (DB or DB-less mode).
- JWT plugin already configured for a service/route (see previous JWT example).
- A valid JWT token signed with RS256 or HS256.

---

## Lua Code for Pre-Function Plugin

The following Lua code is injected into the **pre-function plugin** to decode the JWT payload and forward claims as headers:

```lua
local function b64url_decode(input) 
  input = input:gsub("-", "+"):gsub("_", "/") 
  local pad = #input % 4 
  if pad == 2 then 
    input = input .. "==" 
  elseif pad == 3 then 
    input = input .. "=" 
  end 
  return ngx.decode_base64(input) 
end 

local function safe_decode_payload(token) 
  if not token then return nil, "no token" end 
  token = token:gsub("^%s*[Bb]earer%s+", "") 

  local parts = {} 
  for part in string.gmatch(token, "([^.]+)") do 
    table.insert(parts, part) 
  end 

  if #parts < 2 then return nil, "invalid token format" end 
  return b64url_decode(parts[2]) 
end 

-- helper to extract claim value from raw JSON string 
local function extract_claim(payload_json, claim) 
  -- match "claim":"value" (string claims) 
  local value = payload_json:match('"' .. claim .. '":"([^"]+)"') 
  if not value then 
    -- match "claim":true/false/123 (non-string claims) 
    value = payload_json:match('"' .. claim .. '":([%w%.%-]+)') 
  end 
  return value 
end 

-- main program 
local header = kong.request.get_header("authorization") 
local payload_json = safe_decode_payload(header) 

if payload_json then 
  local inject_claims = { "iss", "sub", "email", "name", "admin" } 
  for _, claim in ipairs(inject_claims) do 
    local v = extract_claim(payload_json, claim) 
    if v then 
      kong.service.request.set_header("x-jwt-claim-" .. claim, v) 
    end 
  end 
  -- also forward the entire payload as a backup 
  kong.service.request.set_header("x-jwt-payload", payload_json) 
end
````

---

## Add Pre-Function Plugin to the Service

```bash
curl -i -X POST http://localhost:8001/services/401a88f5-cfcd-4a64-ae2f-243342917f46/plugins \
  --data "name=pre-function" \
  --data "config.access[1]=
local function b64url_decode(input)
  input = input:gsub('-', '+'):gsub('_', '/')
  local pad = #input % 4
  if pad == 2 then
    input = input .. '=='
  elseif pad == 3 then
    input = input .. '='
  end
  return ngx.decode_base64(input)
end

local function safe_decode_payload(token)
  if not token then return nil, 'no token' end
  token = token:gsub('^%s*[Bb]earer%s+', '')

  local parts = {}
  for part in string.gmatch(token, '([^.]+)') do
    table.insert(parts, part)
  end

  if #parts < 2 then return nil, 'invalid token format' end
  return b64url_decode(parts[2])
end

local function extract_claim(payload_json, claim)
  local value = payload_json:match('\"' .. claim .. '\":\"([^\"]+)\"')
  if not value then
    value = payload_json:match('\"' .. claim .. '\":([%w%.%-]+)')
  end
  return value
end

local header = kong.request.get_header('authorization')
local payload_json = safe_decode_payload(header)

if payload_json then
  local inject_claims = { 'iss', 'sub', 'email', 'name', 'admin' }
  for _, claim in ipairs(inject_claims) do
    local v = extract_claim(payload_json, claim)
    if v then
      kong.service.request.set_header('x-jwt-claim-' .. claim, v)
    end
  end
  kong.service.request.set_header('x-jwt-payload', payload_json)
end"
```

✅ **Expected Response:**

```json
HTTP/1.1 201 Created
Content-Type: application/json; charset=utf-8
{"updated_at":1757919377,"created_at":1757919377,"service":{"id":"401a88f5-cfcd-4a64-ae2f-243342917f46"},"name":"pre-function","enabled":true}
```

---

## Test the Request with JWT Token

```bash
curl -i http://localhost:8000/demo-jwt \
  -H "authorization: Bearer eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiYWRtaW4iOnRydWUsImlhdCI6MTc1Nzg1ODkyOSwiaXNzIjoiZGVtby1pc3N1ZXIyIn0.pQaxj1IRSxpewAgNGMqq9f6qjV0DD_zxN-HjNQPetvKu9t4kaUeqJvReQr8EQplmElpeXrjoRADRYsddzatFqGKj2sd3KNldWUuWr3zUlv2r7vC1cn_2VWIXMtvMRpibN8JOiYRr71_rNKp1cT6F7Z6BvQsg7yblL1FkOwmfGrQiRKpZaNh0uBxPLkOkSaRSViX-yWuPZn8vO2ka5Y0oFXj7UdHmH0bHvXn-LjraySB6GU8vh5Lh6zP9OB8GbKOkpQ3Rojjan3QXz6Rn1EUJfH6kyV8ZmWNedMg6Db7l0eCxfKfFtBFhIiOV41W96kUpDh4hIR2obsoCc-JzzlLrcQ"
```

✅ **Expected Response:**

```json
HTTP/1.1 200 OK
Content-Type: application/json
{
  "headers": {
    "X-Consumer-Username": "demo-user2",
    "X-Credential-Identifier": "demo-issuer2",
    "X-Jwt-Claim-Admin": "true",
    "X-Jwt-Claim-Iss": "demo-issuer2",
    "X-Jwt-Claim-Name": "John Doe",
    "X-Jwt-Claim-Sub": "1234567890",
    "X-Jwt-Payload": "{\"sub\":\"1234567890\",\"name\":\"John Doe\",\"admin\":true,\"iat\":1757858929,\"iss\":\"demo-issuer2\"}"
  }
}
```

---

## ✅ Summary

* The **pre-function plugin** extracts JWT payload values from the token.

* Each claim is injected into the upstream request as headers:

  ```
  X-Jwt-Claim-Admin: true
  X-Jwt-Claim-Iss: demo-issuer2
  X-Jwt-Claim-Name: John Doe
  X-Jwt-Claim-Sub: 1234567890
  ```

* The **entire raw JWT payload** is also forwarded via `X-Jwt-Payload`.
* Downstream services can now consume JWT claims directly from headers without parsing JWTs.

## Key Benefits

* Offloads JWT decoding from downstream services.

* Makes claims easily consumable as HTTP headers.

* Flexible: you can choose which claims to inject.

* Useful for legacy services that cannot parse JWTs.

This allows downstream services to directly consume JWT claims as headers without decoding the token again.

 

