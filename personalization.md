# Personalization, location, and notification APIs

My feed, geo lookup, notification CSV, and release notes.

Most routes require [common headers](./README.md#common-request-headers). `/request/notifications` does not.

## `POST /request/myfeed`

Personalized feed.

| Location | Field | Required |
| --- | --- | --- |
| Query | `uid` | Yes |
| Query | `calltype` | No |
| Body | `authors` | Yes (array) |
| Body | `categories` | Yes (array) |

Source: `src/pages/myFeeds`

## `GET /request/locate`

Full geo payload: country, region, city, timezone (defaults India / New Delhi).

Source: `src/pages/location`

## `GET /request/locate/country`

Country code only.

## `GET /request/locate/city`

City name only.

## `GET /request/notifications`

Renders today’s notification CSV from S3 as an HTML list (`notificationlist` pug view). No common-header validation.

Source: `src/pages/notifications`

## `POST /request/releaseNote`

**Body:** `{ "currentVersion": "x.y.z" }` required.

Release-note highlights for the current app version. Query `calltype` supported.

Source: `src/pages/releaseNotes`
