# Live and liveblog APIs

Live TV section, liveblog list/detail/count, and breaking news.

Requires [common headers](./README.md#common-request-headers).

## `GET /request/live`

Live section (YouTube streams, liveblogs, banners).

| Query | Notes |
| --- | --- |
| `calltype` | Cache bypass |

Source: `src/pages/live`

## `GET /request/live/etnow`

ET Now live section (`hostid` defaults to `382`).

## `GET /request/liveblog`

Home liveblog list (max 20). Optional `msid` excludes that blog from the list.

Source: `src/pages/liveblog`

## `GET /request/liveblog/detail`

Liveblog detail + updates.

| Query | Required | Notes |
| --- | --- | --- |
| `msid` | Yes | Liveblog id |
| `hostid` | Yes | Channel |
| `pageNo` | No | Update page |
| `calltype` | No | Cache bypass |

Source: `src/pages/detail/liveblog.js`

## `GET /request/liveblog/count`

Liveblog update count.

| Query | Required |
| --- | --- |
| `msid` | Yes |
| `hostid` | Yes |

Source: `src/pages/detail/liveblogCount.js`

## `GET /request/setLiveBlogData`

**Required query:** `lang`

Rebuilds liveblog Redis data.

Source: `src/pages/liveblog/setData.js`

## `GET /request/breakingNews`

Breaking-news strip. Host id is derived from `lang`.

| Query | Notes |
| --- | --- |
| `calltype` | Cache bypass |

Source: `src/pages/breaking-news`
