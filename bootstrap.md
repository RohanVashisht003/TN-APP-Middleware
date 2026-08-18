# Bootstrap APIs

First-launch config: master feed URLs, bottom tabs, force-update, and translations.

Requires [common headers](./README.md#common-request-headers).

## `GET /request/master/root`

First-launch root feed. Returns continent and master-feed URL / update timestamp for the platform.

Source: `src/pages/root`

## `GET /request/master/root/etnow`

ET Now variant of the root feed.

## `GET /request/master`

Platform master config (URLs, ads, feature flags). Android vs iPhone config from `src/pages/master`.

For `fv > 1018` and `lang=en`, shorts URL is rewritten to `/request/socialVideos`.

## `GET /request/master/etnow`

ET Now master config.

## `GET /request/bottom`

Bottom tab bar sections. Feed version can rewrite Reels / Web Stories URLs.

- `fv >= 1019` and `lang` in `en`, `hi`: Reels points at `/request/socialVideos`
- `fv > 1016` for regional langs: Web Stories `hasChildren` query is stripped

Source: `src/pages/bottom`

## `GET /request/bottom/etnow`

ET Now bottom bar.

## `GET /request/forceUpdate`

**Required header:** `userversion`

Returns `{ isForceUpdateRequired: true|false }` by checking the app version against CMS force-update ids.

Source: `src/pages/forceupdate.js`

## `GET /request/translation`

Static translation / copy strings for the requested `lang`.

Source: `src/pages/translation`
