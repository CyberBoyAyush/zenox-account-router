# Zenox Account Router — design and verification notes

`zenox-account-router` is a standalone OpenCode V2 companion for **Anthropic Claude subscriptions and OpenAI ChatGPT/Codex subscriptions**. Existing authentication plugins remain responsible for sign-in, refresh, and request compatibility. Building or testing this package never changes your live OpenCode configuration. For user-facing documentation see the [README](../README.md).

## Run from a checkout

Requires Node 22+, pnpm, and OpenCode V2 2.2.5 or newer. This package targets the 2.2.5 plugin contract.

```sh
pnpm install
pnpm check
node dist/cli.js setup
```

The wizard discovers accounts using `opencode auth list --format json`. Choose providers, participating OAuth accounts, an optional favorite, polling interval, and optional API-key fallback. Favorite means **preferred initial choice**, not permission to interrupt a healthy active selected account. Account IDs and display labels are saved; credentials are not.

Setup explains provider-global routing, HTTP transport, monitoring requests, and payment scope. Saving preferences and modifying OpenCode config require separate confirmations. Existing JSONC comments/settings/auth plugins are preserved, and a private backup is made before changing the OpenCode configuration. Cancel before confirmation makes no writes. Use `/reload` after changing preferences for an already installed router. If the current active account is outside the chosen set, switch to a selected account in OpenCode and reload; the router does not silently take over that account.

```sh
node dist/cli.js accounts
node dist/cli.js status
node dist/cli.js status --refresh
node dist/cli.js dry-run --refresh --json
```

`status` and `dry-run` read the saved local snapshot unless `--refresh` is supplied. An explicit `--refresh` ignores the polling interval but skips any account checked in the last minute or in monitoring backoff. Their human-readable output also asks OpenCode for its account list (`opencode auth list`, metadata only) so the truly active account is shown; if that fails, the account the router last activated is shown as `IN USE`. `--json` output stays fully offline. Neither command activates accounts. Child `opencode` processes run with `NO_COLOR=1` (and without `FORCE_COLOR`), because a forced-colour environment otherwise styles `opencode --version` and broke the version check.

Both the CLI and the dialog share one layout (`layoutReport` in `src/report.ts`): lines of segments tagged with a semantic tone (`good`, `warn`, `bad`, `muted`, …). The CLI maps tones to ANSI colours when stdout is a terminal (`NO_COLOR` / `FORCE_COLOR` honoured); the dialog maps them to the user's OpenCode theme. Usage bars turn yellow at 70% and red at 90%. Every line stays within 80 columns; tags that do not fit wrap onto an indented line. The report also shows where the router would go next (`chooseInitial` over the remaining usable, non-cooling-down accounts, then the paid key if authorised). `/router-status` is registered by the plugin's terminal-UI part (`./tui`, keymap mode `global`, also `/router` and the command palette). It calls the server part over a typed plugin RPC (`./rpc`, `zenox-account-router.status`), which runs any due usage checks (still respecting the polling interval and backoff), and shows the result in a themed dialog. The dialog is Solid/OpenTUI JSX (`src/tui-view.tsx`), compiled at build time with `babel-preset-solid` (`generate: "universal"`, `moduleName: "@opentui/solid"`) by `scripts/build-tui.mjs`, the same approach as other published OpenCode V2 TUI plugins. `@opentui/*` and `solid-js` are optional peers supplied by OpenCode at runtime, never bundled. The TUI entry loads the view lazily; if it cannot load, or the server returns no structured report, it falls back to the plain-text alert dialog. It never sends inference or switches accounts. An earlier server-side command posted a synthetic session message, which OpenCode does not display, so the command appeared empty. Saved sticky status is not a guarantee of the current active account after a manual switch; `accounts` reads the current OpenCode connection list.

Preferences default to `$XDG_CONFIG_HOME/opencode/account-router.json`, or `~/.config/opencode/account-router.json`. Sanitized state lives beside it as `account-router.state.json`. Custom `--config /path/profile.json` uses `/path/profile.state.json`. New directories use mode 0700 and files use 0600; symbolic-link paths are rejected. Do not point preference/state paths at authentication stores.

## npx onboarding

From npm:

```sh
npx zenox-account-router setup
```

When run from an npm/npx install, setup registers the package name `zenox-account-router` in OpenCode's `plugins` list (OpenCode installs it). When run from this checkout as the working directory, it registers the checkout path instead. Anywhere else, pass `--plugin <package-or-path>`.

To test a local tarball before publishing:

```sh
pnpm pack
npx --yes --package ./zenox-account-router-0.3.0.tgz zenox-account-router setup --plugin "$PWD"
```

`--plugin "$PWD"` points to the durable built checkout rather than a disposable npx cache. Setup also accepts `--config PATH` (recorded as the plugin's `configPath` option) and `--server URL` (used only by the CLI to list accounts from that OpenCode server). For a remote server, install the plugin and preferences on that server machine; the plugin always reads accounts from the OpenCode instance that loads it.

## Selection and retry policy

1. Mid-conversation, preserve an already active selected OAuth account; smart rebalancing (below) only happens at cache-safe prompt boundaries. The paid key is the exception: at each prompt boundary (at most once a minute, never on a timer), before that prompt's requests are built, the router leaves an active fallback key for a selected subscription that is signed in, has a usable token, is out of cooldown and is not reported exhausted. Concurrent prompts share one check. This also applies to a key chosen manually while paid fallback is enabled; disabling paid fallback leaves an active key alone. Switches are provider-global, so another session's in-flight request can still complete on the key.
2. When an initial or failover choice is needed, smart strategy ranks fresh, unblocked accounts with at least 5% left, then the running five-hour window that resets soonest, then the running weekly window that resets soonest, then the most room left; the favorite and then the selected order break exact ties. Sticky strategy keeps the original order: eligible favorite, then a running five-hour window, then more weekly allowance. Unknown monitoring does not authorize payment.
3. Monitor actual outgoing HTTP authorization and, for OpenAI OAuth, workspace identity. Only a unique match to a selected credential is eligible for routing.
4. Inspect bounded clones of rejected primary HTTP responses. Match status and a digest of the response body to the retry error; consume rejection evidence once. Auxiliary, overlapping, stale, unrecognized, accepted-stream, authentication, temporary-capacity, and ambiguous errors do not trigger account rotation.
5. On confirmed relevant account quota exhaustion, record a cooldown and retry a different eligible selected OAuth account. An Anthropic auth-plugin diagnostic that lost the original restriction text requires rejected-window headers or a bounded fresh usage corroboration; generic `429` never suffices. An Anthropic key with an empty prepaid balance (`400` "credit balance is too low", which OpenCode reports as `provider.invalid-request`, or `402 billing_error`) counts as account exhaustion so routing can leave the key.
6. Activate a key only when every selected OAuth account has recent confirmed exhaustion, paid fallback was explicitly enabled, and the current exact model ID is in the operator's API model allowlist. A rounded percentage alone cannot authorize payment. Missing, expired, inaccessible, or unknown accounts do not count as exhausted. No model/provider substitutions are made.
7. Serialize switches process-wide and re-check the globally active ID immediately before activation. Honor another selected account's concurrent switch; suspend routing if the active account was changed to an unselected one. Bound account visits/retries; OpenCode's own retry ceiling also applies.

## Smart routing (strategy `smart`, the default)

Allowance that resets unused is wasted, but every account switch drops the provider prompt cache (it is tied to the account). So the router only rebalances when no cache would be lost:

- **Where:** the `prompt` session hook, after `initialize` and `reclaim`, before that prompt's requests are built (`controller.rebalance`). Every user prompt, including the first prompt of a new session or a subagent child session, is a check point.
- **When (cache-safe):** no conversation request (`primary`, `compaction`, or `generate`, which carries the session context and is what OpenCode's optional cache warming sends) has gone to the provider for its cache window. Title requests do not count. The window is, in order: `cacheWindowMs` from the router config; else the longest `cache.ttl` OpenCode is configured with for that provider (provider settings via `provider.get`, model settings via `model.list`, read once at startup and never below the provider default); else the provider default: 5 minutes for Anthropic (OpenCode sends no TTL, and Anthropic's ephemeral cache lasts 5 minutes) and 30 minutes for OpenAI (GPT-5.6+ default minimum lifetime; older models default to 24h retention, which typically holds about 30 minutes). Activity is persisted (throttled to once a minute) and merged from the shared state file, so a restart or another router process does not break a cache it cannot see. `saveState` never moves stored activity backwards.
- **Exceptions:** if the active account is blocked (fresh 100% usage, `allowed: false`, or a confirmed cooldown), it moves at the next prompt regardless, since that account cannot serve the conversation anyway. If fresh usage shows it nearly out (under 5% left in some window, not yet blocked), the **first prompt of a session that has never run** (including a subagent child session) may move it despite a warm cache, because its coming limit error would drop that cache anyway. "Never ran" needs OpenCode's own evidence (`neverRan`: zero session tokens and no `time.idle`) and that this router process has not seen the session; unknown evidence (a resumed session after a restart, a partial record) keeps the cache. Inside the serialized section the clock is read after every await, fresh usage must still show the account nearly out, and the target must have real usage numbers. It is best-effort: a prompt that joins an evaluation already running for another session does not get this chance. Later prompts of an existing session still wait. The `SWITCH` line says when this happened.
- **Preparation:** both strategies check login health before sending a prompt. If preparation exceeds four seconds or credential resolution is still pending, the router skips the move. A prompt can leave an unusable login even with a warm cache, but only for a recently resolved subscription with fresh available usage. Backup ranking uses the configured polling interval for freshness. A login failure never authorizes a quota cooldown, paid fallback or replay.
- **Decision (`planRebalance`, pure):** switch to the best other account only for a clear win: the current account is blocked or under 5% left; or the other account's 5-hour window is running while the current one's is not; or both run and the other resets at least 30 minutes sooner; or, when 5-hour windows do not decide, the other's weekly window resets at least 12 hours sooner (or the current one's has not started). Missing or stale usage never causes a switch, and an exhaustive grid plus fuzz tests prove the same evidence can never switch back (no flapping).
- **Safety:** concurrent prompts share one evaluation. The router rechecks the active account under the switch lock and checks the quiet window again for smart routing. Neither path selects a paid key, an unselected account or an unavailable login.
- **Decision log:** `account-router.log` next to the preferences file (owner-only, symlinks refused, single-line entries `local time | level | scope | event | accounts | message`, rotated to `.log.1` past 1 MB, read with `zenox-account-router logs`). It records `LOADED`/`UNLOADED`/`LOAD-FAILED` (the last only when a router config exists), `CACHE`, every `USAGE` check, `USE` (account per session, and unmatched requests as warnings), `QUOTA`/`IGNORED` classification of every rejected conversation request, `FAILOVER`/`NO-SWITCH` (with a reason per other account and for the paid key), `START`, `PAUSE`, `SWITCH`, `KEEP`, `WAIT` (only at a new session's first prompt, and only when the cached usage shows a better account the warm cache is holding back, named with the plan's reason), `RECLAIM`, and hook `ERROR`s. Labels come from the router config, else OpenCode's account names, and are treated as loggable metadata (they may contain email addresses). Provider error codes in `QUOTA`/`IGNORED` lines only come from the adapters' fixed allowlists; hook `ERROR` lines keep an error message only when it is short plain prose (no JSON, quotes, long digit runs or newlines). Every line is scrubbed of token-shaped strings before truncation, and no request or response bodies are logged. Appends refuse a file owned by another user and force mode `0600`; rotation takes an exclusive `<log>.lock` (stale after a minute) and only moves the file whose inode just grew past the limit. The trust boundary is the user's own config directory: a hostile process that can swap ancestor directories for symlinks between checks is out of scope. Teardown waits for queued state and log writes.

`"strategy": "sticky"` disables moves based on allowance priority. Login checks and quota failover still apply.

The operator must verify that API model IDs in the payment allowlist are actually available to the selected key; the router never sends paid compatibility probes. Model errors are surfaced, not silently substituted.

## Polling and credential safety

The default is one monitoring cycle per selected account every **10 minutes while active**, shared across location instances. There is no usage request for every message. A 30-second local scheduler only checks whether work is due; it makes no upstream request while idle or before the due time. Monitoring `429`/network errors back off exponentially and honor `Retry-After`. A canonical quota failure may request one corroborating probe, rate-limited separately to at most one per minute and still respecting upstream backoff.

Inside OpenCode, the plugin reads **only the selected accounts** (plus the paid key when fallback is authorized) through OpenCode's own `integration.connection.resolve`. OpenCode and the account's auth plugin own refresh; the router never calls a token endpoint itself, drops refresh tokens immediately, and keeps access tokens/key material in process memory only. This replaced an earlier read-only design: live checks showed idle backup tokens are usually expired, which would have made backups unmonitorable and blocked failover.

Refresh is kept deliberately rare:

- The first read after startup resolves each selected account once, which may let its owner refresh an expired idle token.
- The controller tracks expiry in memory. A prompt or active scheduler tick inside the five-minute renewal window asks OpenCode to resolve the selected credentials, including standby logins. OpenCode decides which need renewal. Usage polling keeps its own interval and backoff. A zero lifetime has no renewal deadline.
- If OpenCode returns an unchanged, still-valid token inside the renewal window, the next scheduled attempt waits until expiry or the next polling interval, whichever comes first. A cached standby token used for attribution cannot verify a login failover.
- A failed or timed-out (5 s) resolve makes a login temporarily unavailable. A standby retries after one polling interval even during usage backoff. A successful read for the same ID clears the failure; the usage check still respects `Retry-After` and a one-minute minimum after the failure. A usage endpoint's `401` or `403` alone cannot trigger login failover.
- Forced re-reads after an unattributable request happen at most once per 5 seconds, shared by concurrent requests.
- While routing is suspended (an unselected or unsupported account is active), the router performs no reads, monitoring or refreshes at all.

The standalone CLI (`status --refresh`, `dry-run --refresh`) reads `opencode auth export <provider>` through bounded, timed `execFile` without shell interpolation. If a selected login expires within five minutes or has expired, the CLI checks the installed router's selection and requests renewal through its status RPC. It rereads credentials and shared usage state to pick up rotated tokens, completed checks and provider backoff. If the plugin cannot renew a login, the CLI still checks usable accounts. Credential diagnostics and raw response bodies are never printed or persisted. Monitoring API keys is unsupported; they do not have subscription percentages.

After activating an OpenAI account, the router waits (2.5 seconds overall, each check individually time-limited) for OpenCode's asynchronous provider reload to apply the new account's `chatgpt-account-id` workspace header **and** endpoint (ChatGPT Codex for subscriptions, the platform API for keys). If that cannot be confirmed in time, the retry is delayed by 3 seconds to give the reload more time rather than sent immediately; a mismatched request after that is unlikely but not impossible.

Only fixed provider usage origins are called with credentials, redirects are rejected, and response reads have byte/chunk/time bounds. Inference is never issued by setup, status, monitoring, or dry-run. Configured providers/models use **HTTP instead of WebSockets** so account/error attribution is observable in the tested SDK; this sacrifices OpenAI WebSocket continuation/reuse benefits. This change is provider-wide, including auxiliary requests.

## Known limits

- Account activation is **global per provider**, not per session. Paid consent is therefore provider-global: concurrent sessions and auxiliary requests may use a newly activated key. There is no session-isolated billing guarantee.
- Comparing then activating is not a database compare-and-swap. A plugin mutex cannot atomically coordinate manual changes, other controllers, or separate OpenCode processes. Use one routing controller/service; strict per-request binding needs core support.
- The companion must run after auth plugins. If another hook replaces a Request afterward, attribution fails closed. If another plugin changes the response body after this companion, body-digest matching may fail closed.
- Only rejected HTTP requests before output are recovered automatically. Accepted SSE/WebSocket error frames and refresh failures outside the retry boundary are not replayed; do not infer quota exhaustion from these.
- Provider usage endpoints are undocumented and can change. Parse failures and monitoring errors are reported as unknown/unavailable, not fabricated zero usage or permission to spend.
- Cached usage may lag inference; smart routing only switches after the cache window has passed, but it cannot know about traffic from processes that do not run the router (for example another app's bundled, older OpenCode) or about the same subscription being used outside OpenCode.
- A long, continuous conversation never reaches a quiet moment, so it stays on its account until that account runs out, unless a new session (or subagent) starts while that account is under 5% left.
- On load, usage of accounts no longer in the router config is dropped from the state file (on the next save). Their cooldowns stay until they expire, so an account removed and re-added meanwhile is still known to be out.
- The quiet check is re-done (including shared activity) inside the serialized section right before activation, but a plugin cannot reserve which account OpenCode uses for a request. A request that starts during the activation call itself (milliseconds, after 5+ quiet minutes) can still miss its cache once.
- Cross-process activity sharing is best-effort: the state file merge never moves activity backwards, but two processes saving at the same instant can still overwrite each other, and there is no cross-process lock. OpenCode processes that do not load the router (for example an app bundling an older OpenCode) record no activity at all; use `"strategy": "sticky"` or a separate account for them if their caches matter.
- The preferences file only contains `strategy`/`cacheWindowMs` when they differ from the defaults, so older plugin versions (strict schema) keep reading a default config. A non-default value requires this version or newer everywhere the file is used.

## Implementation and verification

`src/providers/` contains independent quota readers/classifiers; `policy.ts` is pure initial selection; `controller.ts` owns evidence, cooldowns, polling and serialized switching; `index.ts` is the typed V2 integration; `setup.ts`, `config.ts`, `opencode.ts` and `cli.ts` implement onboarding, safe persistence, supported CLI access and diagnostics.

The pinned OpenCode SDK is a development/type dependency and optional peer supplied by the host. The emitted plugin is the same `{ id, setup }` contract returned by the SDK's identity `Plugin.define` function; it does not import the full SDK at runtime. This keeps npx onboarding small and avoids shipping unused SDK dependency trees.

```sh
pnpm typecheck
pnpm lint
pnpm test
pnpm test:coverage
pnpm build
pnpm pack
```

Regression tests use synthetic accounts and intercepted HTTP, not real tokens or paid inference. They cover both providers, quota-versus-throttle distinctions, onboarding/payment consent, body preservation, error attribution, request overlap, revoked/rotated credentials, concurrent switches, cache/polling limits, symlink protection, package contracts and lifecycle cleanup. Temporary test directories are removed.

Three additional layers:

- **Real OpenCode core end-to-end** (`tests/e2e/`): the embedded `@opencode/sdk` 2.2.5 engine with an in-memory database, isolated temporary HOME/XDG directories, provider API-key environment variables removed, the real published `@ex-machina/opencode-anthropic-auth@2.0.0-next.6`, and OpenCode's built-in ChatGPT sign-in. Global `fetch` is replaced with a fake provider that fails closed for anything unrecognized, and raw sockets to non-loopback hosts are refused; every test asserts no unexpected requests and the exact number of token refreshes. Sessions run real prompts through OpenCode's actual hooks, retry loop, credential activation and provider reload. Scenarios for both providers: healthy sticky use, A→B quota failover then staying on B, temporary throttling (no switch), model/plan restriction (no switch), title-only quota (no switch, title request verified), paid key only after all subscriptions are exhausted and the model is allowlisted, error instead of payment when not authorized, unselected active account left alone with no monitoring or refresh, two concurrent sessions switching once, owner refresh of an expired backup token (both providers), a backup whose refresh keeps failing refreshed at most once across many prompts, router loaded before the auth plugin failing closed, favorite not interrupting a healthy active account, no replay after streamed output, and 15 repeated OpenAI failovers checking token/workspace pairing.
- **Property-based fuzzing** (`tests/fuzz.test.ts`, fast-check): arbitrary usage JSON never yields fabricated or out-of-range usage; generic errors are never classified as quota; explicit quota signals always are; bounded JSON reading under arbitrary chunking; configuration parsing never leaks input; initial choice is always an eligible selected OAuth account; random multi-session event interleavings never activate unselected accounts, never pay without authorization, never switch on generic errors and never persist secrets.
- **Real installed binary**: the built plugin loaded by the installed Bun-based `opencode` 2.2.5 in an isolated loopback server reports `active` without errors. The real TUI, driven in a pseudo-terminal with an isolated home directory, suggests `/router-status`, shows the "Checking accounts…" toast, and renders the status dialog. The themed dialog was checked from a packed tarball installed with production dependencies only (no local `solid-js` or OpenTUI), with the screen captured through a terminal emulator: bars use the theme's success/warning/error colours, and Esc closes the dialog. The setup wizard was rendered the same way at 80 and 100 columns to confirm the text wraps inside its boxes.

### Smart routing verified on 2026-11-03

- 500 tests (from 412), type-check, ESLint and build pass. New coverage: policy unit tests including the real reported case (standby 5-hour window resetting 2 hours sooner), margin boundaries, running-versus-new windows, weekly fallback, headroom, stale data, candidate filtering, and an exhaustive no-flapping grid; controller tests for quiet/warm detection, compaction versus title traffic, configurable cache windows, blocked/cooldown exceptions, sticky/suspended/key/uninitialized no-ops, concurrent prompts, races during the usage refresh, the 4-second bound, persisted and shared activity, owner refresh rate-limiting, save throttling, logging and failover ranking; plugin-hook tests including the log file; and real-OpenCode-core end-to-end tests for both providers (first request already on the better account, a new thread next to a warm one does not switch, a small advantage does not switch).
- Property tests: 3,000 random plans never pick a blocked, stale, signed-out, unselected or key account and are never reversed by the same evidence; 200 random prompt/traffic/time interleavings per provider never switch while any conversation request is within the cache window.

### Verified on 2026-11-02

- Independent inspector: **PASS**; 283 tests, type-check, ESLint, build, production dependency audit, and packaged installation all passed.
- Measured coverage: 97.54% lines/statements, 90.56% branches. `src/cli.ts` is excluded from this coverage calculation; its compiled symlinked executable and installed npx entry were exercised separately.
- Installed tarball imports without the SDK runtime dependency. Installed-bin and npx help/account discovery work against a synthetic OpenCode executable. A real PTY setup cancellation returned cleanly without creating or changing files; full wizard choices are covered by injected-prompt tests.
- Read-only usage probes (first pass, using the CLI export path, which never refreshes) succeeded for the active Anthropic and OpenAI accounts; their expired inactive tokens were reported rather than refreshed. That observation drove the later switch to owner-managed refresh inside OpenCode. No real account activation, inference, paid API-key request, or live configuration installation was performed.
- Oracle's review was blocked by that reviewer's local-file-access restriction. A separate file-capable reviewer inspected the implementation, found no Critical/High issues and identified four Medium concurrency/payment-evidence issues; fixes and dedicated regression tests are included.
- The installed-bin test caught and fixed an npm symlink entry-point bug.
- Second, deeper pass: real-core end-to-end failover verified for both providers against intercepted provider traffic (see above). This found and fixed real-world gaps: expired idle backup tokens blocking failover, a possible OpenAI token/workspace race after a switch, and initialization polling before checking for suspension. Fuzzing found and fixed a zero-second reset edge case. A second file-capable review then found an unthrottled owner-refresh path on unattributable requests (High) plus Medium issues in the OpenAI settle bound/endpoint check, background refresh of idle backups, unsupported active connections, and weak test assertions; all were fixed with regression tests.
- Remaining unverified: failover against live Anthropic/OpenAI quota responses on your real accounts (it requires actually exhausting a subscription); a long-running real OpenCode session over hours; behavior under future OpenCode versions. Coverage of `tests/e2e` network isolation is for this process's `fetch` and TCP sockets, not every possible native transport.

## Source references

- [OpenCode V2 plugin guide](https://opencode.ai/v2/docs/build/plugins/) and [server hooks](https://opencode.ai/v2/docs/build/plugins/server/).
- [OpenCode v2.2.5 model dispatch](https://github.com/anomalyco/opencode/blob/v2.2.5/packages/core/src/session/model-request.ts) and [retry](https://github.com/anomalyco/opencode/blob/v2.2.5/packages/core/src/session/runner/retry.ts).
- [Anthropic auth quota handler](https://github.com/ex-machina-co/opencode-anthropic-auth/blob/27e883afe139c1989bc1deb378fdba82f94dddf1/src/rate-limit.ts).
- [Official Codex usage client](https://github.com/openai/codex/blob/3026a8e54e0f48c4d8074cd700f35b0697abc329/codex-rs/backend-client/src/client/rate_limit_resets.rs), [backend models](https://github.com/openai/codex/blob/3026a8e54e0f48c4d8074cd700f35b0697abc329/codex-rs/codex-backend-openapi-models/src/models/rate_limit_status_payload.rs), and [error classification](https://github.com/openai/codex/blob/3026a8e54e0f48c4d8074cd700f35b0697abc329/codex-rs/codex-api/src/api_bridge.rs).
- [OpenUsage Claude usage client](https://github.com/robinebers/openusage/blob/c5a2f410280ef2be7931929f0c5c03a0a2a5726f/Sources/OpenUsage/Providers/Claude/ClaudeUsageClient.swift) and [Codex client](https://github.com/robinebers/openusage/blob/c5a2f410280ef2be7931929f0c5c03a0a2a5726f/Sources/OpenUsage/Providers/Codex/CodexUsageClient.swift).
- [CLIProxyAPI selectors](https://github.com/router-for-me/CLIProxyAPI/blob/7cad1cb7df48c6c5ffb7ff0b34ef8198806115bc/sdk/cliproxy/auth/selector.go).
