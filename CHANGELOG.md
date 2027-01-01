# Changelog

All notable changes to this project will be documented in this file.

Please choose versions by [Semantic Versioning](http://semver.org/).

* MAJOR version when you make incompatible API changes,
* MINOR version when you add functionality in a backwards-compatible manner, and
* PATCH version when you make backwards-compatible bug fixes.

## Unreleased

- chore: update github.com/bborbe/boltkv to v1.18.4, github.com/bborbe/crypto to v1.2.5, github.com/bborbe/errors to v1.7.5, github.com/bborbe/http to v1.29.3, github.com/bborbe/kv to v1.21.35, github.com/bborbe/log to v1.7.13, github.com/bborbe/metrics to v0.6.19, github.com/bborbe/run to v1.13.3, github.com/bborbe/sentry to v1.11.5, github.com/bborbe/service to v1.12.6, github.com/bborbe/time to v1.27.33, github.com/onsi/ginkgo/v2 to v2.41.1, github.com/onsi/gomega to v1.47.7

## v0.11.7

- docs: name the new code folder in scenarios

## v0.11.6

- chore: update github.com/bborbe/boltkv to v1.18.2, github.com/bborbe/crypto to v1.2.3, github.com/bborbe/errors to v1.7.3, github.com/bborbe/http to v1.29.1, github.com/bborbe/kv to v1.21.33, github.com/bborbe/log to v1.7.12, github.com/bborbe/metrics to v0.6.18, github.com/bborbe/run to v1.13.2, github.com/bborbe/sentry to v1.11.3, github.com/bborbe/service to v1.12.4, github.com/bborbe/time to v1.27.32, github.com/getsentry/sentry-go to v0.50.1

## v0.11.5

- chore: update Go to 1.27.5 and github.com/bborbe/boltkv to v1.18.0, github.com/bborbe/crypto to v1.2.2, github.com/bborbe/errors to v1.7.2, github.com/bborbe/http to v1.29.0, github.com/bborbe/run to v1.13.1, github.com/bborbe/sentry to v1.11.2, github.com/bborbe/service to v1.12.3, github.com/onsi/ginkgo/v2 to v2.36.0, github.com/onsi/gomega to v1.45.0

## v0.11.4

- chore: update github.com/bborbe/http to v1.28.3, github.com/bborbe/kv to v1.21.32, github.com/bborbe/log to v1.7.11, github.com/bborbe/metrics to v0.6.16, github.com/bborbe/time to v1.27.31, github.com/onsi/ginkgo/v2 to v2.35.0

## v0.11.3

- chore: update github.com/bborbe/boltkv to v1.17.1, github.com/bborbe/crypto to v1.2.1, github.com/bborbe/errors to v1.7.1, github.com/bborbe/http to v1.28.0, github.com/bborbe/kv to v1.21.31, github.com/bborbe/log to v1.7.10, github.com/bborbe/metrics to v0.6.14, github.com/bborbe/run to v1.13.0, github.com/bborbe/sentry to v1.11.1, github.com/bborbe/service to v1.12.2, github.com/bborbe/time to v1.27.30

## v0.11.2

- chore: remove stale vulnerability ignore IDs that no longer apply
- ci: install Trivy from a pinned release tarball with sha256 verification (apt-key is gone from Ubuntu 26.04)

## v0.11.1

- chore: update Go to 1.27.4 and github.com/bborbe/http to v1.26.34, github.com/bborbe/log to v1.7.9, github.com/bborbe/metrics to v0.6.12, github.com/bborbe/time to v1.27.28

## v0.11.0

- feat: `make build` resolves `BUILD_TARGET` from a bounded sun probe - sun when reachable, local docker as the fallback. An explicit `BUILD_TARGET` always wins, and the decision prints at parse time so it is visible under `make -n`

## v0.10.5

- chore: update github.com/bborbe/boltkv to v1.16.8, github.com/bborbe/http to v1.26.33, github.com/bborbe/kv to v1.21.29, github.com/bborbe/log to v1.7.8, github.com/bborbe/metrics to v0.6.11, github.com/bborbe/run to v1.11.11, github.com/bborbe/service to v1.11.3, github.com/bborbe/time to v1.27.27, github.com/onsi/ginkgo/v2 to v2.34.0

## v0.10.4

- fix: delete a failed or timed-out build Job after printing its logs, so a single failure no longer holds the K8sPodStatus alert; align build-job ttlSecondsAfterFinished to 46800

## v0.10.3

- chore: restate the do-not-merge contract in the gate workflow

## v0.10.2

- fix: keep the existence probe's stderr out of the existence signal — a warning on a successful `kubectl get` (the client/server version-skew warning) was read as an existing Job and failed every build with a false message

## v0.10.1

- fix: harden the cluster build runner — the namespace is read back from the rendered manifest instead of the environment, a kubectl error fails loudly instead of reading as an absent Job, `TIMEOUT` is parsed as base 10, `SOURCE_DATE_EPOCH` is covered by the newline rejection, the clone init container drops all capabilities and cannot escalate, the build pod's memory requests are small enough to schedule on a busy node, and `upload` / `clean` say they did nothing when `BUILD_TARGET` is not `local`

## v0.10.0

- feat: build on a cluster with `BUILD_TARGET=<cluster>` (nukedev/sun/nukeprod) via `hack/build-cluster.sh`; the default local arm is unchanged

## v0.9.9

- chore: update github.com/bborbe/boltkv to v1.16.6, github.com/bborbe/crypto to v1.1.7, github.com/bborbe/errors to v1.6.6, github.com/bborbe/http to v1.26.32, github.com/bborbe/kv to v1.21.28, github.com/bborbe/log to v1.7.6, github.com/bborbe/metrics to v0.6.9, github.com/bborbe/run to v1.11.9, github.com/bborbe/sentry to v1.10.7, github.com/bborbe/service to v1.11.2, github.com/bborbe/time to v1.27.25

## v0.9.8

- chore: update Go to 1.27.3 and github.com/bborbe/service to v1.11.0, github.com/bborbe/time to v1.27.17

## v0.9.7

- chore: update go module dependencies

## v0.9.6

- chore: update Go to 1.27.2 and github.com/bborbe/boltkv to v1.16.2, github.com/bborbe/crypto to v1.1.4, github.com/bborbe/errors to v1.6.3, github.com/bborbe/http to v1.26.30, github.com/bborbe/kv to v1.21.18, github.com/bborbe/log to v1.7.4, github.com/bborbe/metrics to v0.6.7, github.com/bborbe/run to v1.11.2, github.com/bborbe/sentry to v1.10.4, github.com/bborbe/service to v1.10.16, github.com/bborbe/time to v1.27.16, github.com/getsentry/sentry-go to v0.50.0, github.com/onsi/ginkgo/v2 to v2.33.1, github.com/onsi/gomega to v1.44.0, github.com/prometheus/client_golang to v1.25.0

## v0.9.5

- fix: bump `osv-scanner` to v2.6.0 and `golang.org/x/net` to v0.60.0 so the Linux vulnerability gates stop failing. v2.3.1 pins `golang.org/x/tools` v0.38.0, whose SSA builder aborts with `unexpected expr: *ast.KeyValueExpr` on the promoted-field composite-literal key Go 1.27 permits in the Linux stdlib, so a repo on the old pin passes locally on darwin and fails only in Linux CI. `x/net` v0.58.0 carries `GO-2026-6603/6610/6611/6612/6617`, which fail both `vulncheck` and `trivy`.

## v0.9.4

- chore: update github.com/bborbe/boltkv to v1.15.5, github.com/bborbe/crypto to v1.1.2, github.com/bborbe/errors to v1.6.1, github.com/bborbe/http to v1.26.26, github.com/bborbe/kv to v1.21.16, github.com/bborbe/log to v1.7.1, github.com/bborbe/metrics to v0.6.3, github.com/bborbe/run to v1.10.3, github.com/bborbe/sentry to v1.10.2, github.com/bborbe/service to v1.10.13, github.com/bborbe/time to v1.27.14

## v0.9.3

- chore: update Go to 1.27.1 and github.com/bborbe/boltkv to v1.15.3, github.com/bborbe/crypto to v1.1.1, github.com/bborbe/errors to v1.6.0, github.com/bborbe/http to v1.26.25, github.com/bborbe/kv to v1.21.13, github.com/bborbe/log to v1.6.25, github.com/bborbe/metrics to v0.6.1, github.com/bborbe/run to v1.10.2, github.com/bborbe/sentry to v1.10.1, github.com/bborbe/service to v1.10.12, github.com/bborbe/time to v1.27.12, github.com/getsentry/sentry-go to v0.49.0, github.com/onsi/gomega to v1.43.0

## v0.9.2

- fix: bump `ERRCHECK_VERSION` to v1.20.0 in `tools.env` — v1.10.0 crashes with `internal error: package "bytes" without types` under the Go 1.27 toolchain, failing `make precommit` and blocking the fleet's go-update agent from bumping to Go 1.27.1

## v0.9.1

- fix: make the `reader` test helper in `main_test.go` satisfy the `io.Reader` contract (preserve unconsumed bytes across reads, return `io.EOF` when exhausted) so the TeamVault contract suite no longer hangs under Go 1.27's chunked JSON decoder — `make test` now completes on both Go 1.26 and 1.27

## v0.9.0

- feat: opt into `autoMerge.trivial` for mechanically-trivial update PRs

## v0.8.2

- update Go to 1.26.6 and dependencies, fix GO-2026-6179, GO-2026-6180
## v0.8.1

- update Go to 1.26.6 and update dependencies (fixes GO-2026-6179, GO-2026-6180, GO-2026-5026, GO-2026-5972, GO-2026-6089, GO-2026-6090, GO-2026-6218, CVE-2026-56864, CVE-2026-56865)

## v0.8.0

- feat: GET /api/secrets/{key}/ now returns the secret `name` alongside `username`, `url`, `current_revision` (TeamVault-compatible detail shape); `teamvault-cli info` can now show Lockbox secret names
- feat: GET /api/secrets/?search=q now returns a `{count, next, previous, results}` envelope where each result carries `hashid`, `name`, `username`, `url` alongside the existing `api_url` (TeamVault-compatible search shape); `teamvault-cli search` can now show Lockbox secret names

## v0.7.0

- build: also build and ship the `reencrypt` sweep binary in the Docker image (`/reencrypt`) so key rotation can retire old keys on the server via `docker run --entrypoint /reencrypt` (server `/main` entrypoint unchanged)

## v0.6.2

- fix: `current_revision` in GET /api/secrets/{key}/ now ends at the revision base (`.../secret-revisions/{key}/`, no `/data` suffix) — matches the TeamVault contract where the client appends `data`; previously a real client requested `.../datadata` (404) and could not read passwords/files. The contract test now follows `current_revision` (append `data`) instead of fetching it directly, so the format is enforced.

## v0.6.1

- test: add hermetic end-to-end scenarios (core API + keyring rotation) runnable via make e2e

## v0.6.0

- feat: add `pkg/keyring` package with `Keyring` type satisfying `crypto.Crypter`; encrypts under primary key with a content-derived SHA-256/4 key-id frame, decrypts by id with authenticated try-each fallback, and reads pre-keyring (un-framed) ciphertext unchanged
- feat: add `LOCKBOX_ENCRYPTION_KEYS` config (comma-separated base64 keys, primary first) alongside existing `LOCKBOX_ENCRYPTION_KEY`; exactly one must be set; the resulting keyring is wired into the secret store via `createCrypter` with full round-trip testing
- feat: add `secret.Store.ReEncrypt` method that rewrites every stored secret under the current primary key; idempotent and crash-safe; enables safe key rotation
- feat: add `cmd/reencrypt` one-shot command that re-encrypts all secrets under the current primary key from the same data directory and key env vars as the server
- refactor: extract `keyring.Parse` as the shared single source of truth for the exactly-one key env-var parsing rule used by both the server and the re-encrypt command
- test: add `pkg/secret/reencrypt_test.go` integration tests covering full primary-key conversion, idempotent re-runs, and legacy un-framed blob sweeping
- test: add `Describe("Parse", ...)` unit tests in `pkg/keyring/keyring_test.go` covering AC-6/7/8 cases
- docs: Document the keyring, rotation-by-restart flow, and cmd/reencrypt in README and example.env

## v0.5.0

- feat: search now matches secret name, url and description (in addition to key and username) for TeamVault-compatible `?search=` behavior

## v0.4.0

- fix: Map TeamVault secret `description` through migrate-teamvault into the create request so migrated secrets keep their description
- docs: Document POST /api/secrets/ and PATCH /api/secrets/{hashid}/ in the README API table
- feat: Replace flat PUT upsert with TeamVault-compatible write API: POST /api/secrets/ (create, server-generated hashid) and PATCH /api/secrets/{hashid}/ (update), on both /api and /api/v1
- refactor: Switch migrate-teamvault importer from the flat PUT to POST /api/secrets/; remove UpsertRequest/UpsertResult DTOs and the flat-PUT handler
- feat: add `POST /api/secrets/` (and `/api/v1/secrets/`) handler `NewSecretCreateHandler` that decodes a TeamVault create body, validates it, generates a fresh unique key, stores the secret encrypted via check-and-set, and responds HTTP 201 with a TeamVault-shaped representation containing the new hashid and api_url
- feat: expand `Secret` domain record with `Name`, `Description`, `ContentType` fields and add `ContentTypePassword`/`ContentTypeFile` constants for TeamVault write-API compatibility
- feat: add server-side `KeyGenerator` interface with `NewKeyGenerator` constructor producing URL-safe base62 keys of fixed 8-character length via `crypto/rand`
- feat: add check-and-set `Create` method to `Store` interface that returns `ErrKeyExists` if key already exists; used by create handler to enforce uniqueness
- feat: add TeamVault write-API DTOs (`CreateSecretRequest`, `SecretData`, `SecretRepresentation`) and a pure `Validate`/`ApplyUpdate` pair that maps a decoded create/update body into a `secret.Secret`, returning HTTP 400 for malformed input
- feat: add `PATCH /api/secrets/{hashid}/` (and `/api/v1/secrets/{hashid}/`) handler `NewSecretUpdateHandler` that loads the existing secret, merges in metadata fields and new secret_data from the body, keeps `content_type` immutable, persists via `Upsert`, and responds HTTP 200 with the updated `SecretRepresentation`

## v0.3.1

- Make `SENTRY_DSN` optional — an empty value disables Sentry; the server no longer refuses to start without it (verified: starts with empty DSN, `/healthz` returns 200)

## v0.3.0

- Encrypt stored secrets at rest: `pkg/secret.NewStore` now takes a `github.com/bborbe/crypto` `Crypter` and AES-GCM encrypts each secret (JSON-marshalled) before writing it to the kv bucket, decrypting on read; depends on the `Crypter` interface so the algorithm can be swapped later
- Add required `LOCKBOX_ENCRYPTION_KEY` config (base64-encoded 16- or 32-byte AES key); the server refuses to start if it is missing or the decoded key length is invalid
- No data migration: the store has no data in a real Lockbox deployment yet, so no migration path is provided for pre-existing plaintext records

## v0.2.0

- Add `cmd/migrate-teamvault`: one-shot API-to-API importer that reads all secrets from a running TeamVault instance (following DRF `next` pagination) and PUTs them into a running Lockbox instance
- Add `pkg/migrate`: `TeamVaultClient`, `LockboxClient` and `Migrator` — skips credit-card secrets and secrets whose data isn't readable, logs and continues past per-secret fetch/write failures, and returns a `Report` with migrated/skipped/failed counts

## v0.1.0

- Add TeamVault-compatible read API: `GET /api/secrets/{key}/`, `GET /api/secret-revisions/{key}/data`, `GET /api/secrets/?search=`
- Add TeamVault-compatible write API: `PUT /api/secrets/{key}/` (upsert), on both `/api` and `/api/v1`, Basic-auth protected
- kv-backed secret store on `bborbe/kv` (BoltDB), no Postgres
- Dual `/api/` + `/api/v1/` routing; HTTP Basic auth on the business API
- Drop Kafka from the service skeleton (Lockbox is not a consumer)
- Add Ginkgo tests: `pkg/secret` store (memorykv backend), all handlers (counterfeiter mocks), `NewBasicAuth`, and a full TeamVault-contract test in `main_test.go` covering PUT/GET round-trip, search, and auth on both API prefixes

## v0.0.1

- Initial commit
