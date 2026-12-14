---
title: "Users"
description: "Platform users: the caller's own user and profile, the caller's script tokens, and the administrator's list, add, disable, re-enable and password reset."
---

Platform users: the caller's own user and profile, the caller's script tokens, and the administrator's list, add, disable, re-enable and password reset.

{/* AUTO-GENERATED CONTENT BELOW - DO NOT EDIT MANUALLY */}
{/* Generated from OpenAPI spec by generate-api-reference.py */}

## Endpoints

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/v1/users/me` | Get the current user |
| PATCH | `/api/v1/users/me` | Change the current user's name |
| GET | `/api/v1/users` | List users |
| POST | `/api/v1/users` | Add a user |
| POST | `/api/v1/users/{userId}/disable` | Disable a user |
| POST | `/api/v1/users/{userId}/enable` | Re-enable a user |
| POST | `/api/v1/users/{userId}/reset-password` | Reset a user's password |
| GET | `/api/v1/users/me/script-tokens` | List the current user's script tokens |
| POST | `/api/v1/users/me/script-tokens` | Register a script token |
| DELETE | `/api/v1/users/me/script-tokens/{scriptTokenId}` | Revoke a script token |

---

## Get the current user

<span class="api-method api-method-get">GET</span> `/api/v1/users/me`

Returns the caller's own user, and whether the caller is a Scala administrator. Any person may call it. `isScalaAdmin` only tells the web interface what to show: it never authorizes an action, and a failed check answers `false` rather than an error.

### Responses

**200** - The caller's user

```json
{
  "id": "user_2ZgB9rJ8aGkM4oYQe1Xf3sLpTnW",
  "signInName": "ada.lovelace@example.com",
  "firstName": "Ada",
  "lastName": "Lovelace",
  "isScalaAdmin": false
}
```

**401** - Unauthorized. `UNAUTHORIZED`: the request carries no valid person token. `USER_DISABLED`: the caller's user is disabled, holds an unexpired disable claim, or is no longer in the user pool. `SCRIPT_TOKEN_INVALID`: the request carries a script token that is unknown, revoked or past its end date.

```json
{
  "error": {
    "code": "USER_DISABLED",
    "message": "Your user is disabled."
  }
}
```

**500** - Internal error (`INTERNAL_ERROR`): a database error, including one met while admitting the caller.

```json
{
  "error": {
    "code": "INTERNAL_ERROR",
    "message": "Internal server error"
  }
}
```

**503** - Service unavailable (`IDENTITY_PROVIDER_UNAVAILABLE`): the identity provider timed out, throttled or could not be reached, or the request ran past its deadline, before anything changed. Retry later.

```json
{
  "error": {
    "code": "IDENTITY_PROVIDER_UNAVAILABLE",
    "message": "Service unavailable"
  }
}
```

---

## Change the current user's name

<span class="api-method api-method-patch">PATCH</span> `/api/v1/users/me`

Changes the caller's own first and last name, and returns the caller's user. Any person may call it with a signed-in session; a script token is refused. Only the names change: the username and email never do.

### Request Body

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `firstName` | string | Yes | First name. Trimmed, then 1 to 100 characters with no control characters. |
| `lastName` | string | Yes | Last name. Trimmed, then 1 to 100 characters with no control characters. |

```json
{
  "firstName": "Ada",
  "lastName": "King"
}
```

### Responses

**200** - The caller's user, with the new names

```json
{
  "id": "user_2ZgB9rJ8aGkM4oYQe1Xf3sLpTnW",
  "signInName": "ada.lovelace@example.com",
  "firstName": "Ada",
  "lastName": "King",
  "isScalaAdmin": false
}
```

**400** - Bad request (`VALIDATION_ERROR`): a body that is not JSON of this shape, a missing or malformed name, named in the message, or a body over 16 KiB.

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid fields: firstName"
  }
}
```

**401** - Unauthorized. `UNAUTHORIZED`: the request carries no valid person token. `USER_DISABLED`: the caller's user is disabled, holds an unexpired disable claim, or is no longer in the user pool. `SCRIPT_TOKEN_INVALID`: the request carries a script token that is unknown, revoked or past its end date.

```json
{
  "error": {
    "code": "UNAUTHORIZED",
    "message": "Unauthorized"
  }
}
```

**403** - Forbidden (`SESSION_REQUIRED`): the request was made with a script token. Changing the profile and managing script tokens need a signed-in session.

```json
{
  "error": {
    "code": "SESSION_REQUIRED",
    "message": "This action needs a signed-in session; a script token cannot perform it."
  }
}
```

**404** - Not found (`NOT_FOUND`): the caller's user no longer exists.

```json
{
  "error": {
    "code": "NOT_FOUND",
    "message": "User not found"
  }
}
```

**500** - Internal error (`INTERNAL_ERROR`): a database, sealing or identity-provider fault, including a database error met while admitting the caller.

```json
{
  "error": {
    "code": "INTERNAL_ERROR",
    "message": "Internal server error"
  }
}
```

**503** - Service unavailable (`IDENTITY_PROVIDER_UNAVAILABLE`): the identity provider timed out, throttled or could not be reached, or the request ran past its deadline, while admitting the caller. Retry later.

```json
{
  "error": {
    "code": "IDENTITY_PROVIDER_UNAVAILABLE",
    "message": "Service unavailable"
  }
}
```

---

## List users

<span class="api-method api-method-get">GET</span> `/api/v1/users`

Administrator only. Returns one page of the platform's users in the requested order, with the total number of users across all pages. The first page (no `cursor`) first brings the list into line with the user pool.

### Parameters

| Name | In | Type | Required | Description |
|------|-----|------|----------|-------------|
| `limit` | query | integer | No | Maximum number of users to return (default: 100). Values outside 1 to 100 are clamped into that range. |
| `cursor` | query | string | No | Opaque cursor: the `pagination.nextCursor` of the page before. Valid only with the `sort` it was returned under. |
| `sort` | query | string | No | Sort order: a single `field:direction` pair (e.g., `lastName:asc`). Sortable fields: `firstName`, `lastName`, `email`, `status`, `createdAt`. Default: `lastName:asc`. Compound (multi-field) sorts are not supported and return 400. |

### Responses

**200** - One page of users

```json
{
  "users": [
    {
      "id": "user_2ZgB9rJ8aGkM4oYQe1Xf3sLpTnW",
      "signInName": "ada.lovelace@example.com",
      "email": "ada.lovelace@example.com",
      "firstName": "Ada",
      "lastName": "Lovelace",
      "status": "active",
      "createdAt": "2026-11-02T14:30:00Z"
    }
  ],
  "pagination": {
    "count": 1,
    "hasMore": true,
    "nextCursor": "eyJsYXN0TmFtZSI6IkxvdmVsYWNlIn0="
  },
  "totalCount": 42
}
```

**400** - Bad request. `VALIDATION_ERROR`: an unknown sort field, or a compound sort. `INVALID_CURSOR`: a malformed cursor, or one returned under a different `sort`.

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid sort field: 'nickname'"
  }
}
```

**401** - Unauthorized. `UNAUTHORIZED`: the request carries no valid person token. `USER_DISABLED`: the caller's user is disabled, holds an unexpired disable claim, or is no longer in the user pool. `SCRIPT_TOKEN_INVALID`: the request carries a script token that is unknown, revoked or past its end date.

```json
{
  "error": {
    "code": "USER_DISABLED",
    "message": "Your user is disabled."
  }
}
```

**403** - Forbidden. `FORBIDDEN`: the caller is not a Scala administrator. `SESSION_REQUIRED`: the request was made with a script token; administrative actions need a signed-in session.

```json
{
  "error": {
    "code": "FORBIDDEN",
    "message": "You do not have permission to administer users."
  }
}
```

**429** - Too many requests (`RATE_LIMIT_EXCEEDED`): the caller's action allowance, shared by user administration and script-token registration and revocation, is used up. Retry later.

```json
{
  "error": {
    "code": "RATE_LIMIT_EXCEEDED",
    "message": "Too many requests. Retry later."
  }
}
```

**500** - Internal error (`INTERNAL_ERROR`): a database error, including one met while admitting the caller.

```json
{
  "error": {
    "code": "INTERNAL_ERROR",
    "message": "Internal server error"
  }
}
```

**503** - Service unavailable (`IDENTITY_PROVIDER_UNAVAILABLE`): the identity provider timed out, throttled or could not be reached, or the request ran past its deadline, before anything changed. Retry later.

```json
{
  "error": {
    "code": "IDENTITY_PROVIDER_UNAVAILABLE",
    "message": "Service unavailable"
  }
}
```

---

## Add a user

<span class="api-method api-method-post">POST</span> `/api/v1/users`

Administrator only. Creates a user in the user pool and returns it with a one-time password, which is shown once and cannot be retrieved again. No email is sent; the administrator passes the password on. An `Idempotency-Key` header is ignored, so no answer is stored for replay: a retry of the same request after the first add stood answers 409 `USER_EXISTS`, and the one-time password is only in the first answer.

### Request Body

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `firstName` | string | Yes | First name. Trimmed, then 1 to 100 characters with no control characters and no Unicode format characters (general category Cf). |
| `lastName` | string | Yes | Last name. Trimmed, then 1 to 100 characters with no control characters and no Unicode format characters (general category Cf). |
| `email` | string | Yes | Email address, which is also the sign-in name. Trimmed, then it must be ASCII with no control characters. Lowercased, it must then have one `@`, a non-empty local part, a domain containing a dot, no whitespace, and 12 to 128 characters. |

```json
{
  "firstName": "Ada",
  "lastName": "Lovelace",
  "email": "ada.lovelace@example.com"
}
```

### Responses

**201** - The user was added. The answer carries its one-time password.

```json
{
  "user": {
    "id": "user_2ZgB9rJ8aGkM4oYQe1Xf3sLpTnW",
    "signInName": "ada.lovelace@example.com",
    "email": "ada.lovelace@example.com",
    "firstName": "Ada",
    "lastName": "Lovelace",
    "status": "active",
    "createdAt": "2026-11-02T14:30:00Z"
  },
  "oneTimePassword": "<one-time-password>"
}
```

**400** - Bad request (`VALIDATION_ERROR`): a missing or malformed field, named in the message, or a body over 16 KiB.

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid email: must contain one '@'"
  }
}
```

**401** - Unauthorized. `UNAUTHORIZED`: the request carries no valid person token. `USER_DISABLED`: the caller's user is disabled, holds an unexpired disable claim, or is no longer in the user pool. `SCRIPT_TOKEN_INVALID`: the request carries a script token that is unknown, revoked or past its end date.

```json
{
  "error": {
    "code": "USER_DISABLED",
    "message": "Your user is disabled."
  }
}
```

**403** - Forbidden. `FORBIDDEN`: the caller is not a Scala administrator. `SESSION_REQUIRED`: the request was made with a script token; administrative actions need a signed-in session.

```json
{
  "error": {
    "code": "FORBIDDEN",
    "message": "You do not have permission to administer users."
  }
}
```

**409** - Conflict. `USER_EXISTS`: a user with this email already exists.

```json
{
  "error": {
    "code": "USER_EXISTS",
    "message": "A user with this email already exists."
  }
}
```

**429** - Too many requests (`RATE_LIMIT_EXCEEDED`): the caller's action allowance, shared by user administration and script-token registration and revocation, is used up. Retry later.

```json
{
  "error": {
    "code": "RATE_LIMIT_EXCEEDED",
    "message": "Too many requests. Retry later."
  }
}
```

**500** - Internal error. `INTERNAL_ERROR`: a database error, including one met while admitting the caller. `USER_ACTION_FAILED`: a step failed after the action began, and the user was put back as it was. `USER_ACTION_INCOMPLETE`: a step failed and putting the user back also failed; repeating the action brings the user into line.

```json
{
  "error": {
    "code": "USER_ACTION_FAILED",
    "message": "Internal server error"
  }
}
```

**503** - Service unavailable (`IDENTITY_PROVIDER_UNAVAILABLE`): the identity provider timed out, throttled or could not be reached, or the request ran past its deadline, before anything changed. Retry later.

```json
{
  "error": {
    "code": "IDENTITY_PROVIDER_UNAVAILABLE",
    "message": "Service unavailable"
  }
}
```

---

## Disable a user

<span class="api-method api-method-post">POST</span> `/api/v1/users/{userId}/disable`

Administrator only. Disables the user: they can no longer sign in, and their sessions and script tokens end. Disabling a user that is already disabled succeeds.

### Parameters

| Name | In | Type | Required | Description |
|------|-----|------|----------|-------------|
| `userId` | path | string | Yes | User ID (format: `user_<ksuid>`). |

### Responses

**200** - The disabled user

```json
{
  "id": "user_2ZgB9rJ8aGkM4oYQe1Xf3sLpTnW",
  "signInName": "ada.lovelace@example.com",
  "email": "ada.lovelace@example.com",
  "firstName": "Ada",
  "lastName": "Lovelace",
  "status": "disabled",
  "createdAt": "2026-11-02T14:30:00Z"
}
```

**401** - Unauthorized. `UNAUTHORIZED`: the request carries no valid person token. `USER_DISABLED`: the caller's user is disabled, holds an unexpired disable claim, or is no longer in the user pool. `SCRIPT_TOKEN_INVALID`: the request carries a script token that is unknown, revoked or past its end date.

```json
{
  "error": {
    "code": "USER_DISABLED",
    "message": "Your user is disabled."
  }
}
```

**403** - Forbidden. `FORBIDDEN`: the caller is not a Scala administrator. `SESSION_REQUIRED`: the request was made with a script token; administrative actions need a signed-in session.

```json
{
  "error": {
    "code": "FORBIDDEN",
    "message": "You do not have permission to administer users."
  }
}
```

**404** - Not found (`NOT_FOUND`): no user has this `userId`. This answer reaches only an administrator: the administrator check runs first, so any other caller is refused before the lookup and never learns whether the id exists.

```json
{
  "error": {
    "code": "NOT_FOUND",
    "message": "User 'user_2ZgB9rJ8aGkM4oYQe1Xf3sLpTnW' not found"
  }
}
```

**409** - Conflict. `SELF_DISABLE_NOT_ALLOWED`: the target is the caller. `USER_IS_ADMINISTRATOR`: the target is a Scala administrator. `USER_ACTION_IN_PROGRESS`: another disable, enable or password reset of this user is in progress.

```json
{
  "error": {
    "code": "SELF_DISABLE_NOT_ALLOWED",
    "message": "You cannot disable your own user."
  }
}
```

**429** - Too many requests (`RATE_LIMIT_EXCEEDED`): the caller's action allowance, shared by user administration and script-token registration and revocation, is used up. Retry later.

```json
{
  "error": {
    "code": "RATE_LIMIT_EXCEEDED",
    "message": "Too many requests. Retry later."
  }
}
```

**500** - Internal error. `INTERNAL_ERROR`: a database error, including one met while admitting the caller. `USER_ACTION_FAILED_STILL_ACTIVE`: a step of the disable's action task failed, and the user was put back as it was, except that any sessions the disable signed out stay signed out, any script tokens it revoked stay revoked, and a first call to the identity provider that failed may have applied. `USER_ACTION_INCOMPLETE`: a step failed and putting the user back also failed; repeating the action brings the user into line.

```json
{
  "error": {
    "code": "USER_ACTION_FAILED_STILL_ACTIVE",
    "message": "Internal server error"
  }
}
```

**503** - Service unavailable. `IDENTITY_PROVIDER_UNAVAILABLE`: the identity provider timed out, throttled or could not be reached, or the request ran past its deadline, before the disable's action task started; nothing changed. `USER_ACTION_UNAVAILABLE_STILL_ACTIVE`: the same causes met inside the disable's action task, including its claim; the disable did not finish. Retry later.

```json
{
  "error": {
    "code": "IDENTITY_PROVIDER_UNAVAILABLE",
    "message": "Service unavailable"
  }
}
```

---

## Re-enable a user

<span class="api-method api-method-post">POST</span> `/api/v1/users/{userId}/enable`

Administrator only. Re-enables a disabled user, who can then sign in again. No earlier session or script token comes back.

### Parameters

| Name | In | Type | Required | Description |
|------|-----|------|----------|-------------|
| `userId` | path | string | Yes | User ID (format: `user_<ksuid>`). |

### Responses

**200** - The re-enabled user

```json
{
  "id": "user_2ZgB9rJ8aGkM4oYQe1Xf3sLpTnW",
  "signInName": "ada.lovelace@example.com",
  "email": "ada.lovelace@example.com",
  "firstName": "Ada",
  "lastName": "Lovelace",
  "status": "active",
  "createdAt": "2026-11-02T14:30:00Z"
}
```

**401** - Unauthorized. `UNAUTHORIZED`: the request carries no valid person token. `USER_DISABLED`: the caller's user is disabled, holds an unexpired disable claim, or is no longer in the user pool. `SCRIPT_TOKEN_INVALID`: the request carries a script token that is unknown, revoked or past its end date.

```json
{
  "error": {
    "code": "USER_DISABLED",
    "message": "Your user is disabled."
  }
}
```

**403** - Forbidden. `FORBIDDEN`: the caller is not a Scala administrator. `SESSION_REQUIRED`: the request was made with a script token; administrative actions need a signed-in session.

```json
{
  "error": {
    "code": "FORBIDDEN",
    "message": "You do not have permission to administer users."
  }
}
```

**404** - Not found (`NOT_FOUND`): no user has this `userId`. This answer reaches only an administrator: the administrator check runs first, so any other caller is refused before the lookup and never learns whether the id exists.

```json
{
  "error": {
    "code": "NOT_FOUND",
    "message": "User 'user_2ZgB9rJ8aGkM4oYQe1Xf3sLpTnW' not found"
  }
}
```

**409** - Conflict. `USER_ALREADY_ACTIVE`: the user is already active. `USER_ACTION_IN_PROGRESS`: another disable, enable or password reset of this user is in progress.

```json
{
  "error": {
    "code": "USER_ALREADY_ACTIVE",
    "message": "The user is already active."
  }
}
```

**429** - Too many requests (`RATE_LIMIT_EXCEEDED`): the caller's action allowance, shared by user administration and script-token registration and revocation, is used up. Retry later.

```json
{
  "error": {
    "code": "RATE_LIMIT_EXCEEDED",
    "message": "Too many requests. Retry later."
  }
}
```

**500** - Internal error. `INTERNAL_ERROR`: a database error, including one met while admitting the caller. `USER_ACTION_FAILED`: a step failed after the action began, and the user was put back as it was. `USER_ACTION_INCOMPLETE`: a step failed and putting the user back also failed; repeating the action brings the user into line.

```json
{
  "error": {
    "code": "USER_ACTION_FAILED",
    "message": "Internal server error"
  }
}
```

**503** - Service unavailable (`IDENTITY_PROVIDER_UNAVAILABLE`): the identity provider timed out, throttled or could not be reached, or the request ran past its deadline, before anything changed. Retry later.

```json
{
  "error": {
    "code": "IDENTITY_PROVIDER_UNAVAILABLE",
    "message": "Service unavailable"
  }
}
```

---

## Reset a user's password

<span class="api-method api-method-post">POST</span> `/api/v1/users/{userId}/reset-password`

Administrator only. Replaces an active user's password with a one-time password, which is shown once and cannot be retrieved again. The user's earlier password stops working, and their next sign-in asks them to choose a new one. Takes no request body. An `Idempotency-Key` header is ignored, with any value, so no answer of this operation is stored for replay.

### Parameters

| Name | In | Type | Required | Description |
|------|-----|------|----------|-------------|
| `userId` | path | string | Yes | User ID (format: `user_<ksuid>`). |

### Responses

**200** - The password was reset. The answer carries the one-time password.

```json
{
  "user": {
    "id": "user_2ZgB9rJ8aGkM4oYQe1Xf3sLpTnW",
    "signInName": "ada.lovelace@example.com",
    "email": "ada.lovelace@example.com",
    "firstName": "Ada",
    "lastName": "Lovelace",
    "status": "active",
    "createdAt": "2026-11-02T14:30:00Z"
  },
  "oneTimePassword": "<one-time-password>"
}
```

**401** - Unauthorized. `UNAUTHORIZED`: the request carries no valid person token. `USER_DISABLED`: the caller's user is disabled, holds an unexpired disable claim, or is no longer in the user pool. `SCRIPT_TOKEN_INVALID`: the request carries a script token that is unknown, revoked or past its end date.

```json
{
  "error": {
    "code": "USER_DISABLED",
    "message": "Your user is disabled."
  }
}
```

**403** - Forbidden. `FORBIDDEN`: the caller is not a Scala administrator. `SESSION_REQUIRED`: the request was made with a script token; administrative actions need a signed-in session.

```json
{
  "error": {
    "code": "FORBIDDEN",
    "message": "You do not have permission to administer users."
  }
}
```

**404** - Not found (`NOT_FOUND`): no user has this `userId`, or the identity provider no longer holds the user. This answer reaches only an administrator: the administrator check runs first, so any other caller is refused before the lookup and never learns whether the id exists.

```json
{
  "error": {
    "code": "NOT_FOUND",
    "message": "User 'user_2ZgB9rJ8aGkM4oYQe1Xf3sLpTnW' not found"
  }
}
```

**409** - Conflict. `SELF_RESET_NOT_ALLOWED`: the target is the caller. `USER_IS_ADMINISTRATOR`: the target is a Scala administrator. `USER_NOT_ACTIVE`: the user is disabled. `USER_ACTION_IN_PROGRESS`: another disable, enable or password reset of this user is in progress.

```json
{
  "error": {
    "code": "SELF_RESET_NOT_ALLOWED",
    "message": "You cannot reset your own password."
  }
}
```

**429** - Too many requests (`RATE_LIMIT_EXCEEDED`): the caller's action allowance, shared by user administration and script-token registration and revocation, is used up. Retry later.

```json
{
  "error": {
    "code": "RATE_LIMIT_EXCEEDED",
    "message": "Too many requests. Retry later."
  }
}
```

**500** - Internal error. `INTERNAL_ERROR`: a database error, including one met while admitting the caller; a failed claim write answers 503 instead. `USER_ACTION_FAILED`: the identity provider refused or failed the password change, and the user's row is unchanged. A failure other than a refusal may still have applied, so the earlier password may no longer work. Reset again.

```json
{
  "error": {
    "code": "USER_ACTION_FAILED",
    "message": "Internal server error"
  }
}
```

**503** - Service unavailable (`IDENTITY_PROVIDER_UNAVAILABLE`): the identity provider failed while admitting the caller or during an administrator check, the request ran past its deadline while admitting the caller, the user's claim could not be written, or the password change timed out, was throttled, met a provider server error or could not reach the provider. A password change that failed this way may still have applied, so the earlier password may no longer work. Reset again.

```json
{
  "error": {
    "code": "IDENTITY_PROVIDER_UNAVAILABLE",
    "message": "Service unavailable"
  }
}
```

---

## List the current user's script tokens

<span class="api-method api-method-get">GET</span> `/api/v1/users/me/script-tokens`

Returns the caller's active script tokens, newest first. The list is not paginated: a person holds at most 10 active script tokens, so it always fits one answer. No token is ever shown, only its name, last 6 characters and dates. Any person may call it with a signed-in session; a script token is refused.

### Responses

**200** - The caller's active script tokens, newest first

```json
{
  "scriptTokens": [
    {
      "id": "stok_2ZgC4kP7bHnL5pZRf2Yg4tMqUoX",
      "name": "Nightly sweep",
      "displaySuffix": "x7Qk2m",
      "createdAt": "2026-11-02T14:30:00Z",
      "expiresAt": "2027-11-02T14:30:00Z",
      "lastUsedAt": "2026-11-03T09:15:00Z"
    }
  ]
}
```

**401** - Unauthorized. `UNAUTHORIZED`: the request carries no valid person token. `USER_DISABLED`: the caller's user is disabled, holds an unexpired disable claim, or is no longer in the user pool. `SCRIPT_TOKEN_INVALID`: the request carries a script token that is unknown, revoked or past its end date.

```json
{
  "error": {
    "code": "UNAUTHORIZED",
    "message": "Unauthorized"
  }
}
```

**403** - Forbidden (`SESSION_REQUIRED`): the request was made with a script token. Changing the profile and managing script tokens need a signed-in session.

```json
{
  "error": {
    "code": "SESSION_REQUIRED",
    "message": "This action needs a signed-in session; a script token cannot perform it."
  }
}
```

**500** - Internal error (`INTERNAL_ERROR`): a database error, including one met while admitting the caller.

```json
{
  "error": {
    "code": "INTERNAL_ERROR",
    "message": "Internal server error"
  }
}
```

**503** - Service unavailable (`IDENTITY_PROVIDER_UNAVAILABLE`): the identity provider timed out, throttled or could not be reached, or the request ran past its deadline, while admitting the caller. Retry later.

```json
{
  "error": {
    "code": "IDENTITY_PROVIDER_UNAVAILABLE",
    "message": "Service unavailable"
  }
}
```

---

## Register a script token

<span class="api-method api-method-post">POST</span> `/api/v1/users/me/script-tokens`

Registers a script token for the caller: the refresh token the browser received from Cognito when the person signed in for this registration, no more than ten minutes earlier. The answer describes the token and never carries it. A person holds at most 10 active script tokens; each stops working a year after its sign-in. Any person may call it with a signed-in session; a script token is refused. An `Idempotency-Key` header is ignored, with any value, so no request of this operation is stored for replay.

### Request Body

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `name` | string | Yes | A name for the token. Trimmed, then 1 to 100 characters with no control characters. |
| `refreshToken` | string | Yes | The refresh token Cognito returned to the browser when the person signed in for this registration. It is sent only here, and no response returns it. |

```json
{
  "name": "Nightly sweep",
  "refreshToken": "<refresh-token>"
}
```

### Responses

**201** - The script token was registered. The answer describes it and never carries the token.

```json
{
  "id": "stok_2ZgC4kP7bHnL5pZRf2Yg4tMqUoX",
  "name": "Nightly sweep",
  "displaySuffix": "x7Qk2m",
  "createdAt": "2026-11-02T14:30:00Z",
  "expiresAt": "2027-11-02T14:30:00Z"
}
```

**400** - Bad request (`VALIDATION_ERROR`): a missing or malformed name, named in the message; a token Cognito rejects; a token of another client or another person; a sign-in older than ten minutes; a token already registered; or a body over 16 KiB.

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "refreshToken is not a valid script token"
  }
}
```

**401** - Unauthorized. `UNAUTHORIZED`: the request carries no valid person token. `USER_DISABLED`: the caller's user is disabled, holds an unexpired disable claim, or is no longer in the user pool. `SCRIPT_TOKEN_INVALID`: the request carries a script token that is unknown, revoked or past its end date.

```json
{
  "error": {
    "code": "UNAUTHORIZED",
    "message": "Unauthorized"
  }
}
```

**403** - Forbidden (`SESSION_REQUIRED`): the request was made with a script token. Changing the profile and managing script tokens need a signed-in session.

```json
{
  "error": {
    "code": "SESSION_REQUIRED",
    "message": "This action needs a signed-in session; a script token cannot perform it."
  }
}
```

**409** - Conflict. `SCRIPT_TOKEN_LIMIT_REACHED`: the caller already has 10 active script tokens.

```json
{
  "error": {
    "code": "SCRIPT_TOKEN_LIMIT_REACHED",
    "message": "You already have 10 script tokens. Revoke one to create another."
  }
}
```

**429** - Too many requests (`RATE_LIMIT_EXCEEDED`): the caller's action allowance, shared by user administration and script-token registration and revocation, is used up. Retry later.

```json
{
  "error": {
    "code": "RATE_LIMIT_EXCEEDED",
    "message": "Too many requests. Retry later."
  }
}
```

**500** - Internal error (`INTERNAL_ERROR`): a database error, including one met while admitting the caller.

```json
{
  "error": {
    "code": "INTERNAL_ERROR",
    "message": "Internal server error"
  }
}
```

**503** - Service unavailable (`IDENTITY_PROVIDER_UNAVAILABLE`): KMS or Cognito failed, timed out or could not be reached before anything was stored, or the identity provider failed while admitting the caller. Retry later.

```json
{
  "error": {
    "code": "IDENTITY_PROVIDER_UNAVAILABLE",
    "message": "Service unavailable"
  }
}
```

---

## Revoke a script token

<span class="api-method api-method-delete">DELETE</span> `/api/v1/users/me/script-tokens/{scriptTokenId}`

Revokes one of the caller's script tokens: it stops working at once. Any person may call it with a signed-in session; a script token is refused.

### Parameters

| Name | In | Type | Required | Description |
|------|-----|------|----------|-------------|
| `scriptTokenId` | path | string | Yes | Script token ID (format: `stok_<ksuid>`). |

### Responses

**204** - The script token was revoked

**401** - Unauthorized. `UNAUTHORIZED`: the request carries no valid person token. `USER_DISABLED`: the caller's user is disabled, holds an unexpired disable claim, or is no longer in the user pool. `SCRIPT_TOKEN_INVALID`: the request carries a script token that is unknown, revoked or past its end date.

```json
{
  "error": {
    "code": "UNAUTHORIZED",
    "message": "Unauthorized"
  }
}
```

**403** - Forbidden (`SESSION_REQUIRED`): the request was made with a script token. Changing the profile and managing script tokens need a signed-in session.

```json
{
  "error": {
    "code": "SESSION_REQUIRED",
    "message": "This action needs a signed-in session; a script token cannot perform it."
  }
}
```

**404** - Not found (`NOT_FOUND`): the id is malformed, unknown, revoked, expired or another person's token. Every case gets this one answer, so it never says whether another person's token exists.

```json
{
  "error": {
    "code": "NOT_FOUND",
    "message": "Script token not found"
  }
}
```

**429** - Too many requests (`RATE_LIMIT_EXCEEDED`): the caller's action allowance, shared by user administration and script-token registration and revocation, is used up. Retry later.

```json
{
  "error": {
    "code": "RATE_LIMIT_EXCEEDED",
    "message": "Too many requests. Retry later."
  }
}
```

**500** - Internal error (`INTERNAL_ERROR`): a database error, including one met while admitting the caller.

```json
{
  "error": {
    "code": "INTERNAL_ERROR",
    "message": "Internal server error"
  }
}
```

**503** - Service unavailable (`IDENTITY_PROVIDER_UNAVAILABLE`): the identity provider timed out, throttled or could not be reached, or the request ran past its deadline, while admitting the caller. Retry later.

```json
{
  "error": {
    "code": "IDENTITY_PROVIDER_UNAVAILABLE",
    "message": "Service unavailable"
  }
}
```

---
