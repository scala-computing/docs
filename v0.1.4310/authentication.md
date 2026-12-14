---
title: "Authentication"
description: "The Network Simulation API uses bearer token authentication. All API requests require a valid JWT token in the Authorization header."
---

The Network Simulation API uses bearer token authentication. All API requests require a valid JWT token in the `Authorization` header.

## Obtaining a Token

Your Scala contact will give you the base URL for your environment. The examples on this page show it as `https://api.scalacomputing.com`. Get a token in one of the two ways below: [sign in with your password](#sign-in-with-your-password) for work at your keyboard, or [use a script token](#use-a-script-token) for a script that should not hold your password.

Both ways call Amazon Cognito with the AWS CLI (`aws cognito-idp initiate-auth`). Your Scala contact will also give you your environment's three sign-in settings:

- the region, which you pass as `--region`;
- the sign-in client ID, the client you sign in to with your password;
- the script client ID, the client a script token belongs to.

Both examples keep the secret off the command line, where the process list and your shell history would show it. They write it to a file only your user can read, in a private directory, and pass the file to the AWS CLI with `--cli-input-json`. Each prints only the access token, never the refresh or ID token.

### Sign in with your password

Sign in with your work email in lowercase and your password. If your user existed before user administration came to your environment, sign in with the sign-in name the user list shows instead; ask your administrator for it. If you hold only a one-time password, sign in to the web interface first and choose your own password there.

The sign-in request is this JSON, with the `USER_PASSWORD_AUTH` flow and the sign-in client ID:

```json
{
  "AuthFlow": "USER_PASSWORD_AUTH",
  "ClientId": "<sign-in client ID>",
  "AuthParameters": {
    "USERNAME": "<your sign-in name>",
    "PASSWORD": "<your password>"
  }
}
```

You can write that file with an editor: create it as the first two lines below do, and edit the file that `$signin` names. Or let the example write it: `read -rs` reads the password without showing it, and `jq -Rn` reads it from standard input, escapes any `"` or `\` in it, and writes the JSON. Replace `<region>`, `<sign-in client ID>` and `<your sign-in name>` with your values, the last being your work email in lowercase, or the sign-in name the user list shows:

```bash
mkdir -p "$HOME/.scala" && chmod 700 "$HOME/.scala"
signin=$(mktemp "$HOME/.scala/sign-in.XXXXXX")

read -rs -p "Password: " SCALA_PASSWORD; echo
jq -Rn 'input as $p | {
  AuthFlow: "USER_PASSWORD_AUTH",
  ClientId: "<sign-in client ID>",
  AuthParameters: {USERNAME: "<your sign-in name>", PASSWORD: $p}
}' <<< "$SCALA_PASSWORD" > "$signin"
unset SCALA_PASSWORD

SCALA_API_TOKEN=$(aws cognito-idp initiate-auth --region <region> \
  --cli-input-json "file://$signin" \
  --query 'AuthenticationResult.AccessToken' --output text)
rm -f "$signin"

if [ -z "$SCALA_API_TOKEN" ] || [ "$SCALA_API_TOKEN" = "None" ]; then
  echo "No token: the sign-in failed (see the error above) or Cognito asked for another step. Sign in to the web interface to set your password, or use a script token." >&2
fi
```

The `AccessToken` it prints is your bearer token for every API call, as [Using Your Token](#using-your-token) shows.

If `SCALA_API_TOKEN` is `None`, Cognito answered with a challenge instead of tokens:

- **A one-time password still to change.** Sign in to the web interface first and choose your password, then run the example again.
- **Multi-factor sign-in.** This example cannot answer the sign-in code. Use a script token instead.

A password file is for a short sign-in only, and the example deletes it right after. If the example stops before its `rm`, delete the file that `$signin` names. A script that runs unattended uses a script token instead.

### Use a script token

A script token is a personal, long-lived credential for a script. A script trades it with Cognito for a short-lived access token, and sends that access token as its bearer token. Make one in your profile in the web interface: give it a name, and enter your password, and the sign-in code if your sign-in asks for one. The full token is shown once, when it is made.

A script token acts as you. A request made with its access token can do what you can do through the API, starting simulations and reading platform settings included, and what it creates shows you as its creator. `GET /api/v1/users/me` answers it. It cannot take the nine actions that `SESSION_REQUIRED` under [Authentication Errors](#authentication-errors) lists: managing users, changing your profile, and listing, making or revoking script tokens all need you signed in.

**Keep it secret.** A script token works like a password for a year. Never commit it, put it in CI logs, or paste it into chat or tickets. Keep it in a secrets manager, or in a mode-600 file only your user can read.

The refresh request is this JSON, with the `REFRESH_TOKEN_AUTH` flow and the script client ID:

```json
{
  "AuthFlow": "REFRESH_TOKEN_AUTH",
  "ClientId": "<script client ID>",
  "AuthParameters": {
    "REFRESH_TOKEN": "<your script token>"
  }
}
```

Store it once, in a mode-600 file under a private directory, by pasting the token at the prompt. Replace `<script client ID>` with your value:

```bash
mkdir -p "$HOME/.scala" && chmod 700 "$HOME/.scala"
install -m 600 /dev/null "$HOME/.scala/script-token.json"

read -rs -p "Script token: " SCALA_SCRIPT_TOKEN; echo
jq -Rn 'input as $t | {
  AuthFlow: "REFRESH_TOKEN_AUTH",
  ClientId: "<script client ID>",
  AuthParameters: {REFRESH_TOKEN: $t}
}' <<< "$SCALA_SCRIPT_TOKEN" > "$HOME/.scala/script-token.json"
unset SCALA_SCRIPT_TOKEN
```

Your script then gets an access token from that file. Replace `<region>` with your value:

```bash
SCALA_API_TOKEN=$(aws cognito-idp initiate-auth --region <region> \
  --cli-input-json "file://$HOME/.scala/script-token.json" \
  --query 'AuthenticationResult.AccessToken' --output text)

if [ -z "$SCALA_API_TOKEN" ] || [ "$SCALA_API_TOKEN" = "None" ]; then
  echo "No token: the script token was not accepted." >&2
  exit 1
fi
```

The access token lasts five minutes. Get a new one from the same file before it expires, as [Token Refresh](#token-refresh) describes.

A script token stops working when:

- you revoke it in your profile;
- an administrator disables you. A disable stops every one of your script tokens for good: re-enabling you brings none back, so you make a new one;
- a year has passed since the sign-in that made it.

An administrator's reset of your password does not stop a script token, so changing or resetting a password is never the way to cut one off. Revoke it in your profile.

Where a stopped token is refused:

- A revoked, expired or disabled person's script token fails at the `initiate-auth` refresh with Cognito's `NotAuthorizedException`.
- An access token already issued from it, which lasts up to five minutes, is refused by Scala with 401 `SCRIPT_TOKEN_INVALID`, or with 401 `USER_DISABLED` when its person is disabled.

If a script token, or a machine that holds one, may have leaked, revoke the token in your profile, or ask an administrator to disable your user. If your password may have leaked, also revoke each of your script tokens. A lost token cannot be shown again: revoke it and make a new one.

### Machine-to-Machine Tokens

Client-credentials (machine-to-machine) tokens are for Scala's own services and are not supported for customer use. Send a token for a person in your organization, as [Using Your Token](#using-your-token) shows.

## Token Refresh

A token is valid until the time in its `exp` claim, in seconds since the Unix epoch. If you sign in through Cognito, its answer also gives the token's lifetime in seconds, as `ExpiresIn`. A request made with an expired token returns `401 Unauthorized`. A client that runs longer than one token's lifetime, or reuses a saved token across runs, must get a new token before the old one expires, the way [Obtaining a Token](#obtaining-a-token) describes. A script refreshes its access token by the same rule, with the call in [Use a script token](#use-a-script-token).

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
  -H "Authorization: Bearer $SCALA_API_TOKEN" \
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

### 401 USER_DISABLED

Returned when the token's person has been disabled, whether the request carries a sign-in token or an access token from a script token. An administrator can re-enable the person; their script tokens stay stopped.

```json
{
  "error": {
    "code": "USER_DISABLED",
    "message": "This user is disabled."
  }
}
```

### 401 SCRIPT_TOKEN_INVALID

Returned when the request carries an access token from a script token that was revoked, is past its year, or does not match a script token made in your profile.

```json
{
  "error": {
    "code": "SCRIPT_TOKEN_INVALID",
    "message": "The script token is not valid."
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

### 403 SESSION_REQUIRED

Returned when a request made with a script token calls one of these nine actions, which need a signed-in session, even for an administrator's token:

- `GET /api/v1/users`
- `POST /api/v1/users`
- `POST /api/v1/users/{userId}/disable`
- `POST /api/v1/users/{userId}/enable`
- `POST /api/v1/users/{userId}/reset-password`
- `PATCH /api/v1/users/me`
- `GET /api/v1/users/me/script-tokens`
- `POST /api/v1/users/me/script-tokens`
- `DELETE /api/v1/users/me/script-tokens/{scriptTokenId}`

```json
{
  "error": {
    "code": "SESSION_REQUIRED",
    "message": "This action needs a signed-in session; a script token cannot perform it."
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
