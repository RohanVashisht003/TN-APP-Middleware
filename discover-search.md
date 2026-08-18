# Discover, topic, and search APIs

Discover widgets, keyword topics, full-text search, and trending topics.

Requires [common headers](./README.md#common-request-headers).

## `GET /request/discover`

Discover page widgets (trending, photos, web stories, shorts, watch). Config is language-specific (`src/pages/discover/config-*.js`).

| Query | Notes |
| --- | --- |
| `pageNo` | Used by trending slider |
| `calltype` | Cache bypass |

Hindi `fv >= 1021` uses a `_v2` Redis key.

Source: `src/pages/discover`

## `GET /request/topic`

Topic / keyword listing.

| Query | Required | Notes |
| --- | --- | --- |
| `keyword` | Yes | Topic term |
| `hostid` | Yes | Channel |
| `contenttype` | No | `all` (default), `image`, `video`, `liveblog`, `article` |
| `pageNo` | No | Default current page |
| `calltype` | No | Cache bypass |

Source: `src/pages/topic`

## `GET /request/search`

Full-text search.

| Query | Required | Notes |
| --- | --- | --- |
| `keyword` | Yes | Search term |
| `contenttype` | No | `all`, `image`, `video`, `liveblog`, `article` |
| `pageNo` | No | Pagination |
| `calltype` | No | Cache bypass |

Source: `src/pages/search.js`

## `GET /request/search/etnow`

ET Now search (same router as `/request/search`).

Also mounted at `/request/search/etnow` from `src/pages/index.js`.

## `GET /request/searchPage/etnow`

ET Now search landing / page chrome.

Source: `src/pages/searchPage`

## `GET /request/trendingTopics`

Trending topics list for the requested language.

Source: `src/pages/trendingtopic.js`
