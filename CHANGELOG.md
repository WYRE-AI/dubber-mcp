# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Security

- Bump vite to 8.4.3 (via lockfile refresh) to fix CVE-2026-140097 / GHSA-p4f5-76q4-ffq7 in the dev server (WYREAI-2194).

### Fixed (WYREAI-567, recordings list timeout)

- `dubber_recordings_list` no longer times out at the gateway on a whole-account date range.
  The walk now stops after 20 s (a slow page included) and returns what it collected with
  `timeBudgetReached: true` and a `nextCursor`. If the first page itself takes longer, the call
  returns a clear error. The walk also stops reading pages once the collected recordings fill
  the 60,000-character result, instead of fetching pages that are then trimmed away. Request
  parameters, tools and tiers are unchanged.

Restores the v1.1.0 tool surface (WYREAI-567). v2.0.0 removed 23 tools; this release puts
them back unchanged and keeps the v2.0.0 additions, so every v1.1.0 tool name exists again.
The v2.0.0 read-tool migration notes below still apply to callers coming from v1.1.0: read
`dubber_users_list` / `dubber_dub_points_list` results from the `users` / `dub_points` field,
and drop `query` from `dubber_recordings_list`.

### Fixed

- Restored, exactly as in v1.1.0 (definitions, annotations, tiers): the 20 write and admin tools
  (`dubber_groups_create_child`, `dubber_groups_create_unidentified_recording`,
  `dubber_accounts_create`, `dubber_accounts_update`, `dubber_recordings_create`,
  `dubber_recordings_delete`, `dubber_recordings_update_metadata`,
  `dubber_recordings_add_tags`, `dubber_recordings_delete_tags`,
  `dubber_recordings_initiate_multipart_upload`, `dubber_recordings_complete_upload`,
  `dubber_users_create`, `dubber_users_update`, `dubber_users_delete`,
  `dubber_notifications_create`, `dubber_notifications_update`,
  `dubber_notifications_activate`, `dubber_notifications_delete`, `dubber_dub_points_create`,
  `dubber_oauth_revoke_token`), plus `dubber_recordings_get_upload_target`,
  `dubber_notifications_list_unclaimed` and `dubber_groups_list_unidentified_recordings`.
- `DUBBER_TOOL_TIERS` accepts `read`, `write` and `admin` again and defaults to all three (the
  image sets all three). Destructive tools confirm by elicitation or `confirm_destructive_action`.
- A destructive confirmation answer is bound to its exact target, so a retried request with
  different arguments is asked again. The tag-removal prompt names the tag count, not the tags.
- The guarded transport allows POST, PUT, PATCH and DELETE with JSON bodies (GET still never
  carries a body); fixed origin, exact paths, manual redirects and bounded reads are unchanged.

Kept from v2.0.0: `dubber_recordings_get_link`, `dubber_groups_list_unidentified_dub_points`,
`dubber_dub_points_list` paging, and the other v2.0.0 read-tool changes below.

### Changed

- Release images are now signed with cosign keyless signing (Sigstore, GitHub OIDC), by digest. The release workflow pin moves to `WYRE-AI/reusable-workflows@4c8ca03`, and the caller grants `actions: read` where it was missing. See "Verifying the image" in the README.

## [2.0.0]

This was a breaking release: the server became read-only.

**Migration from v1.1.0.** The 23 tools that no longer exist are the 21 write and admin tools listed under Removed, plus
`dubber_notifications_list_unclaimed` and `dubber_groups_list_unidentified_recordings`.
Calling any of them answers "Unknown tool", and `DUBBER_TOOL_TIERS` accepts only `read`, so a
deployment that set `write` or `admin` refuses to start until the value is changed. Do creates,
updates, deletes and uploads in the Dubber portal or with Dubber's API directly. Callers of
`dubber_users_list` and `dubber_dub_points_list` must read the list from the new `users` /
`dub_points` field (see Changed). Callers that sent `query` to `dubber_recordings_list` must
drop it and filter with `dubPointId`, `teamId`, `startTimeFrom` and `startTimeTo`.

### Added

- `dubber_recordings_list`, relative to v1.1.0. Already shipped in v1.1.0: paging
  (`limit`/`offset`/`cursor`), the `startTimeFrom`/`startTimeTo` window and the
  `dubPointId`/`teamId` filters. New here: the 10-request scan cap (was 25), resuming after a
  rate limit (below), and the 60,000-character output cap (see Changed).
- `dubber_recordings_get_link` returns Dubber's pre-signed `recording_url` for a required
  `listener` (WYREAI-567 item 2), with optional `contentDisposition`. The link is never logged
  or cached.
- `dubber_groups_list_unidentified_dub_points` (Dubber's documented
  `GET /groups/:id/unidentified_dub_points`).
- `dubber_users_list` takes `count`/`page`. `dubber_dub_points_list` takes `userId` and reads every page by
  default (count=100 per request, at most 10 requests, deduped by id), returning up to `limit` (default 200,
  max 1,000) from `offset` with `nextOffset` to continue (WYREAI-567: v1.1.0 made one unpaged call, so it
  stopped at Dubber's default 20). Passing `page` (with optional `count`) reads one raw Dubber page instead.
- A list trimmed to fit the output cap says how to re-read the dropped tail of that page from the same
  start offset, instead of suggesting a smaller `count` on the same `page` (which shifts the offset).
  Both report `hasMore` when a full page comes back, instead of silently stopping at Dubber's
  default 20.
- `DUBBER_TOOL_TIERS` (only `read` is valid) and an optional `X-Conduit-Tool-Tiers` header that
  can only narrow (not yet sent by Conduit).
- `dubber_recordings_list` returns what it read plus `rateLimited: true` and a resumable
  `nextCursor` when Dubber rate-limits after the first page.
- CI guard against assigning request credentials to `process.env`.
- Optional `MCP_ALLOWED_HOSTS` Host-header allowlist (fleet parity with anthropic-admin-mcp),
  checked before the S2S gate. Under `MCP_ALLOW_INSECURE_DEV=1` it defaults to
  `localhost,127.0.0.1`, so a DNS-rebinding web page cannot call a local dev server.
- Guarded Dubber transport: fixed `https://api.dubber.net` origin, exact-path check on every
  URL, GET-only with no body (node-dubber's write methods are refused before any request),
  redirects refused, 4 MiB bounded reads, vendor request ids in errors.
- Secrets are also redacted in their JSON-escaped form.
- Redacting logger and tool output; per-request AsyncLocalStorage credential scope.
- `npm run lint:destructive`, a stdio leg in `npm run smoke`, `mcp-assert` evals, gitleaks
  scanning, and CODEOWNERS.

### Changed

- **Breaking:** the server is read-only: 16 tools, all `readOnlyHint: true`.
  `DUBBER_TOOL_TIERS` values other than `read` refuse to start.
- **Breaking:** `dubber_users_list` returns `{ users, returned, count, page, hasMore, note? }`
  instead of a bare array, at most `count` items per call (default 100, max 100; Dubber's own
  default is 20). Read the list from `users`, and page with `page` while `hasMore` is true.
- **Breaking:** `dubber_dub_points_list` returns an object instead of a bare array. By default
  (no `page`) it is `{ dub_points, returned, allPages, hasMore, nextOffset, offset, limit,
  requests, scanCapReached, note? }` with up to `limit` items (default 200, max 1,000) read
  across every page; continue with `offset=nextOffset` while `hasMore` is true and `nextOffset`
  is not null, otherwise follow `note`. With `page` it is one raw Dubber page,
  `{ dub_points, returned, count, page, hasMore, note? }`, as for `dubber_users_list`.
- **Breaking:** `dubber_dub_points_find`, `dubber_groups_list_unidentified_dub_points` and
  `dubber_notifications_list` return `{ returned, <list> }` instead of a bare array, so a
  trimmed result can say so.
- **Breaking:** `dubber_recordings_get` no longer takes `listener`; use
  `dubber_recordings_get_link`.
- **Breaking:** `dubber_dub_points_find` accepts only `external_type`, `service_provider`,
  `external_group` and `external_identifier`.
- **Breaking:** a blank or repeated `X-Dubber-Region` header is a 401 instead of defaulting to
  `sandbox`.
- **Breaking:** `CONDUIT_S2S_SECRET` must be at least 32 characters and not a repeated
  pattern; an unknown `AUTH_MODE` or `DUBBER_TOOL_TIERS` entry refuses to start;
  `AUTH_MODE=env` HTTP refuses to start without `DUBBER_*` credentials.
- Tokens are refreshed a tenth of their lifetime before expiry (no less than 5 seconds and no
  more than 30 minutes before), and a missing `expires_in` counts as 24 h. Previously any token living under 30 minutes, such as
  Dubber's 240 s sample token, was minted again on every call; at half its lifetime it would
  still have exceeded Dubber's ~500 mints a day under continuous use.
- Dubber's 403 rate limits (codes 1021/1022/1024, or Mashery's own over-QPS / over-rate 403s
  identified by `X-Mashery-Error-Code` / `X-Error-Detail-Header`) are reported as rate limits,
  not as missing access.
- `/health` and MCP `serverInfo` report the `package.json` version instead of a hardcoded
  `1.0.0`. semantic-release never commits its version bump, so the Docker build now stamps the
  `VERSION` build-arg into `package.json` (`scripts/stamp-version.mjs`) before compiling. This
  is untested in CI: the first release built from this change must confirm that the published
  image reports its release version on `/health` (not `0.0.0-semantically-released`).
- A 401 on a cached token re-mints at most once per 10 minutes per credential set; a 401
  inside that window is returned as it is (Dubber caps mints at about 500 per 24 hours).
  Concurrent calls holding the same revoked token retry with the re-minted one.
- Time bounds without a UTC offset (`2026-10-23`, `2026-10-23T09:00:00`) are still read as UTC,
  and `dubber_recordings_list` now says so in its `note`.
- The JWT redaction pattern no longer backtracks quadratically (its first segment excludes the
  hyphen), so a hostile body of repeated `eyJ-` cannot stall the event loop; JWTs of any size
  are still redacted. Values of any type (numbers, booleans, objects, arrays), not only strings,
  under a credential-named key are redacted.
- `dubber_recordings_get_waveform` says it returns a short-lived pre-signed `waveform_url`;
  `dubber_recordings_get` no longer claims to return tags.
- `dubber_recordings_list` scans at most 10 Dubber requests (1,000 recordings) per call, down
  from 25.
- The access token in use is redacted from tool output and logs.
- `CONDUIT_S2S_SECRET` values starting `s2s-test` refuse to start; the tests generate their
  secret per run instead of committing one.
- `X-Dubber-Region` / `DUBBER_REGION` must be `sandbox`, `us`, `au`, `eu`, or `uk`.
- Path IDs containing `.`/`..`, separators, encoded separators or control characters are
  rejected before any request.
- `@wyre-ai/node-dubber` bumped to `^1.1.0`; Node.js 22+ required.
- The Docker build takes GitHub Packages auth as a BuildKit secret (`npmrc`) instead of a
  `GITHUB_TOKEN` build arg, and pins the base image by digest.
- CI installs with `--ignore-scripts` and checks out with `persist-credentials: false`; the
  release workflow is pinned to reusable-workflows `508ef4d` with `fail-on-severity:
  HIGH,CRITICAL`.
- A 401 re-mints the token only when the token was taken from the cache. A 401 on a token
  minted for the same call is returned as is and the token stays cached: Dubber also answers
  401 for "no access to this resource", and re-minting spent its ~500 mints/day budget.
- The 401 hint says the cause can be wrong credentials or a token without access to the
  resource (such as unidentified dub points, which need a group-level token).
- `dubber_recordings_list` says its newest-first order by `start_time` is assumed (Dubber's
  docs do not state the sort key). When a time-filtered scan stops at a full page older than
  `startTimeFrom`, the note now gives a cursor to check further back. The description also
  says to wait for the quota reset when a rate limit is the daily one.
- Key-name redaction also covers generic credential names: any key ending in `token`, `key`,
  `secret` or `password` (such as `token`, `api_key`, `signing_key`, `hmac_key`,
  `webhook_secret`), plus `hmac`. Ids, `token_type` and `recording_url` are still returned.
- Tool output is capped at 60,000 characters, after redaction. List results drop items from
  the end and keep their paging fields (`dubber_recordings_list` resumes from a `nextCursor` at
  the last recording kept); anything else is cut with a `[truncated: ...]` marker.
- `dubber_test_connection` makes one authenticated `GET /profile` instead of only checking for
  a token, so a cached token for revoked credentials no longer reports success.

### Removed

- `DUBBER_BASE_URL`. The host is always `https://api.dubber.net`.
- CORS headers (`Access-Control-Allow-Origin: *`) and the pre-auth `OPTIONS` 204. Only Conduit
  calls this server; an `OPTIONS` request now meets the S2S gate like any other.
- Every write and admin tool (21): `dubber_groups_create_child`,
  `dubber_groups_create_unidentified_recording`, `dubber_accounts_create`,
  `dubber_accounts_update`, `dubber_recordings_create`, `dubber_recordings_delete`,
  `dubber_recordings_update_metadata`, `dubber_recordings_add_tags`,
  `dubber_recordings_delete_tags`, `dubber_recordings_initiate_multipart_upload`,
  `dubber_recordings_get_upload_target`, `dubber_recordings_complete_upload`,
  `dubber_users_create`, `dubber_users_update`, `dubber_users_delete`,
  `dubber_notifications_create`, `dubber_notifications_update`,
  `dubber_notifications_activate`, `dubber_notifications_delete`, `dubber_dub_points_create`,
  `dubber_oauth_revoke_token`; and destructive-action elicitation with them.
- `dubber_notifications_list_unclaimed`: Dubber's endpoint releases held messages, so it is
  not a read.
- `dubber_groups_list_unidentified_recordings`: it called an undocumented endpoint; replaced by
  `dubber_groups_list_unidentified_dub_points`.
- **Breaking:** the `query` input on `dubber_recordings_list` (declared in v1.1.0, but Dubber
  has no text search, so it never filtered). Passing it is now an error that names
  `dubPointId`, `teamId`, `startTimeFrom` and `startTimeTo`; `filters.query` is no longer
  returned.

### Fixed

- An anonymous request with a malformed request target (such as `//[`) or Host header (such as
  `[`) crashed the process: routing built a URL object before the Host allowlist and the S2S
  gate, and the rejected async handler exited Node. Routing now uses the raw path, and the whole
  handler is wrapped so any error answers 500 and is logged without request headers or bodies.
  Only origin-form targets match now: an absolute-form target such as `GET http://host/mcp`
  answers 404.

### Security

- `@modelcontextprotocol/server` (and `core`) bumped to `^2.4.0`, `@modelcontextprotocol/node`
  to `^2.1.2`, and the lockfile moved to `zod` 4.6.7 and `hono` 4.13.17. This clears
  GHSA-jm63-cq47-j5jp, GHSA-46jr-4wx8-v453, GHSA-rvq5-wwqv-78pq and GHSA-mrhx-c7xc-m3w5
  (`npm audit --omit=dev`: 0 vulnerabilities), which would otherwise fail the release's
  HIGH/CRITICAL image scan.

Entries below this line are written by semantic-release from commit history.
