---
title: "Authentication"
description: "The Network Simulation API uses bearer token authentication. All API requests require a valid JWT token in the Authorization header."
---

The Network Simulation API uses bearer token authentication. All API requests require a valid JWT token in the `Authorization` header.

## Obtaining a Token

Your Scala contact will give you the base URL for your environment and tell you how to get a token for your account.

### Machine-to-Machine Tokens

Client-credentials (machine-to-machine) tokens are for Scala's own services and are not supported for customer use. Send a token for a person in your organization, as [Using Your Token](#using-your-token) shows.

## Token Refresh

A token is valid until the time in its `exp` claim, in seconds since the Unix epoch. If you sign in through Cognito, its answer also gives the token's lifetime in seconds, as `ExpiresIn`. A request made with an expired token returns `401 Unauthorized`. A client that runs longer than one token's lifetime, or reuses a saved token across runs, must get a new token before the old one expires, the way your Scala contact described for your account.

### Refresh Rules

1. **Record when the token expires.** Read the expiry from the token's `exp` claim, or compute it as the time of the sign-in plus `ExpiresIn`. Do not hard-code a lifetime.
2. **Get a new token 60 seconds early.** Before each request, get a new token if the current one expires within 60 seconds. The margin covers clock skew and requests still in flight when the token expires.
3. **Reuse the token.** Cache the token and send it on every request until it needs replacing. Do not get a new token per API call. If you persist it across runs, treat it as a secret: store it in a file only your user can read.
4. **Replace it once, not per thread.** In a concurrent client, let one caller get the new token while the others wait for it and reuse the result.

### Python Client

A client built from a token with `AuthenticatedClient(token=...)` sends that token and does not replace it. Create a new client with a new token before the old token expires, following the [refresh rules](#refresh-rules).

## Using Your Token

Include the token in the `Authorization` header:

```bash
curl -X GET "https://api.scalacomputing.com/api/v1/workspaces" \
  -H "Authorization: Bearer YOUR_TOKEN_HERE" \
  -H "Content-Type: application/json"
```

## Authentication Errors

### 401 Unauthorized

Returned when:
- No token is provided
- The token is invalid or malformed
- The token has expired

```json
{
  "error": {
    "code": "UNAUTHORIZED",
    "message": "Invalid or missing authentication token"
  }
}
```

### 403 Forbidden

Returned when the token is valid but lacks permission for the requested resource:

```json
{
  "error": {
    "code": "FORBIDDEN", 
    "message": "You do not have access to this resource"
  }
}
```

## Token Best Practices

1. **Store securely** - Use environment variables or a secrets manager
2. **Replace before expiry** - A token expires at the time in its `exp` claim; see [Token Refresh](#token-refresh)
3. **Never log tokens** - Ensure your logging doesn't capture authentication headers
4. **Use HTTPS in production** - Tokens should never be sent over unencrypted connections

## Environment Variable Example

Set your token as an environment variable:

```bash
export SCALA_API_TOKEN="your_token_here"
```

Then use it in your scripts:

```bash
curl -X GET "https://api.scalacomputing.com/api/v1/workspaces" \
  -H "Authorization: Bearer $SCALA_API_TOKEN"
```

## SDK Authentication

If using the Rust SDK, configure the client with your token:

```rust
use central_client::{Client, ClientConfig};

let config = ClientConfig::new("https://api.scalacomputing.com")?
    .with_bearer_token(std::env::var("SCALA_API_TOKEN")?);
let client = Client::new(config)?;
```

The Rust client sends the token it was built with and does not replace it. Get a new token and build a new client before the token expires, following the [refresh rules](#refresh-rules).

See the [SDK Guide](https://github.com/scala-computing/scala/blob/main/code/scala-openapi/docs/CUSTOMER_SDK_GUIDE.md) for more details.
