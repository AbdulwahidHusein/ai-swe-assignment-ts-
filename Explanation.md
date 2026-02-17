# Explanation

## What was the bug?

When `request(..., { api: true })` was called with `oauth2Token` set to a **plain object** (e.g. `{ accessToken: "stale", expiresAt: 0 }`) instead of an `OAuth2Token` instance, the client did not refresh the token and did not set the `Authorization` header. Callers received a response with no `Authorization` header instead of a refreshed token.

## Why did it happen?

`TokenState` allows `OAuth2Token | Record<string, unknown> | null`. The refresh condition only treated as "invalid" either a falsy token or an `OAuth2Token` instance that was expired. A plain object is truthy and is not an instance of `OAuth2Token`, so the condition was false and refresh was skipped. The header is only set when `oauth2Token instanceof OAuth2Token`, so for a plain object no header was set.

## Why does your fix actually solve it?

The fix adds `!(this.oauth2Token instanceof OAuth2Token)` to the refresh condition. So we now refresh when: token is missing, or token is not an `OAuth2Token` (e.g. plain object), or token is an expired `OAuth2Token`. After refresh, `oauth2Token` is a valid `OAuth2Token`, so the existing `instanceof` check correctly sets the `Authorization` header.

## What's one realistic case / edge case your tests still don't cover?

**Concurrent requests with an expired token:** If two requests with `api: true` run at once while the token is expired, both may call `refreshOAuth2()`; the tests don’t cover this. In practice both would still get a valid header, but we don’t assert that and we don’t test that we avoid duplicate refresh calls. A more robust implementation could use a single in-flight refresh promise.
