# API endpoints

## General information

All API responses are in JSON format. URLs are always relative to the site root, which in the case of the production site is https://racetime.gg. Some API data may contain absolute URIs, e.g. Twitch channel pages.

Users have a unique identifier, which is typically 16 characters, but may be longer or shorter. This identifier does not change, even if a user changes their name.

As this site is about racing, timing is important to get right. Along with the JSON response, all API endpoints will also have an `X-Exact-Date` HTTP response header, which will contain the current date/time in standard ISO format, precise to the last millisecond. You can use this to account for differences between the server's clock and your local one, plus latency to the server.

### Acceptable use

API data is cached to avoid causing strain on the server, and allow relatively frequent polling. For races running in real-time, it's important to be able to get up-to-date information, and so the cache will automatically invalidate whenever a race or entrant is updated.

Note that CloudFlare currently protects racetime.gg, so if you send too many requests you may have to clear a reCAPTCHA challenge from them. IP whitelisting is only available to trusted individuals.

## Category

Category information is available in JSON format by taking the category page URL and adding `/data`, for example the OoTR category data is available here: https://racetime.gg/ootr/data

This endpoint includes all the basic information about the category shown on the webpage, except for past races. Current races are given in a summarised format, full race information must be retrieved individually.

## Race

Race information is available in JSON format by taking the race page URL and adding `/data` (sound familiar?), for example: https://racetime.gg/test/disco-cloud-6452/data

This endpoint covers everything you might want to know about a race. All the data shown on the race page, except for chat messages, is provided. A full breakdown of entrants is also here, which is sorted by race status and finish position, as appropriate.

For races in progress, the timer is not part of the API response, since the API is cached it would be impossible to update this in real-time. To work out the timer, you should use the value of `started_at` (and the `X-Exact-Date` header to account for clock sync inaccuracy - see above) and `ended_at` (if the race has concluded).

Although datestamps are given with millisecond prevision, given the nature of the web and latency you should not assume the data given is actually accurate to that degree. As a rule, when displaying data times should be rounded to the nearest decisecond, at most.