# Web stories, briefs, and photo APIs

Web stories, news-in-brief, and photo galleries.

Requires [common headers](./README.md#common-request-headers).

## Web stories

### `GET /request/webstories`

| Query | Notes |
| --- | --- |
| `seopath` | Default `web-stories` |
| `pageNo` | Pagination |
| `hasChildren` | Child sections |
| `fromHome` | Home vs full listing |
| `calltype` | Cache bypass |

Source: `src/pages/webstory`

### `GET /request/setWebstoryData`

**Required query:** `lang` — rebuilds web-story cache.

Source: `src/pages/webstory/setWebstoryData.js`

## Briefs

### `GET /request/briefList`

News-in-brief listing.

| Query | Notes |
| --- | --- |
| `pageNo` | Pagination |
| `calltype` | Cache bypass |

Source: `src/pages/brief`

### `GET /request/setBriefData`

**Required query:** `lang` — rebuilds brief cache.

Source: `src/pages/brief/setData.js`

## Photo gallery

### `GET /request/photogallery`

| Query | Notes |
| --- | --- |
| `seopath`, `hostid`, `msid` | Gallery / section |
| `pageNo`, `limit` | Pagination |
| `hasChildren`, `fromHome` | Listing mode |
| `calltype` | Cache bypass |

Source: `src/pages/photogallery`

### `GET /request/sectionList`

Photo gallery L2 / section list.

Source: `src/pages/photogallery/sectionlist.js`

### `GET /request/setPhotogalleryData`

**Required query:** `lang` — rebuilds photogallery cache.

Source: `src/pages/photogallery/setData.js`
