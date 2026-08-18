# Video and shorts APIs

Video listings, in-app shorts, social Reels, and paraphrased app shorts.

Requires [common headers](./README.md#common-request-headers).

## Video listing

### `GET /request/videoList`

| Query | Notes |
| --- | --- |
| `seopath` | Default `videos` |
| `msid`, `hostid` | Section / channel |
| `pageNo`, `limit` | Pagination |
| `hasChildren`, `section`, `fromHome` | Listing mode |
| `calltype` | Cache bypass |

Source: `src/pages/videolisting`

### `GET /request/videoList/etnow`

ET Now video listing.

### `GET /request/setVideoListData`

**Required query:** `lang` — rebuilds video listing cache.

Source: `src/pages/videolisting/setVideoListData.js`

## Shorts

### `GET /request/shorts`

In-app video shorts listing.

| Query | Notes |
| --- | --- |
| `pageNo`, `limit` | Pagination |
| `fromWidget` | Widget vs full feed |
| `calltype` | Cache bypass |

Regional langs (`mr`, `bn`, `ta`, `te`, `ml`, `kn`) fall back to Hindi shorts data.

Source: `src/pages/shorts`

### `GET /request/setShortsData`

**Required query:** `lang` — rebuilds shorts cache.

Source: `src/pages/shorts/setData.js`

### `GET /request/socialVideos`

Social / Reels-style video feed (used as shorts URL for newer English builds).

| Query | Notes |
| --- | --- |
| `pageNo`, `limit` | Pagination |
| `calltype` | Cache bypass |

Source: `src/pages/shorts/socialVideos.js`

## App shorts (news-in-brief)

### `GET /request/getShortListData`

App shorts listing (paraphrased shorts).

| Query | Notes |
| --- | --- |
| `pageNo`, `limit` | Pagination |
| `calltype` | Cache bypass |

Source: `src/pages/appshorts`

### `GET /request/getShortListData/ai`

AI shorts listing.

### `GET /request/getShortListData/ai/:home?`

AI shorts, optional `:home` path segment for the home-rail variant.

### `GET /request/getShortListData/ai/page-data/:home?`

AI shorts page-data payload. Optional query `qLang` overrides header `lang`.

### `GET /request/setShortListData`

**Required query:** `lang` — rebuilds app-shorts cache.

Source: `src/pages/appshorts/setShortListData.js`

### `GET /request/setShortListData/ai`

Rebuilds AI shorts cache.

### `POST /request/paraPhrasing`

Upload paraphrased short text.

**Body:** `{ "msid": "...", "hostid": "...", "text": "...", "title": "..." }` (`msid` required)

Writes Redis + S3 / blob storage.

Source: `src/pages/paraphrasing`
