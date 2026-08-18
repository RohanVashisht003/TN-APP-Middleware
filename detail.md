# Detail APIs

Article, video, photo, and movie-review consumption pages, plus related rails.

Requires [common headers](./README.md#common-request-headers).

## `GET /request/detail`

Article, video, photo, or movie-review detail.

| Query | Required | Notes |
| --- | --- | --- |
| `msid` | Yes | Story id |
| `hostid` | Yes | Channel |
| `section` | No | Section hint |
| `parentid` | No | Parent / series id |
| `calltype` | No | Cache bypass |

Also mounted at `/request/sdk/detail`.

Source: `src/pages/detail`

## `GET /request/et/detail`

ET Now article detail (`msid` + `hostid` required).

Source: `src/pages/detail/etdetail.js`

## `GET /request/getMoreStories`

Related / more-stories rail for a detail page.

Source: `src/pages/detail/moreStories.js`

## `GET /request/similarVideo`

Related videos.

| Query | Required |
| --- | --- |
| `msid` | Yes |
| `hostid` | Yes |
| `calltype` | No |

Source: `src/pages/similarVideo.js`

## `GET /request/moviereview`

Movie review listing / data.

Source: `src/pages/moviereview`
