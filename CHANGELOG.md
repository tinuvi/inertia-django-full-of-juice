# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.7.0] - 2026-12-24

### Added
- Django 6 support: the accepted range is now `>=5.2.11,<7.0` (it was `>=5.2.11,<6.0`).

### Removed
- Python 3.12 and 3.13 support: the minimum is now Python 3.14.

## [0.6.0] - 2026-09-27

### Added
- `INERTIA_SSR_TIMEOUT` setting (default `5.0` seconds) bounding the first-load SSR render call, passed verbatim to `requests` — a number (the connect and each wait for data; not a wall-clock cap), a `(connect, read)` tuple, or `None` to wait forever. Mirrors Laravel's `inertia.ssr.timeout` (`inertiajs/inertia-laravel@3.x` `config/inertia.php:34`, fed by the `INERTIA_SSR_TIMEOUT` env var; PR #916); like every setting here it is read from Django settings, so convert env vars yourself. Intentional divergences: Laravel defaults it to `null` because its HTTP client already falls back to a 30s timeout (10s to connect) — `requests` has no default at all, so the library ships a finite one, `5`, the official SSR docs' example value; and a plain number bounds the connect and each read rather than Guzzle's total transfer time.
- Django system check `inertia.E002` validating `INERTIA_SSR_TIMEOUT` whenever Django runs its checks (`runserver` / `manage.py check` / `migrate`; gunicorn and uWSGI don't): a positive, finite number; a 2-tuple whose items are such numbers or `None`; or `None` — never a bool. Without it a malformed value — typically an unconverted env-var string such as `"4"` — makes urllib3 raise `ValueError` on every render call, which the fallback catches, silently disabling SSR with a traceback per request; `inf` passes urllib3's validation and then overflows the platform clock on every call (`None` is the way to wait forever).

### Changed
- The SSR render call now gives up after 5 seconds by default (it used to wait forever): a render that legitimately takes longer now falls back to the client-side shell. Raise `INERTIA_SSR_TIMEOUT`, or set it to `None` to restore the old unbounded wait.
- The SSR fallback now catches only failures of the render call itself — `OSError` (everything `requests` raises: connection errors, timeouts, non-2xx responses, undecodable JSON; plus the plain `OSError` for a missing CA bundle), `ValueError` (a malformed timeout), `OverflowError` (a timeout too large for the platform clock) and `RecursionError` (pathologically nested JSON) — instead of every `Exception`. Anything else propagates, so a per-request deadline raised while the call waits (gunicorn's gevent worker with `gevent.Timeout(n, exception=SomeError)`) reaches the application instead of being turned into a `200` client shell; the deadline exception must not derive from any of those types (so not `TimeoutError` or its aliases `socket.timeout` / `asyncio.TimeoutError` / `concurrent.futures.TimeoutError`, which are `OSError`s). Intentional divergence: Laravel's `HttpGateway::dispatch` catches `Exception` (re-throwing only `StrayRequestException` and `SsrException`); PHP has no deadline that can interrupt the HTTP call this way.

### Fixed
- A successful SSR response without rendered markup — `{}`, or a missing, empty or non-string `body` — no longer renders a page without the app root that the client can never boot: like a JSON body that is not an object (e.g. the Vite dev server's `null` while warming up), it now falls back to the client-side shell and logs `SSR render request failed: the response has no rendered body`. Intentional divergence: Laravel's `HttpGateway::dispatch` (`src/Ssr/HttpGateway.php:69-75`) falls back only when the whole payload is empty; a present-but-empty `body` there still renders.
- A hung SSR service (accepting connections but never answering) no longer stalls the request indefinitely: the render call had no timeout, so `requests` waited forever and the client-shell fallback was unreachable exactly when it mattered — blocking a sync worker outright, and under gevent holding the request (and a worker connection slot) until the application's own deadline, then swallowing that deadline into a `200` client shell. It now falls back after `INERTIA_SSR_TIMEOUT` (#7).

## [0.5.1] - 2026-07-16

### Fixed
- The stale-asset-version `409 X-Inertia-Location` response now echoes the current server version in `X-Inertia-Version`, mirroring `inertiajs/inertia-laravel@3.x` `Middleware::onVersionChange` (PR #884, commit 022d54f, v3.1.1). Without it, the @inertiajs/core ≥3.6.0 background-request protection (PR #3180: a version-change 409 on an `async` request — `usePoll`, `router.reload()`, deferred props, `WhenVisible` — no longer forces a full-page navigation that destroys in-flight client state) could never engage against this adapter, because the client computes `versionChange` from that response header; the cancelable `inertia:location` event also always fired with `versionChange: false`. The header is set only on the automatic version-change 409 — manual `location()` / `inertia_redirect()` responses deliberately stay version-free so they always navigate. Set unconditionally, including the empty string when `INERTIA_VERSION` is unset (Laravel emits the empty header there too; the client treats empty and absent identically).

## [0.5.0] - 2026-06-10

### Added
- `inertia.precognition` module with a `@precognition(FormClass, *, form_kwargs=None)` view decorator and `is_precognitive(request)` / `validate_only_keys(request)` helpers (both exported from `inertia`), implementing the v3 Precognition wire contract: precognitive requests (`Precognition: true`) are answered without running the view body — `204 No Content` + `Precognition-Success: true` on success, `422` `{"message", "errors": {field: [messages]}}` on failure — every response gains `Vary: Precognition` (via `patch_vary_headers`), and precognitive responses echo `Precognition: true` (the v3 client throws without it). `Precognition-Validate-Only` scoping pops unlisted fields off the form instance before validation (with Laravel's `*` = one-dot-segment wildcard semantics); popped fields are absent from `cleaned_data` — cross-field `clean()` must use `.get()` (the documented Django contract) and `add_error()` on a popped field raises. Bodies are parsed as the client sends them (JSON by default, query params for GET/DELETE, multipart/urlencoded for POST and non-POST alike; non-POST multipart goes through `request.parse_file_upload`, the same parse and upload-handler freeze as Django's own POST path). `form_kwargs` — a per-request callable mirroring Django's `FormMixin.get_form_kwargs` — is splatted into the form constructor, unblocking `SetPasswordForm(user, …)`-style forms and ModelForm `instance` update flows. Sync views only — the shipped library is synchronous by design (async deployments are served by gevent): handing the decorator an `async def` view raises `TypeError` at decoration time (`asgiref.sync.iscoroutinefunction` guard), and ORM-touching validation (`ModelForm.validate_unique`, `ModelChoiceField` querysets) runs on the ordinary synchronous request path. `method_decorator`-compatible, with a `_check_request`-style TypeError guard (the `django/views/decorators/cache.py` idiom) when the first argument isn't a request. In Laravel this surface lives in `laravel/framework` (`HandlePrecognitiveRequests`, `Foundation/Precognition.php`, the precognition dispatchers), not `inertiajs/inertia-laravel` — the decorator is the Django mirror of the per-route `precognitive` middleware alias. Intentional divergence: an unparseable envelope (broken JSON, non-object JSON, corrupt multipart) returns our JSON `400` `{"message": "Malformed request body."}` with the `Precognition: true` echo, following Django core's explicit-400 stance for unreadable envelopes (`MultiPartParserError` → 400 in `django/core/handlers/exception.py`) instead of Laravel's coerce-to-empty → `422` (JSON via `Request::json`'s swallowed decode failure; multipart via PHP's native form parsing). The client has no `400` status hook, so the echo doesn't make it handle the `400` — it makes the rejection truthful (`HTTP error 400` with the JSON body on `error.response.data`) instead of the misleading missing-middleware error.
- `flash(request, /, **kwargs)` and the v3 `flash` page-object field: one-shot data merged into the session (`_inertia_flash`) and pulled at render time on every Inertia render, partial reloads included — mirroring `inertiajs/inertia-laravel@3.x` `ResponseFactory::flash()` / `Response::resolveFlashData()` (session key `inertia.flash_data`, pull semantics). Omitted when empty. `request` is positional-only, so a flash key literally named `request` stays usable. In mixed Inertia/classic apps, flashed state waits in the session for the next Inertia render (bounded by session expiry, the same as unread `contrib.messages`).
- `INERTIA_FLASH_FROM_MESSAGES` setting (default `False`): when enabled, each render drains `django.contrib.messages` (iterating the storage marks it used — the load-bearing mutation that lets `MessageMiddleware`'s exit path clear the store) into `flash["messages"]` as `{message, level, tags, extra_tags, level_tag}` dicts. Lazy translation proxies (`gettext_lazy` messages / `extra_tags`) are str-coerced during the drain, and `tags` is computed over the coerced values replicating `Message.tags`' join semantics (`django/contrib/messages/storage/base.py`) — reading `message.tags` raw would feed the proxy into `str.join` and raise `TypeError`. Render-time draining means partial reloads and multi-hop redirect chains can no longer consume a pending message without delivering it — the failure modes of the eager per-request middleware recipe.
- Built-in validation-errors flow: `flash_errors(request, errors)` (accepts a bound `django.forms` form or a `{field: message(s)}` mapping, normalized to lists of strings — `ValidationError` values flatten to their message strings via the `Form.add_error` idiom, and empty-list values are dropped at store time) stores one-shot errors in the session (`_inertia_errors`); each call REPLACES any errors already flashed, matching Laravel's `redirect()->withErrors()` replace semantics — Django form errors are a per-run snapshot of the whole submission, so stale fields from an earlier flash never resurface. The next render pulls them into the `errors` prop with first-message-per-field flattening and `X-Inertia-Error-Bag` nesting, mirroring `inertiajs/inertia-laravel@3.x` `Middleware::resolveValidationErrors`; non-field errors arrive under Django's literal `__all__` key (matching `errors.get_json_data()`). Shared or per-render `errors` props win over the session flow (and the session bag still ages out), so pre-0.5.0 hand-wired recipes keep working unchanged. Intentional divergence: errors are stored as a single default bag (Django has no `ViewErrorBag`), so bag nesting is driven purely by the request header.
- `redirect_back(request, *, errors=None, fallback="/")` — redirect-to-referrer helper mirroring Laravel's `Inertia::back()` + `redirect()->withErrors()` pairing. Intentional divergence: the `Referer` is validated with Django's `url_has_allowed_host_and_scheme` (the `contrib.auth` idiom) before use, so the attacker-controlled header can never produce an open redirect; unsafe or missing referrers use `fallback`, resolved through `django.shortcuts.resolve_url` so URL names work alongside literal paths.
- `defer(..., rescue=True)` and the v3 `rescuedProps` page-object field, mirroring `inertiajs/inertia-laravel@3.x` `ResponseFactory::defer($callback, $group, $rescue)` and `PropsResolver::resolveValue()`: when a rescuable prop's resolver raises, the exception is reported (here via `logger.exception` on the `inertia_django_full_of_juice` logger — the Django mirror of Laravel's `report()`), the prop is dropped from `props`, and its key is emitted in `rescuedProps` (only when non-empty). Rescued props also drop their merge metadata — `mergeProps` / `prependProps` / `deepMergeProps` / `matchPropsOn` never advertise a value that was dropped, mirroring how the rescued `continue` precedes `collectMetadata` in Laravel's `PropsResolver::resolveProps`. The check is duck-typed on `should_rescue()` like Laravel's `Rescuable` interface, so custom prop classes can opt in.
- v3 `sharedProps` page-object field and `INERTIA_EXPOSE_SHARED_PROP_KEYS` setting (default `True`): every response lists the deduped top-level key names (first dot segment) registered via `share()`, which the client uses to carry shared props over during instant visits — mirroring `inertiajs/inertia-laravel@3.x` `PropsResolver::resolveSharedProps()` and the `inertia.expose_shared_prop_keys` config. Intentional divergence: the auto-injected `errors` prop is not listed (Laravel lists it because its middleware *shares* errors; ours injects them at build time).
- `is_inertia(request)` public helper — the bare `X-Inertia` header check, mirroring Laravel's `$request->inertia()` request macro. `InertiaRequest.is_inertia()` and `InertiaMiddleware.is_inertia_request()` delegate to it.
- `ErrorsInput` (the `Mapping | BaseForm` alias accepted by `flash_errors` / `redirect_back`) is exported from `inertia` for typed call sites.

### Changed
- `inertia.test.inertia_page` builds its conditional page fields from a single declarative table instead of thirteen sequential `if` statements (SonarCloud S3776). Behavior is byte-identical — the three one-shot flags and `deferredProps` stay truthiness-gated, every other field stays presence-gated (`is not None`, empty containers included) — and adding future page fields is one table line.

### Fixed
- `from inertia import encrypt_history, clear_history` now works as the README has always documented — both helpers (and the new ones) are exported from `inertia/__init__.py`; previously the documented imports raised `ImportError`.
- One-shot session state now survives the `409` stale-asset refresh. `page_data()` stashes everything it pops from the session (`flash`, validation errors, the `clearHistory` / `preserveFragment` flags) on the rendered response, and `InertiaMiddleware.force_refresh` writes it back when that response is discarded for a `409 X-Inertia-Location` hard reload — extending the existing `storage.used = False` messages reset. This exceeds the session reflash in Laravel's `Middleware::onVersionChange` while satisfying the protocol's reflash mandate: Laravel's `Store::reflash()` only re-marks flash key names and cannot restore values the render already pulled (`ResponseFactory::pullFlashed` keeps no stash). Previously a `clear_history()` or `preserve_fragment()` call (and any 0.5.0 flash/errors) pending at an asset-version bump died silently with the discarded response.

## [0.4.0] - 2026-05-30

### Added
- `INERTIA_SSR_EXCLUDE` setting — a list of regex pattern strings matched (via `re.search`) against `request.path`. When a request path matches any pattern, `inertia/http.py` skips the SSR render call in `build_first_load_context_and_template` and falls back to the inline-JSON client-side shell, mirroring Inertia v3's "Excluding Routes from SSR". Patterns are compiled once per distinct pattern tuple (`_compiled_ssr_exclude`), following Django's own `SECURE_REDIRECT_EXEMPT` idiom in `SecurityMiddleware`. Emits a `first-load shell: skipping SSR for path=… (matched INERTIA_SSR_EXCLUDE pattern …)` DEBUG record on the `inertia_django_full_of_juice` logger. Defaults to `[]` (no exclusions). Mirrors Laravel's per-path SSR opt-out (`Inertia::withoutSsr` / the gateway `ExcludesSsrPaths` contract); diverges deliberately from Laravel's glob-against-full-URL-and-path matching to regex-against-`request.path` to match Django convention.
- `inertia/apps.py` with an `InertiaConfig` app config that registers a Django system check (`inertia.E001`) validating that every `INERTIA_SSR_EXCLUDE` entry is a compilable regex. A malformed pattern is reported at startup (`runserver` / `manage.py check` / `migrate`) instead of raising at request time.
- `INERTIA_VERSION` may now be a zero-arg callable in addition to a plain value. It is resolved once per request by the new `inertia.settings.resolve_inertia_version`, used both for the page-object `version` field (`inertia/http.py`) and the stale-asset comparison (`inertia/middleware.py`). Mirrors Laravel's version closure (`inertiajs/inertia-laravel@3.x` `src/ResponseFactory.php` `getVersion()`), letting consumers derive the asset version dynamically — e.g. `INERTIA_VERSION = lambda: staticfiles_storage.manifest_hash` to auto-bust on every deploy (Django 4.2+ with `ManifestStaticFilesStorage`).

### Fixed
- The `409 Conflict` + `X-Inertia-Location` stale-asset hard reload is now sent only for `GET` requests. `InertiaMiddleware` previously issued it on any method, so a stale `X-Inertia-Version` on a `POST` / `PUT` / `PATCH` / `DELETE` was wrongly converted to a 409. Per the v3 protocol these responses are GET-only — the follow-up GET after a redirect carries the version check — so the middleware now gates on the existing `is_stale_inertia_get`.
- `INERTIA_VERSION` is now cast to a string before being emitted and compared. A non-string value (e.g. an `int`) previously leaked a non-string into the page-object `version` JSON *and* made every `GET` stale — the string `X-Inertia-Version` header could never equal a non-string setting — forcing a 409 hard-reload loop. `None` now resolves to `""`, which disables asset versioning (the v3 client omits `X-Inertia-Version` when `page.version` is falsy), matching Laravel's `(string) null` cast in `ResponseFactory::getVersion()`.

## [0.3.1] - 2026-04-26

### Changed
- `inertia/http.py`, `inertia/middleware.py`, and `inertia/infinite_scroll.py` now emit DEBUG records on the `inertia_django_full_of_juice` logger for every protocol decision: partial-data / partial-except / except-once filtering, once-prop survival vs. skip, deferred-group emission and partial-render suppression, merge / prepend / deep-merge / scroll metadata emission and reset-driven removal, infinite-scroll merge-intent resolution, fragment-redirect rewrite, 302→303 method conversion, stale-version refresh, and one-shot consumption of `clearHistory` / `preserveFragment` session flags. The module-level logger handles are renamed `_logger` to mark them as private. The records are pinned by tests in `inertia/tests/test_logging.py` so the phrasing is a stable contract.

## [0.3.0] - 2026-04-26

Adds support for the [Inertia.js v3 protocol](https://inertiajs.com/docs/v3/core-concepts/the-protocol.md).

### Added
- `inertia.once(...)` and `OnceProp` for v3 once-props (skip resolving on cached client). Supports `key`, `fresh`, `expires_in` (`timedelta` or seconds) and `expires_at` (`datetime` or unix-ms) ergonomic options.
- `inertia.prepend(...)` and `PrependProp` for prepend-merge.
- `inertia.deep_merge(...)` and `DeepMergeProp` for deep-object merging.
- `match_on=` keyword on `merge()`, `prepend()`, `deep_merge()`, and `defer()` — emits `matchPropsOn` dot-paths so the v3 client can dedup merging by item id.
- `inertia.infinite_scroll(...)` and `InfiniteScrollProp` — server helper that reads `X-Inertia-Infinite-Scroll-Merge-Intent` at render time and emits the `scrollProps` page-object field with `pageName` / `previousPage` / `nextPage` / `currentPage` / `reset`.
- `inertia.preserve_fragment(request)` (session-flash) — emits `preserveFragment: true` on the next response so the v3 client carries the request URL fragment to the redirect target.
- `inertia.inertia_redirect(url)` — `409 Conflict` + `X-Inertia-Redirect` helper.
- `inertia.errors_response(errors, message=, status=)` — `422` JSON with `{message, errors}` body for `useHttp` (non-Inertia XHR) validation responses.
- Auto-injected `props.errors = {}` on every Inertia response when not already provided by the user. Does not clobber `share(request, errors=...)`. `errors` is exempt from `X-Inertia-Partial-Data` filtering so it survives partial reloads.
- Honor the `X-Inertia-Partial-Except` request header (precedence over `X-Inertia-Partial-Data`).

### Changed
- The page-object fields `encryptHistory`, `clearHistory`, and `preserveFragment` are now emitted only when `true` (v3 only-when-true convention). Test helpers updated accordingly.
- `InertiaMiddleware` now converts any redirect response whose `Location` contains a `#fragment` on an Inertia request into a `409 + X-Inertia-Redirect` so the v3 client preserves the fragment.
- The first-load page shell now emits `<script data-page="app" type="application/json">…</script>` followed by a bare `<div id="app"></div>`, replacing the legacy `<div id="app" data-page="…">` form. The v3 client refuses to boot from the legacy attribute. The page-data JSON has `<`, `>`, and `&` escaped as `<` / `>` / `&` to prevent script-context breakouts. `inertia_div()` test helper updated accordingly.

### Added
- `sample_project/` — thin Django + React app exercising every server helper (`once`, `defer`, `merge`, `prepend`, `deep_merge`, `infinite_scroll`, `preserve_fragment`, `inertia_redirect`, `useForm` validation).

## [0.2.0] - 2026-04-25

Type-hint and toolchain refresh.

### Added
- `inertia/py.typed` marker (PEP 561) so downstream type checkers honor the package's inline annotations.
- Generic `T` parameter on `CallableProp`, `OptionalProp`, `DeferredProp`, and `MergeProp`, propagated through the `optional()`, `defer()`, `merge()`, and `lazy()` helpers.
- `ParamSpec` + `Concatenate` on the `@inertia` decorator so wrapped view signatures flow through to call sites.

### Changed
- Logger is now `logging.getLogger("inertia_django_full_of_juice")` (replaces `getLogger(__name__)`).
- Toolchain bumped to Python 3.14: `ruff`, `mypy`, `django-stubs`, and `types-requests` upgraded; `target-version` aligned in ruff and mypy.
- `poetry.lock` is now committed for reproducible builds.
- Dockerfile no longer installs `git`.

## [0.1.0] - 2026-02-24

Initial release of the `inertia-django-full-of-juice` fork (forked from `inertia-django`).

### Added
- Static type hints throughout the codebase, verified with `mypy`, plus a `mypy` job in CI (#85).
- Logging when SSR render requests fail, surfacing previously-silent fallbacks to client-side rendering (#89).
- Django + React example project under `samples/` (#88).
- GitHub Actions workflows: `pr.yml` for linting and integration tests, `publish-package.yml` for tag-driven PyPI publishing.
- Docker Compose-based development workflow with streamlined linting and test scripts.

### Changed
- `InertiaRequest` now inherits from `HttpRequest` (#84), improving drop-in compatibility with Django middleware that type-checks `HttpRequest`.
- Replaced legacy CI workflows (`ci.yml`, `docs.yml`) with the fork-controlled `pr.yml` + `publish-package.yml`.
- Refreshed dependencies and project metadata in `pyproject.toml`.

### Removed
- Python 3.9 support (#86).
