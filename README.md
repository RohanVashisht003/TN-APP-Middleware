# API docs

App and ops APIs for the Times Now / ET Now backend. Default local port: `8030` (`yarn dev`).

| Prefix | Source | Purpose |
| --- | --- | --- |
| `/` | `index.js` | Health checks |
| `/request` | `src/pages` | App-facing page APIs |
| `/api` | `src/apis` | Internal / ops APIs |

## Files by type

| File | Covers |
| --- | --- |
| [health.md](./health.md) | Health and smoke-test routes |
| [bootstrap.md](./bootstrap.md) | Master, root, bottom bar, force update, translations |
| [home.md](./home.md) | Home feed, tabs, section widgets, navigation cache |
| [listing.md](./listing.md) | Category, premium, SDK, and Glance listings |
| [discover-search.md](./discover-search.md) | Discover, topics, search, trending |
| [detail.md](./detail.md) | Article / video / photo detail, related stories |
| [live.md](./live.md) | Live TV, liveblog, breaking news |
| [video-shorts.md](./video-shorts.md) | Videos, shorts, social Reels, app shorts |
| [stories-photos.md](./stories-photos.md) | Web stories, briefs, photo galleries |
| [personalization.md](./personalization.md) | My feed, location, notifications, release notes |
| [carplay.md](./carplay.md) | CarPlay and test section |
| [etnow-markets.md](./etnow-markets.md) | ET Now stocks, MF, IPO, Apex |
| [internal.md](./internal.md) | `/api` purge, Redis, queue, ratings |

## Common request headers

Almost every `/request` route uses `commonValidator`. Missing or invalid headers return `400` with `{ "status": false, "response": "Valid Param Empty" }`.

| Header | Required | Values | Description |
| --- | --- | --- | --- |
| `platform` | Yes | `android`, `iphone` | Client OS |
| `lang` | Yes | `en`, `hi`, `mr`, `bn`, `te`, `ta`, `kn`, `ml`, `et` | Content language (`et` = ET Now) |
| `fv` | Yes | number (e.g. `1010`, `1021`) | Feed / app feature version |
| `nativelang` | No | same as `lang` | Native language for ads and copy |
| `userstatus` | No | app user-status enum | Defaults to non-logged-in |
| `userversion` | Some | app version string | Required by force-update; used in cache keys |

## Common query parameters

| Param | Description |
| --- | --- |
| `calltype` | Pass `update` to bypass Redis and rebuild the payload |
| `upcache` | ET Now equivalent of cache refresh (`2` ≈ `calltype=update`) |
| `pageNo` / `pageno` | Page number (default `1`) |
| `limit` | Page size |
| `hostid` | CMS host / channel id |
| `msid` | Story / section / media id |
| `seopath` | SEO path / category slug |
| `fromWidget` | `true` when the listing is opened from a home widget |
| `section` | Listing variant (`catListing`, `homeTabs`, `tabs`, CarPlay section, etc.) |

## Common response shape

```json
{ "status": true, "response": { "items": [], "pagination": {} } }
```

| Status | Meaning |
| --- | --- |
| `200` | Success (`status: true`) |
| `400` | Missing / invalid headers or required params |
| `404` | No data (`status: true`, `msg: "No Data Found"` on many listing routes) |
| `500` | Server error |
| `503` | Health check failed |

A `redis-data: HIT` response header means the payload was served from Redis.

## Languages and apps

| `lang` | App / edition |
| --- | --- |
| `en` | Times Now English |
| `hi` | Times Now Hindi / NBT (newer `fv`) |
| `mr`, `bn`, `te`, `ta`, `kn`, `ml` | Regional editions |
| `et` | ET Now |

ET Now routes are typically suffixed `/etnow` and use host `382` unless overridden.

## Caching

- Successful payloads are stored in Redis. Keys are built by `src/util/redisKeyGenerator.js` from platform, `fv`, `lang`, page name, and entity ids.
- `calltype=update` (or `upcache=2` on several ET Now routes) skips the read and writes a fresh key.
- Home, listing, detail, shorts, and video caches are also refreshed by `src/apis/scheduler.js` (disabled when `APP_ENV=stg`).
- Cron / set-* routes (`/request/setHomeData`, `/request/setShortsData`, …) exist so ops can warm cache per language.

## Example

```http
GET /request/home HTTP/1.1
Host: localhost:8030
platform: android
lang: en
fv: 1021
nativelang: en
userstatus: NON_LOGGED_IN
```
