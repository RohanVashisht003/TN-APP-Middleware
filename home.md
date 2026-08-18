# Home and navigation APIs

Home feed, L1 tabs, section widgets, and cache warmers.

Requires [common headers](./README.md#common-request-headers).

## `GET /request/home`

Home feed widgets (news, banners, cricket/election, stocks for ET Now, ads). Cached per platform, `fv`, `lang`, `userversion`, `userstatus`.

| Query | Notes |
| --- | --- |
| `calltype` | `update` to rebuild |

Source: `src/pages/home`

## `GET /request/home/etnow`

ET Now home feed. Optional `hostid` (default `382`), `upcache`.

## `GET /request/sectionWidget`

Home section widgets (branding, cricket, movie review, ads).

| Query | Notes |
| --- | --- |
| `calltype` | Cache bypass |

Source: `src/pages/home/sectionWidget.js`

## `GET /request/homeTabs`

L1 home category tabs. Hindi `fv >= 1021` uses NBT menu.

Source: `src/pages/home/menu.js`

## `GET /request/homeTabs/etnow`

ET Now home tabs.

## `GET /request/setNavigationData`

Rebuilds and caches navigation / L2 category data.

Source: `src/pages/setNavigation.js`

## `GET /request/setHomeData`

**Required query:** `lang` (must be in `LANGUAGES`)

Scheduler-style rebuild of home listing Redis keys.

Source: `src/pages/home/setData.js`
