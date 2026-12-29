# Changelog

Version numbers follow [semantic versioning](https://semver.org): the major digit moves when a
recipe or a rule that integrators depend on changes meaning, the minor when surface is added, the
patch for corrections that change nothing you would have written differently.

The same version is published to both distributions — the Claude skill and the Gemini gem — from
the same source.

## 8.0.0 — 2026-12-21

**A new phone number of your own is verified by SMS first, and the login asks for the current
password too** (`references/api.md`, section "Changing a password, a phone number or an e-mail").
API 5.104. Major: code that sends a new number with the right `current_password` alone now gets
`PHONE_NUMBER_NOT_VERIFIED` until the person who holds the phone types the code.

- `POST /me/phone_number/verification` (`phone_number`, a mobile line) sends a six-digit code, and
  `POST /me/phone_number/verification/confirm` (`phone_number`, `code`) verifies the number for one
  change; `INVALID_PHONENUMBER`, `INVALID_CODE`, `503 SMS_UNAVAILABLE`, `403` to a restricted key,
  an impersonated session or an SSO company, `429 TOO_MANY_ATTEMPTS` with `Retry-After` (the SMS
  per user with the two-factor codes and per number, the codes tried per user: the rate limits of
  7.1.0, no figure published), `503 SERVICE_UNAVAILABLE` with `Retry-After` when the service that
  counts is unavailable,
- `PATCH /me`, and `PATCH /users/{user_id}` on yourself, refuse a new non-null `phone_number`
  without that proof: `400 INVALID_FORM` with `PHONE_NUMBER_NOT_VERIFIED`, looked at once
  `current_password` is right; removal, the same number, or another user's number take no SMS,
- `PATCH /users/{user_id}` asks for `current_password` with a new `login` as well,
- `PATCH /users/{user_id}` on yourself answers `403` to a restricted key or an impersonated session
  for any of the four values, as `PATCH /me` already did.

**An e-mail address moved by someone else holds back the reset of a second factor**
(`references/api.md`, *Resetting a lost second factor* and the `current_factor_code` table). API
5.105: `PATCH /users/{user_id}` on another user's `email` mails the former address and kills a pending
lost password link, and is refused with `USER_TWO_FACTOR_RESET_PENDING` while a reset of that user's
second factor waits for a new factor, even once the enrolment link expired; `POST /users/{user_id}/two-factor/reset` answers `403 USER_EMAIL_RECENTLY_CHANGED` for
seven days after such a change. On the key owner's own account, `PATCH /users/{user_id}` asks for
`current_factor_code` like `PATCH /me`: to remove the verified number when the company texts codes,
and, in any company asking for a second factor, for a new `email`.

**A sign-in by login and password goes through a second step when the company asks for a second
factor** (`references/api.md`, *Authentication*, the relay list and the table of *Rate limits*, the
`403` and `429` rows of *Status codes and errors*, the endpoint map). API 5.105 and 5.106: when the
company asks for a second factor (`authentication_two_factor_methods` not empty), the right login
and password on `POST /authent/token/unique` answer `403 TWO_FACTOR_REQUIRED`, not counted as a
failed attempt, with `data`: `challenge`, `methods` (`totp`, `email`, `sms`), `recovery_code` and
`expires_in`. `POST /authent/two-factor/code` (`challenge`, `method` at `email` or `sms`) sends a
code, `204`; `POST /authent/two-factor/token` (`challenge`, `code`) gives the token for the code
sent, the code of the authentication app or a recovery code. `INVALID_TWO_FACTOR_CODE`,
`INVALID_TWO_FACTOR_CHALLENGE` (start again from the password), `METHOD_NOT_OFFERED`,
`429 TOO_MANY_CODES` per user with the sign-in of the back-office, `502 CODE_NOT_SENT`, and the
`429` and `503` of `POST /authent/token/unique`. A relay sends `X-Streamlike-Client-IP` and its
`LOGIN_RELAY` key on the three calls: a challenge opened through a relay is only taken from it. A
company created from 5.105 on starts with the second factor by e-mail turned on, except a
Streamlike Eco company. Major because the single-use token recipe, and the relay built on it, now
stop at a `403` for those users until the second step is written; a permanent key asks for no
second factor.

**A user created with its API key** (`references/api.md`, new section *Creating a user with its
key*, the `Identity` row of the endpoint map). API 5.106: `POST /users` takes an optional `api_key`
object (`name`, `roles`, `expiration`: the fields of `POST /me/keys` but `type`) and answers the key
in `api_key`, its value in `api_key.token` shown in that `201` only. Roles capped by the groups of
the new user and by the caller (without `roles`, every right of the user, or the roles both hold
when the user holds more than the caller), a restricted calling key handing down its list and its
end date at most; `API_KEY_NOT_AVAILABLE` without the `sl_api_access` option; a key refused and no user is
created. `api_key` is not a field of the user: strip it before posting the object back.

**Two-factor codes are texted only to a verified number** (`references/api.md`, "Changing a
password, a phone number or an e-mail"). API 5.105: a number set through `POST /users` or by an
administrator is stored, but codes go by e-mail until its holder verifies it with the two
`/me/phone_number/verification` calls above; a number already on an account before 5.105 keeps
receiving them. `GET /me` gains the read-only `phone_number_verified_at`: strip it before posting
the object back.

**The second factors a company allows, as a list** (`references/api.md`, new section, *Authentication*,
the relay list of *Rate limits*). API 5.105:
`authentication_two_factor_methods` on `/companies/preferences`, any of `totp` (an authentication
app), `email`, `sms`; an empty list asks for none, and a new company starts at `["email"]`
(the e-mail default above). `authentication_two_factor` is kept: written, it replaces the whole list; sent with the
list, the list wins; read, it is absent when the list holds `totp`, so a client that reads only the
former key must not take its absence for "no second factor". The app is set up and turned off on
the back-office My account screen only: `POST /me/totp/setup`, `/verify` and `/disable` answer `403`
to any API key. `GET /me` gains the read-only `totp_enabled_at`: strip it before posting the object
back.

**Recovery codes of the authentication app** (`references/api.md`, *The second factors a company
allows*). API 5.105: ten one-time codes, handed over by `POST /me/totp/verify`, that stand for a code
of the app to sign in or to turn it off; `POST /me/totp/recovery-codes` draws new ones. Like the rest
of `/me/totp/*`, back-office screen only, `403` to any API key. `GET /me` gains the read-only
`recovery_codes_remaining`, absent while the user has no app: strip it before posting the object
back.

**Proving a current second factor** (`references/api.md`, new section, the `PATCH /me` row of
*Changing a password, a phone number or an e-mail*, the `Me` row of the endpoint map). API 5.105: when
the company asks for a second factor and texts two-factor codes, whatever factors the user has (the
e-mail stands for a user with no app nor verified number), `POST /me/phone_number/verification/confirm`
for a number other than the verified one asks for `current_password` and `current_factor_code`, and
`PATCH /me` asks for `current_factor_code` to remove the verified number; `400 INVALID_FORM`
with `MANDATORY_CURRENT_FACTOR_CODE` or `INVALID_CURRENT_FACTOR_CODE`, `429 TOO_MANY_CODES` past five
wrong codes. The new number set after its confirmation needs no code. `GET /me` gains the read-only
`current_factor_methods` (`totp`, `recovery_code`, `sms`, `email`; `["email"]` for a user with no
other factor), absent in a company without a second factor:
strip it before posting the object back. `POST /me/factor-code` sends the code by SMS or e-mail
(`204`, `400 METHOD_NOT_OFFERED`, `429`, `502 CODE_NOT_SENT`, `503`). An integration that changes a
user's phone number now fails where it used to work.

**Resetting a lost second factor** (`references/api.md`, new section, the `Identity` row of the
endpoint map). API 5.105: `POST /users/{user_id}/two-factor/reset`, with `USER_EDIT` and the caller's
`current_password`, untrusts the user's number, revokes its app and recovery codes and closes its
sessions; its permanent keys keep working. The user gets a mail with a 24-hour enrolment link.
The caller's password is judged before the user is looked up; then `403 INVALID_USER` (oneself), `USER_HOLDS_MORE_ROLES`, `USER_SIGNS_IN_WITH_SSO`, `404` outside the
company, `429 TOO_MANY_CURRENT_PASSWORD_ATTEMPTS`.

Not in production yet when this entry was written.

## 7.1.0 — 2026-12-15

**Rate limits** (`references/api.md`, new section; `references/security.md`;
`cookbook/server-ingest.md`). API 5.103: `429` with `Retry-After`, in seconds. `TOO_MANY_ATTEMPTS` on
`POST /authent/token/unique` after repeated failures, where even the right password is refused until
the wait is over, and in place of the `401` of a refused token when its address has presented too
many of them: a valid token is never refused, and a client that waits for a `401` to sign in again
treats this `429` the same way after the wait. `TOO_MANY_REQUESTS` on any endpoint beyond the overall
rate of a user, all its keys, tokens and back-office session together. No limit is published as a
figure. `POST /authent/token/unique` and the media password page answer `503` with `Retry-After` when
the service that counts is unavailable. Cross-site calls to `POST /authent/token/unique` are not
refused but have their own ceiling per address; `POST /password` answers them `403`, so a form hosted
outside the player, or an `<iframe sandbox>` without `allow-same-origin`, can no longer submit the
password, while the player's form in an ordinary iframe still can. The report form of the player answers `429` per address, every call
counted, whatever the media it names. A backend that signs its users in through
`POST /authent/token/unique` names each user's address in `X-Streamlike-Client-IP`, with a key that
carries the `LOGIN_RELAY` role, granted by Streamlike: its users' failures then count apart, and it
signs in the users of the company of the key only. Wait for `Retry-After`, then send the same call again. Minor because it is
behaviour added: nothing an integration already does changes meaning, but a client with no branch for
`429` now has one to write. Not in production yet when this entry was written.

## 7.0.0 — 2026-12-15

**A key alone no longer moves the credentials of an account** (`references/api.md`, new section
"Changing a password, a phone number or an e-mail", and the 429 row of Status codes and errors).
API 5.99: `PATCH /me` asks for `current_password` to set `password` or change `phone_number`;
`PATCH /users/{user_id}` asks for it to set `password` or change `phone_number` or `email` of the
user edited, and there it is the caller's own password, not the edited user's. Missing or wrong, the
call answers `400 INVALID_FORM` with `MANDATORY_CURRENT_PASSWORD` or `INVALID_CURRENT_PASSWORD`;
five wrong ones in 15 minutes and the next answers `429 TOO_MANY_CURRENT_PASSWORD_ATTEMPTS` with
`Retry-After`. A caller of a company signing in through its SSO gets `403` on such a change. Major
on its own: a provisioning script that wrote these fields with a key now fails until it sends the
password — or, for an integration that creates and runs the accounts of its clients, until it calls
with a key restricted to a role list naming `USER_CREDENTIALS_MANAGE`, a role Streamlike grants on
request: such a key needs no password for the users of its subsidiaries, and each change is written
to their company's action journal. Not in production yet when this entry was written.

## 6.2.0 — 2026-12-10

**A password or two-factor phone number change closes the user's other sessions**
(`references/api.md`, Session token, and the `401` worth retrying). API 5.91.

- a new `password` or `phone_number` through `PATCH /me` or `PATCH /users/{user_id}`, or the lost
  password page, revokes every session token of the user except the one that made the change and
  the tokens it was minted from: `401 NO_SUCH_TOKEN` afterwards,
- permanent keys are not touched: a session token minted from a key comes back with
  `POST /authent/token/session`,
- the same phone number sent again, or any other field, closes nothing.

## 6.1.0 — 2026-12-09

**Every API answer carries an `X-Request-Id` header** (`references/api.md`, Status codes and
errors). Send your own, 1 to 128 characters of `A-Za-z0-9._:-`, and it comes back on the answer;
quote it to Streamlike support to have that call found in our logs.

## 6.0.0 — 2026-12-08

**New passwords follow a stricter policy** (`references/security.md`, User passwords): 12
characters at least, none from a public list of breached passwords, none containing the company,
the login or the user's name. `POST /users`, `PATCH /users/{user_id}` and `PATCH /me` answer `400`
with `INVALID_PASSWORD`, `INVALID_PASSWORD__COMPROMISED` or `INVALID_PASSWORD__CONTEXT`;
`password_rule_min_size` below 12 answers `INVALID_PASSWORD_RULE_MIN_SIZE`. Passwords are no
longer trimmed, at creation or at sign-in. Existing passwords keep working.

**Plain HTTP is refused** (`references/api.md`, Authentication): `http://api.streamlike.com`
answers `403` instead of redirecting to HTTPS.

**Send the open engagement segment when nothing will extend it** (`references/analytics.md`,
Reporting engagement from your own player): on a pause, at the end of the media, and when the page
is hidden or unloaded, with a keepalive request. A player that only reports at a fixed cadence loses
the last seconds of every playback. The Streamlike player does so itself.

**A viewer who watched to the end starts again from the start** (`references/analytics.md`,
Identifying a viewer): the Streamlike player opened with a `user_token` resumes on the last position
seen, except in the two closing seconds of the media. `/ws/resume` still answers the last position.

**A referrer rule now decides who may frame the player** (`references/security.md`, new sections
"Where a referrer-protected media can be embedded" and "What the player pages send"). A media with
a referrer rule can only be embedded in an iframe from the hosts of the rule, and the browser
checks every ancestor, not only the parent: a listed page itself framed by an unlisted portal stops
playing until the portal's host joins the rule. `/play` still answers `200` in that case, so a
`HEAD` probe does not see it. The player pages also carry a `Content-Security-Policy` and
`Referrer-Policy: strict-origin-when-cross-origin`; a custom HTML tag of a Google Tag Manager
container has to carry the page's nonce. Major because a referrer rule changes meaning: an embed
that plays today through an unlisted ancestor stops. Not in production yet when this entry was
written.

**Only the embedding page drives the player** (`references/player-embed.md`, Controlling the player
from the page). The player takes `postMessage` commands from the window right above its iframe only,
and addresses its events to that page's origin instead of any origin: a sibling iframe or a page
further up is no longer heard nor answered. Numeric commands take a JSON number or a plain decimal
string. Under `referrerpolicy="no-referrer"` or `"same-origin"` on the iframe, Firefox gets its
events once the page has sent a first command, and the `ready` of the first media is lost. The
waiting room of a live follows the same rule: its `live-pending` and `live-ended` go to the origin
of the embedding page, and in that Firefox case it answers the first message of the page after each
reload. A page without an origin (sandboxed iframe without `allow-same-origin`, `data:` URL) gets no
event. Not in production yet when this entry was written.

**A search term holds 255 characters, a SCORM package keeps the player parameters only, the oEmbed
markup is escaped, an attachment of an unknown type is an octet stream** (`references/api.md`,
Listing, paging and shaping, and Four responses that are not the shape you expect; `references/webservices.md`,
`/ws/playlist`; `references/feeds.md`, mRSS and SCORM; `references/player-embed.md`, oEmbed).
API 5.89: `search` over 255 characters answers `400 INVALID_PARAMETER` on every list that takes it.
Webservices 5.30: `query` over 255 characters answers `404` on `/ws/playlist` and `/ws/rss`. Both
used to be searched, or to answer `500` once long enough. `GET /medias/{media_id}/scorm` forwards
to the iframe of the package the parameters the player knows and nothing else; `med_id`,
`permalink` and `live_id` are ignored, the package plays the media of the path. The `html` of an
oEmbed answer escapes the address of its iframe (`&amp;` between the parameters when `maxwidth` or
`maxheight` is passed), and an oEmbed error asked in `format=xml` is an XML document instead of an
empty body. `GET /medias/{media_id}/attachments/{position}/file` and its hibernation twin serve a
file name extension outside their short list as `application/octet-stream` instead of `video/mpeg`;
the filename in `Content-Disposition` remains what to read. Not in production yet when this entry
was written.

**A number of the player stays in its range, a tracking identifier in its character set**
(`references/player-embed.md`, Every player parameter; `references/analytics.md`, Third-party
tracking). On the player URL, a number outside the range of its parameter is ignored, as a value of
the wrong type already was: `volume` goes from 0 to 1, `logo_alpha` and `background_opacity` from 0
to 100, `subtitles_size` from 0 to 20, `max_width` and `max_height` start at 1, `inline_throttling`,
`live_wait` and `sltoken_duration` at 0; `throttling` still takes a negative number. `volume=50`
used to reach the player, which could not apply it: send `volume=0.5`. API 5.89: the same ranges
hold in the `settings` of `/playersettings`, where a number outside answers `400 INVALID_FORM`
with `INVALID_SETTINGS_` and the name of the parameter; and the identifiers of a tracking
(`/trackings`) take letters, digits, dot, underscore and hyphen only (a Google Analytics account
and an AT Internet campaign also take a space inside the name), a Matomo address
being `http://`, `https://` or `//` and a host. Not in production yet when this entry was written.

**The file content must match the media type** (`references/api.md`, "Any container the encoder
reads is accepted"). API 5.89: a file uploaded or taken from the FTP watchfolder answers
`400 INVALID_FORM` with `INVALID_SOURCE_ENCODE_CONTENT` when it carries a video stream for an audio
media (a video renamed `.mp3`) or only sound for a video media (an mp3 renamed `.mp4`); embedded
cover art is still accepted. An integration that relied on the extension alone now gets a refusal it
should handle. Not in production yet when this entry was written.

## 5.25.0 — 2026-12-01

**A query parameter of the wrong shape** (`references/api.md`, Listing, paging and shaping; Status
codes and errors). API 5.88: a list sent to a filter that takes one value, a list inside a list and
a sort that is not a string answer `400 INVALID_PARAMETER` or `400 INVALID_SORTS` instead of `500`.
`encoded[]=1` and the other boolean filters used to answer `200` with the filter ignored, and now
answer `400`: send `encoded=1`. Minor because an error code is added. Not in production yet when
this entry was written.

**What a redirection of the player keeps** (`references/player-embed.md`, Player URLs). The password
page, the iframe of a webinar and the scheduler of a streamout keep only the parameters of the player
in the URL they rebuild: a name of your own is dropped, `utm_source` is kept. Not in production yet
when this entry was written.

## 5.24.0 — 2026-12-01

**What a skin may load, and the name of an attachment** (`references/player-embed.md`,
`references/api.md`). API 5.87: an uploaded skin may fetch only relative paths, the platform CDN,
Google Fonts and `data:` URIs of pictures and fonts, in https; anything else is refused with an
`INVALID_SKIN_*` code, so a skin that loaded a font from its owner's server must inline it. An
attachment is stored under the extension of its content, not of the name sent, so `filename` and
`public_url` are read back from the response. An SVG logo is stored cleaned (scripts, event
handlers and outside references removed), refused with `INVALID_SVG_CONTENT` when it is no SVG
document; the bundle does not describe logo uploads, so nothing else changes. Minor because rules
are added on existing endpoints and no recipe changes meaning. Not in production yet when this entry
was written.

## 5.23.0 — 2026-12-01

**The API no longer answers a browser on your site** (`SKILL.md`, rules). API 5.86, webservices
5.29. It used to send back any `Origin` in `Access-Control-Allow-Origin`; it now names only the
Streamlike back-office, so a call from a page of yours fails in the browser. The rule that the API
never runs in a browser was already there, nothing changes for an integration that keeps it. The
webservices and `/play` answer `Access-Control-Allow-Origin: *`, a fixed value, and stay readable
from any site; their XML answers now carry `charset=UTF-8`. Not in production yet when this entry
was written.

## 5.22.0 — 2026-11-23

**Synthetic-voice dubbing produces an audio description, and reads closed captions**
(`references/api.md`, Synthetic-voice dubbing, new subsection "Audio description"; Endpoint map).
API 5.84. The dubbing calls take two new tokens: a closed-captions file as source (`fr-cc`) and
an audio description as target (`fr-ad`), in the body and as `{lang}` of
`/medias/{media_id}/dubbings/{lang}…`.

- an audio description is launched with `{"source_lang": "fr-cc", "languages": ["fr-ad"],
  "speakers": {"fr-ad": {"1": {…}}}, "mix_track": "fr"}`: each cue of the captions file is said as
  written, with no translation, by one voice, over the audio track `mix_track` names, kept at
  100 %. The target stands alone in `languages` and in the language of the script; new refusal
  `400 INVALID_MIX_TRACK`,
- every dubbed track carries `kind` (`audio` or `description`), and an audio description carries
  `mix_track`; `fr` and `fr-ad` coexist on a media,
- `GET /medias/{media_id}/dubbing/context`: `subtitles` lists the `-cc` files, every entry
  carries `captions`, a `-cc` entry carries `speech_overlaps` (the descriptions that would be said
  over speech), and each entry of `media.audio_tracks` carries `description`,
- a closed-captions file is a source for an ordinary dubbing too; its translation is written as
  ordinary subtitles of the target language,
- once the audio description is published, its captions file may be replaced or deleted: the
  track stays.

Code that dubs has nothing to change. Code that lists `subtitles` of the context as dubbing
sources now meets the `-cc` entries, and code that reads the dubbed tracks may meet a `lang` of
five characters.

**Tokens: the AI requests of the StreamApps are read like any other consumption**
(`references/api.md`, Tokens). API 5.84. A company pays the requests its StreamApps send to an AI
with the tokens that pay its transcriptions and its dubbings: no option to carry, the balance is
the only bar. Nothing in the API launches such a request; three reading calls say what they cost:

- `GET /companies/tokens/usage`: every period carries `ai` beside `stt` and `tts`, `0` without
  any request,
- `GET /companies/tokens/acts`: one entry per request, `kind` and `service` `ai`, no media; every
  entry carries `app` and `nature`, `null` on anything but an AI request,
- `GET /companies/tokens/movements`: `service` takes the value `ai`, on the entries and as a
  filter; the `reference` of such an entry starts with `ai:` and its `subject` carries `app` and
  `nature` on top of its four keys.

**Tokens: the ledger answers one entry per act** (`references/api.md`, Tokens). API 5.84.
`GET /companies/tokens/movements` no longer answers one line per movement: the estimate reserved
when an act is launched and what closed it are one entry, whose `tokens` is their sum (reserved
at 79, settled at 3: one entry of −3). This changes what existing code reads:

- `type` is `credit`, `consumption`, `pending` or `released`; `reservation`, `settlement` and
  `release` are gone, as values and as a `type` filter (`400 INVALID_TYPE`),
- `tokens` is the real cost of a `consumption`, the estimate of a `pending` act, `0` on a
  `released` one; code that added up the lines of a `reference` reads the entry instead,
- `created_at` is the launch of the act; the entries are sorted on the last time they were
  written about, and `balance_after`, `from` and `to` bear on that moment,
- `total_count` and the pages count entries.

`GET /companies/tokens/balance` answers every company, whatever its options, and `low` is true
only when the balance is under `threshold` **and** the company already had tokens (at least one
movement): a company that never had any reads `balance` 0 and `low` false, where it read `low`
true. Same for `tokens` in `GET /medias/{media_id}/dubbing/context`. Code that showed "running
low" on `low` keeps working; code that read `low` false as "can launch" must read `enough` of the
estimate instead.

**Multi-track audio, automatic transcription and synthetic-voice dubbing take no company option**
(`references/api.md`, Synthetic-voice dubbing). API 5.84. Every company has the three; a
transcription and a dubbing are held to the token balance alone. `400 INVALID_COMPANY_OPTIONS` is
no longer answered by the audio track calls (`/medias/{media_id}/audio-tracks…`,
`POST /medias/{media_id}/video/replace`), by `POST /medias/{media_ids}/actions/speechtotext`, nor
by the dubbing calls, with one exception: a launch that asks for a speaker's own voice
(`preserve_original`) from a company without the voice option. `manageable` and `promotable` of
`GET /medias/{media_id}/audio-tracks` no longer depend on an option, and `gladia_enabled` of a
live is accepted from every company (`OPTION_SPEECHTOTEXT_REQUIRED` is gone). Code that handled
these refusals keeps working, it simply stops meeting them.

**A source is an audio or a video file, and the file is read when it is sent**
(`references/api.md`, uploads). Until now only the extension was checked. A `media_file` or a
`media_ftp_filename` that is neither an audio nor a video file — an image, a PDF, anything with no
audio and no video stream, whatever its name — is refused with `400 INVALID_FORM` and
`INVALID_SOURCE_ENCODE_MEDIA_TYPE`, and no media is created. An audio file and a video without an
audio track pass as before. A `media_url` is not read when sent: such a file still fails at
encoding, and when `source[encode][speech_to_text]` was asked with it the transcription is turned
off once downloaded, with no token debited and a notification to the user who sent it. A file
dropped in the FTP watchfolder is read too, and goes to `4_ProcessedError`. Hibernations are not
concerned. `INVALID_SPEECHTOTEXT_DURATION` is no longer answered.

**A source cut short is refused, and a failed encoding can say why** (`references/api.md`,
uploads). API 5.84. An MP4 or MOV whose data stops before the end its header announces (more than
2 s or 5 % missing, or more than 30 s) is refused: a `media_file` or a `media_ftp_filename` answers
`400 INVALID_SOURCE_TRUNCATED` with `readable_duration` and `announced_duration` in `data`
(seconds), and no media is created; a `media_url` fails once downloaded, with
`source.encoding_error` `{"code": "SOURCE_TRUNCATED", "readable_duration", "announced_duration"}`
on the media and `error=SOURCE_TRUNCATED` beside `res=ko` on the callbacks. Any failed download of
a `media_url` or an FTP file now calls the callbacks with `res=ko`, where it called nothing.

**A media can be offered in several languages, its name and description translated in each**
(`references/api.md`, Media in several languages). API 5.84. `language` stays the main language;
`languages` (always present, main language first) and `translations` (`{"en": {"name",
"description"}}`, absent without any) come beside it on media and hibernated media, and are
written whole on their `POST`/`PATCH`. A live read on `/lives` carries neither and keeps `language` alone. Four batch actions add or remove a language:
`POST /medias/{media_ids}/actions/resource/languages/add|remove` and their `/hibernation` twins.
`language_id` and the `language` field of `filter` read "offered in", and `GET /medias/languages`
lists every listed language. `media_multilingual` in `/companies/preferences` is a back-office
display switch only.

**Webservices: languages offered and translated texts** (`references/webservices.md`,
`references/feeds.md`). Webservices 5.28. `metadata.language_ids` lists every language of a
media, the main one first. `lng` of `playlist`, `rss` and `podcast` keeps the media offered in
the language, not only those whose main language it is, and returns their translated name and
description; `not_languages[]` drops a media listing any of them; `languages` lists every
language offered. `media` takes `lng` to translate the texts, never to filter.

**Player: `lng` picks the language of the title and description** (`references/player-embed.md`).
`lng=en` shows the English title and description of a media translated in English — title bar,
Infos block, page `<title>`, `og:` and `twitter:` tags; without a translation in it, the main
texts. Without `lng`, the language of the starting audio track is tried, then the main texts.

**A video without any audio track ends its transcription `done`, `jobs.outcome` `no_speech`**
(`references/api.md`, The transcription dictionary). It put the pipeline in `error` before; it now ends like a media
whose audio carries no speech, without a track and without tokens spent.

Minor because surface is added: a key of `usage`, two keys of `acts`, a value of `service` and of
`kind`, the `languages` and `translations` of a media, four batch actions, `lng` on `/ws/media` and
in the player. Code that checks `service` or `kind` against a closed list has a value to add.
Not in production yet when this entry was written.

## 5.21.0 — 2026-11-17

**One transcription can set the company dictionary aside, whole or word by word**
(`references/api.md`, The transcription dictionary). API 5.83.

- `speech_to_text[company_dictionary]`, a boolean, `true` when left out: `false` transcribes with
  the words of the request alone, on `POST /medias/{media_ids}/actions/speechtotext` and at upload,
- `speech_to_text[company_dictionary_excluded][]`: words of the company dictionary left out of this
  transcription, with their variants, compared without regard to case, 500 at most. The dictionary
  itself does not change,
- a value of the wrong type answers `INVALID_SPEECHTOTEXT_COMPANY_DICTIONARY` or
  `INVALID_SPEECHTOTEXT_COMPANY_DICTIONARY_EXCLUDED`. Without them, the whole dictionary applies,
  as before.

## 5.20.0 — 2026-11-16

**The transcription dictionary rewrites misspellings, and a live takes its own words**
(`references/api.md`, The transcription dictionary). API 5.82.

- an entry of the dictionary, or of the words of a media, takes an optional `variants` list: the
  misspellings rewritten to the word wherever they appear in the transcript. 20 at most per word,
  2 to 100 characters each. A variant serves one word only: the company dictionary refuses a
  contradiction with `INVALID_SPEECHTOTEXT_WORD_VARIANTS`, the words of a media set it aside,
- `POST /companies/preferences/speechtotext-words` takes `variants` with its `value`, and adds
  them to a word the dictionary already carries: a correction is taught without rewriting the
  list,
- the company dictionary holds 500 words at most: a write that takes it above answers
  `INVALID_SPEECHTOTEXT_WORDS_LIMIT`, on the whole-list write as on the add call. A longer
  dictionary stays readable and can be saved again as long as it does not grow,
- **an entry is written whole**: one sent without `pronunciations`, `intensity` or `variants` is
  stored without them. Code that reads the list and posts it back must carry every key it read,
- the section now describes `pronunciations` and `intensity` (API 5.76), which it left out,
- `live.gladia_words` on `POST /lives` and `PATCH /lives/{media_id}`: the words of one live, told
  to its real-time subtitles, as a list of `{"value": "…"}` entries, 200 at most
  (`INVALID_LIVE_GLADIA_WORDS`). `live.gladia_custom_vocabulary` gives the live the values of the
  company dictionary.

Minor because surface is added: a key on the dictionary entries, a parameter, a field of the live,
and a refusal to handle on the dictionary writes.
Not in production yet when this entry was written.

**Tokens: what a movement was for, and the usage report act by act** (`references/api.md`,
Tokens, Reading what was spent; Endpoint map). API 5.82:

- every line of `GET /companies/tokens/movements` carries `subject`,
  `{kind, media_id, media_name, languages}`: the transcription, the dubbing or the live the line
  belongs to, its media and the languages it writes; `null` on a credit. `reference` named the
  act, `subject` says which media it ran on,
- new `GET /companies/tokens/acts` (`COMPANY_PREF` or `ANALYTICS_REPORTING`): one entry per act
  and per credit over a window, paged, whose `tokens` add up to the figures of
  `GET /companies/tokens/usage` over the same window.

Minor because surface is added: an endpoint, and a field on the movements. Not in production yet
when this entry was written.

## 5.19.0 — 2026-11-16

**Tokens: what is debited, where a launch is refused, how to ask first** (`references/api.md`, new
Tokens section after Synthetic-voice dubbing, Audio tracks and video replacement, Synthetic-voice
dubbing, Endpoint map; `cookbook/server-ingest.md`, Follow the encoding). API 5.81. The automatic
transcription, the synthetic-voice dubbing and the subtitles of a live draw on the tokens of the
company, and no launch is accepted on a balance that does not cover its estimate:
`400 TOKENS_EXHAUSTED`, with `balance`, `needed` and `threshold`. What 5.81 changes:

- a live to be subtitled is held to its estimate — its window, plus the overrun when
  `live.allow_overrun` is set, once per subtitle language — on `POST /lives` and
  `PATCH /lives/{media_id}`, where only an empty balance refused it. `overrun=1` on
  `GET /companies/tokens/estimate` gives that estimate beforehand. A live saved on a sufficient
  balance is not started if the balance was spent in the meantime,
- `POST /jobs/{job_id}/restart` on a transcription job debits it again and can answer
  `TOKENS_EXHAUSTED`: a retry loop on failed jobs must not include that answer,
- `POST /medias/{media_ids}/actions/speechtotext` for several media launches the ones the balance
  covers and lists the others under `400 INVALID_GLOBAL_ACTION`,
- a dubbing launch that lost the balance to another one leaves its tracks `failed` with
  `error: "TOKENS_EXHAUSTED"`,
- in `GET /companies/tokens/movements` a `credit` line can be negative, and `credits` of
  `GET /companies/tokens/usage` is net of those corrections. `usage` opens to
  `ANALYTICS_REPORTING` and answers `400 WINDOW_TOO_WIDE` past 366 days or 600 months.

Minor because surface is added: a parameter, and refusals to handle on calls that had none. Not in
production yet when this entry was written.

## 5.18.1 — 2026-11-16

**`related` ranks on its keywords again, then on the playlists** (`references/webservices.md`,
`related`). Webservices 5.27. The results were served in id order whatever `relation_weight` said; they are ranked
on the keywords shared again, and among the media sharing as many, those found in more of the
source media's playlists come first. Patch: the order you were promised, nothing to change on
your side. Not in production yet when this entry was written.

## 5.18.0 — 2026-11-06

**The platform mode, on every answer** (`references/api.md`, Maintenance windows; `cookbook/server-ingest.md`,
Housekeeping). Every API answer carries `X-Sl-Platform-Mode`: `open`, `quiet` or `frozen`;
`X-Sl-Bo-Online` stays beside it. In `quiet` every call answers, and what you launch (encoding,
dubbing, voice cloning, transcription) is held and starts by itself once the platform is `open`
again, while scheduling or starting a live answers `409 PLATFORM_QUIET`; `frozen` is the
maintenance window as before, reads open and writes `401 API_OFFLINE`. A job that ends during a
`frozen` window is recorded once it closes, your `callbacks` URL with it. Minor because a status
and a header are added. Not in production yet when this entry was written.

## 5.17.0 — 2026-11-04

**Largest size of every uploaded file** (`references/api.md`, Uploading files). API 5.78:
`x-max-size`, in bytes, on every file field of the OpenAPI description, the fields that take their
file in a sub-field (`srt[file]`, `attachment[file]`, `track[file]`, `video[file]`, chapter
`pictures`) included; one byte more answers `400` with the field's code. The media source keeps the
company's own ceiling. Not in production yet when this entry was written.

**Media life cycle rules** (`references/api.md`, new section after Media expiration alert). API
5.78: `media_lifecycle_rules` on `GET`/`POST`/`PATCH /companies/preferences`, up to 20 rules
`{state, event, delay, unit, action}` that take media offline, online, to the archive or delete
them once an event is old enough. The list is replaced as a whole on every write that names it;
nothing acts without the expiration alert address and delay, which carry the notice; a notice
that could not be mailed is not recorded and is tried again the next day; `COMPANY_PREF`, the role
of the endpoint, is enough to write every rule, a delete rule included. Not in
production yet when this entry was written.

**The HLS address of a live carries a secret** (`references/playback.md`, Live and Streamout).
API 5.78: `live.playback_url` of `GET /lives/{media_id}` gives the whole manifest address,
`https://<cdn host>/<stream_name>/<secret>/master.m3u8`; the address built from the stream name
alone answers `404` once the release is live, so a VLC or vMix setup made that way must take the
new one. `POST /lives/{media_id}/regenerate-playback-url` draws a new secret and kills the
previous address at once. Not in production yet when this entry was written.

**Live sessions: the latest ones, or all of them** (`references/analytics.md`, new section). API
5.78: `max_result` (1 to 9999) on `GET`/`POST /analytics/live/streams/{from}/{to}` keeps only the
most recent sessions of the period, counted across all the live media and still grouped by media;
any other value answers `400 INVALID_FORM` with `INVALID_MAXRESULT`. Without it the report returns
every session of the period, the CSV included, where it used to stop silently at 9999, and the
sessions of a media come oldest first. Minor because it is surface added. Not in production yet
when this entry was written.

**Dividing transfer by watch time or impressions** (`references/analytics.md`, new section). The
bytes served for recorded media reach `/analytics/transfer` up to about 18 hours late, while watch
time and impressions are current to within the hour: end the period of every report at the same
bound, 18 hours before now or earlier, and on a past day at midnight UTC. The section gives the
average bitrate formula, `(vod + live) × 8 / viewed_duration`, and recalls what the playback ratio
counts.

## 5.16.0 — 2026-11-03

**Production caught up.** Release 6.2.1 of the platform, deployed on 3 November 2026, serves what the
previous versions described ahead of it: API 5.68 to 5.75 (multi-criteria `filter` and `GET
/medias/filterfields`, `media_ids` and the `POST` form of the analytics reports, impressions and
the playback ratio, viewers, sobriety, company users, streamouts and secured media) and the
player commands `subtitles`, `audio`, `interactions` and `chapters`. The last "not in production
yet" caveat is gone from `references/player-embed.md`.

**Pipelines holding one job type** (`references/api.md`, new section). `GET
/pipelines?job_type=TYPE` keeps the pipelines with at least one job of that type, ANDed with the
other filters. A misspelled type answers `200` with an empty list, not an error.

**Media expiration alert** (`references/api.md`, new section). `media_expiration_alert_email` and
`media_expiration_alert_days` (1 to 365) on `/companies/preferences` turn on a daily mail listing
the online media whose visibility ends that many days later. They are set together and emptied
together; when the alert is off, both keys are absent from `GET /companies/preferences`.

## 5.15.0 — 2026-10-28

**A streamout holds no secured media** (`references/api.md`, new "Streamouts and secured media").
API 5.75: a media with a security of its own (IP or referrer attached to the media, token,
password, token generation) is refused in a streamout's schedule, `400` with
`INVALID_CONFIG_ITEMS_ITEM__MEDIA_SECURED` or `INVALID_CONFIG_ITEMS_ITEMS_ITEM__MEDIA_SECURED`
inside a playlist item, and a media secured after being scheduled stops the broadcast (`404` on
the player page, as for an offline streamout). The company's global IP or referrer rules do not
apply inside a streamout: a media protected only by them is accepted and seen by every viewer of
the streamout. `GET /streamouts` and `GET /streamouts/{streamout_id}` gain a `broadcast` object
(`blocked`, `secured_media_ids`, `company_global_security`) that says whether the streamout is
broadcast and why not. Minor because it is surface added: the bundle never said a secured media
could be scheduled, and the error codes already existed. Not in production yet when this entry
was written.

## 5.14.0 — 2026-10-27

**Impressions are counted for VOD only** (`references/analytics.md`, "Counting an impression from
your own player"). API 5.74: the Streamlike player no longer sends `i.k` for a live nor on a
streamout page, which both start on their own; a player of your own should do the same, and the
`str` parameter of `i.k` is gone from the table. Minor because a player that sent impressions for
lives or streamouts is written differently. Not in production yet when this entry was written.

**A selection of media in one analytics call** (`references/analytics.md`, new "A selection of
media in one call"). API 5.74: `media_ids` on `/analytics/playback` and its `players`,
`referers`, `location/*`, `client/*` and `top/*` reports, on `transfer`, `viewership` and
`live/streams` restricts the report to up to 10,000 media and sums them server side, so a
dashboard no longer loops over `media_id`. One unknown or foreign id refuses the whole request
(`400 INVALID_MEDIAIDS`); combined with `playlist_ids`, `tag_ids` or `keyword_ids` only the media
matching both are kept. A list too long for a URL goes in a JSON `POST` body to the same URL,
which reads only and stays open during maintenance; past 1,000 repeated parameters a query string
answers `400 TOO_MANY_PARAMETERS`. API 5.74 also opens the three label filters on
`viewership`, and makes `live/streams` apply them where it used to ignore them. Minor because it
is surface added.

**A table in one call** (`references/analytics.md`, new "A table in one call", endpoint table).
API 5.74: `GET /analytics/medias` gives every row every figure over the period, 0 included,
`playbacks` and the transit kinds among them, and sorts on them (they come first; beyond 10,000
media, `400 TOO_MANY_MEDIAS_TO_SORT`). The new `GET /analytics/viewers` gives one row per
`user_token`, sorted with `sorts[]` and paged with `range`; a playback without a user token
belongs to no row. `/analytics/viewership` adds `media_count`, and `/analytics/tokenstats`
takes `media_ids` and the label filters it used to refuse. With `media_id`, it also gives
`completed_viewer_count` and `completion_distribution`, so counting who finished a media no longer
means downloading `userstats` whole. The weighting of the allowance is applied by the platform:
`billable_duration` and `billable_duration_archived` per media on `/analytics/medias`,
`billable_duration` and a `repartition` by type and state on `/analytics/company/stats`, and
`billable_duration` on every day of `/analytics/catalogs`. The new `/analytics/sobriety` gives the
average streamed bitrate and its A–E score with its scale (also per media on
`/analytics/medias`), and `/analytics/transfer` takes `breakdown=normalized` for buckets that add
up without double counting. Referrers count the plays without one under `__unknown__`, the timed
reports take `period=quarter`, the engagement reports give `available_since`, and the `filter`
expression of `/medias` takes `played` (`references/api.md`). The new `/analytics/company/users`
gives the back-office accounts (counters, creations by day, how long ago each last signed in) and
the catalogue by creator, in place of listing `/users` and every media.

## 5.13.0 — 2026-10-26

**Past days of impressions keep their totals, not their detail** (`references/analytics.md`,
"Impressions and the playback ratio", a fourth thing to build in). API 5.73: every night the
impressions of the previous UTC day are folded into one count per company and media. Totals per
day, company and media are unchanged; filtered on `user_token` or `streamout_id`, a folded day
reads no impression, and with an hourly `period` its impressions sit at noon UTC. Minor because a
per-viewer or per-streamout reading of impressions is written differently: for the current day
only. Not in production yet when this entry was written.

## 5.12.0 — 2026-10-22

**Impressions and the playback ratio** (`references/analytics.md`, "Counting a playback from your
own player", the new "Counting an impression from your own player" and "Impressions and the
playback ratio"). API 5.72: `GET /analytics/impressions/{from}/{to}` answers, per bucket,
`{"impressions", "playbacks", "playback_ratio"}`, with a root `measured_from`, the day impressions
started being recorded. `playbacks` there only counts playbacks of a player, so it is not the
figure of `GET /analytics/playback`; `playback_ratio` is absent when a bucket has no impression. A
player of your own feeds it with the new `i.k` beacon, one call per media shown, and must send `u`
on `o.k`, now documented with `str`, or its playbacks are left out of the ratio. The aggregation
table counts the new report among those accepting `total` only. Minor because it is surface added:
nothing you wrote before reads differently. Not in production yet when this entry was written.

## 5.11.0 — 2026-10-21

**When a key was last used** (`references/api.md`, "Authentication" and the read-only fields of
"Restricting a key to a few roles"). API 5.70: `GET /me/keys`, `GET /me/keys/{id}` and the `200` of
`PATCH /me/keys/{id}` return a read-only `last_used_at`, the last time the key, or a session token
obtained with it, authenticated an API request or an FTP session, to the nearest five minutes. It is
absent while the key has not been used, it is refused with `UNKNOWN_FIELDS` when sent back, and the
response to a call shows the value from before that call. The rotation advice now says to read it
before deleting the old key.

## 5.10.0 — 2026-10-15

**Filtering media on several criteria** (`references/api.md`, "Listing, paging and shaping" and
the new "Filtering on several criteria"; `references/analytics.md`, endpoint table). API 5.68:
`filter` on `GET /medias` and `GET /analytics/medias/{from}/{to}` takes an expression
of comparisons joined by `and` / `or` with parentheses, which only narrows the list; `GET /lives`
refuses it with `400 FILTER_NOT_SUPPORTED`; `GET /medias/filterfields` lists the fields, their
operators and the endpoint giving their values. The page says
the two things that bite: negations keep the media that lack the field (`countries` aside), and
the parameter answers `503 FILTER_UNAVAILABLE` when the search index is down, where `search` comes
back `degraded` and wider. API 5.68 also makes `GET /lives` apply the inherited listing parameters
it used to ignore (`source.encoding_version` among them), which the "Which pipeline encoded a
media" section already promised. Minor because it is surface added.

**Pick the subtitles, the audio track, the interactions and the chapters from the page** (`references/player-embed.md`,
"Controlling the player from the page"). New `postMessage` commands: `["subtitles","fr"]` shows a
language — `fr-cc` for its closed captions — and `["subtitles",null]` hides them; `["audio","en"]`
switches the audio track of a multi-audio media — `en-ad` for its audio description;
`["interactions","fr"]` shows the interactions in a language, `["interactions",null]` hides them
and `["interactions",true]` brings them back; `["chapters",true]` and `["chapters",false]` open
and close the chapters panel, `["chapters","fr"]` opens it on a language. A language the media
does not carry changes nothing, and `subtitle=0`, `interaction=0` or `chapter=0` in the player URL
leave the matching command without effect.
On a live, `subtitle=0` now hides the subtitles menu too: the player used to bring it back there.
Send them after `sl-state` `ready`. They ship with a player release that is not in production yet.
Minor because it is surface added.

## 5.9.0 — 2026-10-15

**Everything the skill described ahead of production is now served there** (API 5.66, webservices
5.25, the current player). The "not in production yet" caveats are gone from `references/api.md`,
`references/webservices.md`, `references/analytics.md`, `references/player-embed.md` and
`references/playback.md`: archived media in the webservices, the per-language audience reports,
`referrer_detail=page`, the `live-*` states, the waveform. The runnable examples and the mobile
feed recipe page with `offset` instead of `page`.

**Synthetic-voice dubbing** (`references/api.md`, new section "Synthetic-voice dubbing"). The flow
from `GET /medias/{media_id}/dubbing/context` to `POST …/dubbings/{lang}/publish`, the line
corrections, the states, the credit counted in hours of media per language, and the refusals an
integration must expect (`INVALID_COMPANY_OPTIONS`, `INVALID_MEDIA_MONO_AUDIO`,
`DUBBING_CREDIT_EXHAUSTED`, `NOTHING_TO_PUBLISH`).

**Audio tracks: `flatten`, and what blocks a write right now** (`references/api.md`, "Audio tracks
and video replacement"). `POST /medias/{media_id}/audio-tracks/flatten` brings a multi-track media
back to one languageless audio, and destroys every declared track doing so. `GET
/medias/{media_id}/audio-tracks` answers `flattenable`, `blocked_by` and `blocked`: whether a write
may run now, and every action the media refuses with its reason.

**Audio versions of a video** (`references/api.md`, same section). `POST
/medias/{media_ids}/actions/audio/generate` makes one audio media per language track of a video,
idempotent, without carrying the video's access rights over.

**`format[]` on `/ws/playlist`** (`references/webservices.md`, parameter table;
`cookbook/mobile-feed-app.md`). `portrait`, `square`, `landscape`, read from the ratio: a reels-style
feed keeps vertical videos with `format[]=portrait`.

**FTP: a file written to in the last minute is still uploading** (`references/api.md`, "Uploading
files"). `GET /ftp/files` leaves it out and `media_ftp_filename` refuses it; wait a minute after
the upload ends.

**The multi-track example is a current-pipeline media** (`examples.md`). `4402e821e35336c5`
replaces `de342d715dbb4ce9`, which the platform no longer reports as multi-track.

**JS SDK 3.10.0** (`references/js-sdk.md`, `examples.md`, `cookbook/webtv.md`). The pinned version
moves up, and the transcript section says that the words file is now an object `{source, language,
words}`, older files a bare list: `generateWords` reads both from 3.9.0, your own code must too.

Minor: surface added, nothing an existing integration relies on changes meaning.

## 5.8.0 — 2026-10-12

**Paging is by `offset`, `page` is deprecated** (`references/webservices.md`, "Paging and sorting —
read this before writing a loop" and the `playlist` parameter table; `references/feeds.md`;
`examples.md`, "Walk a playlist"; `cookbook/mobile-feed-app.md`).
Webservices 5.25: `offset` on `playlist`, `playlists`, `related` and `rss`, the rank of the first
item returned, counted from 0. `page` was always that same offset under a misleading name — which
is what made assistants write `page=2` for the second page — and keeps working, deprecated; sent
together, `offset` wins. 5.25 is not in production yet, and an unknown parameter is ignored there
rather than refused, so the runnable examples still send `page` and the pages say when to switch.
Minor because it is surface added: an integration sending `page` is unaffected.

**Front ends read the webservices, the API is for writes and protected data** (`SKILL.md`, "Pick
the door before writing code"; the opening of `references/webservices.md` and `references/api.md`).
The rule was there in one line; it now says why and where the line falls. A page view or an app
screen reads `/ws/*`, cached on your side; the API is kept for writes, administration, analytics
and what a visitor must not reach, such as playback tokens. A backend that proxies API reads to its
pages makes the same mistake one hop further, and is now named as such. Minor, because an
integration built on API reads for its catalog pages would be written differently.

## 5.7.1 — 2026-10-11

**A restricted key passes its limits on** (`references/api.md`, "Restricting a key to a few
roles" and the session token paragraph). A session token asked for with a restricted key carries
the same list and ends no later than the key; a key created by a restricted key without `roles`
takes its list; no key it writes ends after it; an `ftp` key needs `FTP_ACCESS` in its list; and
`PATCH /me` refuses it a new password or two-factor phone number with `403`. Patch, because nothing
you would have written changes: a restricted key was never meant to buy a wider one.
A session token also dies with the key that asked for it: `DELETE /me/keys/{id}` revokes the
session tokens the key opened, renewals included.

## 5.7.0 — 2026-10-09

**Where the plays come from, by your own label** (`references/analytics.md`, the new "Knowing where
the plays come from: `utm_source`", and the parameter table of `references/player-embed.md`). Browsers
cut the referrer down to the origin of the embedding page; `utm_source=<label>` on the player URL
reaches the statistics whole. The player sends it as `us` in the `o.k` beacon (documented for a
player of your own), and the referrer statistics group those plays under `utm_source=<label>`
instead of the origin. The player release is not in production yet; the page says so. Minor
because it is surface added: an embed without `utm_source` counts as before.

**Referrers grouped by page** (same section of `references/analytics.md`): `referrer_detail=page`
on `/analytics/playback/referers` drops query strings and fragments, folds Streamlike's own pages
under `__streamlike__` and the plays carrying a `utm_source` under `utm_source=<label>`. The
default, `referrer_detail=full`, answers as before.

## 5.6.0 — 2026-10-07

**A live tells the host page where it stands** (`references/player-embed.md`, "Controlling the
player from the page"). With `events=1`, `sl-state` gains four values on a live: `live-pending`
(not started yet — repeated at every reload of the waiting room, so a state rather than an event),
`live-waiting` (the segments stopped and the player holds on the cover; no `pause` is sent),
`live-resumed` (the segments are back, followed by `play` when playback restarts on its own; if
playback has not restarted 20 seconds later, `live-waiting` comes again, so the last state
received is the one that holds) and `live-ended` (the live is over, sent once, never followed by
`pause` nor `ended`). The waiting room posts only when the page sits inside an iframe. The page
now also lists `ready`, shows that every message is a JSON string ending with the media id, and
documents the `live_wait` parameter that paces the waiting room (15 seconds, 0 for none). `ended` keeps its meaning: the end of a recorded
media, the one to chain on. The player release is not in production yet; the page says so. Minor
because it is surface added: a page that ignores unknown states loses nothing it had.

## 5.5.0 — 2026-10-04

**The audience of a multi-track media, per audio language** (`references/analytics.md`, "Counting a
playback from your own player", "Reporting engagement from your own player" and the new "One media,
per audio language"). API 5.55: `GET /analytics/languages/{media_id}/playbacks/{from}/{to}`,
`…/listening/{from}/{to}` and `…/transfer/{from}/{to}` answer, for one recorded media, the plays,
the seconds listened and the bytes served per audio track, as `data.__all__.{date}.{language}`,
with the literal `__unknown__` gathering what predates the tracking or carries no language. The two
beacons gain an optional `l` — the track token heard — which is what feeds the first two reports
from a player of your own; a change of track ends the current `eng.k` segment. The version is not in
production yet; the page says so. Minor because it is surface added: an integration that sends no
`l` loses nothing it had.

## 5.4.0 — 2026-09-26

**Several subtitle languages in one call** (`references/api.md`, "Writes are asynchronous and
exclusive"; `cookbook/server-ingest.md`). API 5.45: `POST /medias/{media_ids}/actions/speechtotext`
takes `speech_to_text[languages][]`, a list of target languages, alongside
`automatic_translation: true` — one subtitle set per language, produced one after the other in the
order given, twenty at most. A media still runs one speech-to-text at a time, so nothing goes
faster; what disappears is the loop that polled the pipeline to post the next language when the
previous one ended. A translation posted while a queue runs now joins it instead of being refused,
and `GET /medias/{media_id}?fields[]=availability` reports one `SPEECH_TO_TEXT` operation per
language with `step: "queued"` on those still waiting. The page also states what was already true
and unwritten: a second transcription on a busy media answers `400
INVALID_MEDIA_SPEECHTOTEXT_RUNNING`. Minor because an integration that looped over its languages
can now say them all at once.

## 5.3.0 — 2026-09-24

**An archived media can reach the webservices** (`references/api.md`, "Archived media in the
webservices"; `references/webservices.md`, "Reading a response — the rules that hold everywhere"
and the `media` field list). API 5.41: the `media_archived_in_ws` company preference
(`GET`/`POST`/`PATCH /companies/preferences`, off by default) includes archived media in the
`media`, `playlist`, `related` and `rss` webservices instead of hiding them, `status` then reading
`archived` (webservices 5.23 honors it). Off by default, nothing changes for an existing
integration. Neither version is in production yet — the pages say so and name what to check.
Minor because it is surface added, not a rule that changes meaning.

## 5.2.0 — 2026-09-23

**The transfer report says from which day its breakdown by mode is complete**
(`references/analytics.md`, "Four figures that are not what they look like"). API 5.40: every JSON
answer of `GET /analytics/transfer/{from}/{to}` carries a `modes_complete_from` field. In a bucket
older than that day, part of the bytes served for recorded media sits under `other` instead of
`vod`, so a figure built on the `vod` and `live` modes alone — an average bitrate, a volume per
playback — reads too low, by a share that varies from one day to the next. Bucket totals are right
at every date. Minor because an integration that computed such a figure now has a field telling it
which periods that computation holds for.

## 5.1.0 — 2026-09-21

**A media without speech ends its transcription `done`, and `jobs.outcome` says `no_speech`**
(`references/api.md`, "The transcription dictionary"). API 5.38: when the engine finds no speech in
the audio, the `speechtotext` job produces no track and the pipeline no longer ends in `error`;
the job carries `outcome: "no_speech"` on `GET /pipelines` and `GET /pipelines/{pipeline_id}`,
`null` otherwise and on every other job type. Minor because an integration that watched the
pipeline state to detect such a media now has a field to read instead.

## 5.0.0 — 2026-09-21

**`autostart=1` starts with sound when the browser allows it** (`references/player-embed.md`,
"Choosing parameters that matter"). The player tries a sounded start first and falls back to a
muted one only when the browser refuses — no prior interaction with your site, a low engagement
score. Until now every autostart was muted by the platform, whatever the browser would have
allowed and whatever `muted` said. `autostart=1&muted=1` keeps its meaning — a silent start,
guaranteed — and is still the right pair for a feed, a screen wall or a preview. Major because an
embed that relies on `autostart=1` alone for a silent start now has to say `muted=1`.

## 4.6.0 — 2026-09-16

**The player sizes its controls to the screen, and a skin sets the base** (`references/player-embed.md`,
"Sizing on phones and small players"). Every size of the chrome — bar buttons, icons, text, the
central play button — derives from one base the player picks by tier: 12px, 15px on a touch screen
(45px buttons), 10px in a player under 300px wide or 230px high; under 480px wide the volume slider,
the time readout and picture-in-picture leave the bar. A skin overrides the base through the
`--sl-ui-scale` custom property on `.slplayer`, which wins whatever the stylesheet order, on both
engines; per-breakpoint `@media` rules on the same property keep tiers of your own. Nothing changes
for an embed that sets nothing.

## 4.5.0 — 2026-09-16

**Custom fields can be typed, and sorted on** (API 5.34, webservices 5.21). The names your company
uses are declared in one catalogue, `GET /medias/customfields`, and each entry now carries two
options that govern the custom fields of your media and of your playlists alike.

`type` checks what may be written under a name — `number`, `boolean` (`true`, `false`, `1`, `0`),
`json`, or nothing, which keeps taking any text as before. A value that does not match answers
`400 INVALID_FORM` with `INVALID_CUSTOM_VALUE` on a media, `INVALID_CUSTOM_FIELDS_VALUE` on a
playlist. **Whatever the type, the value is still stored and served as a string**: do not expect a
number to come back as a JSON number. And values written before the type was declared are never
re-checked, so a read-modify-write of a whole media can fail on a field you never touched — send
only what you mean to change.

`sortable` opens a field to sorting, under the prefix the resource spells its values with:
`sorts[]=customs.campaign|desc` on `GET /medias`, `sorts[]=custom_fields.rank|asc` on
`GET /organization/playlists`, `orderby=customs.campaign` on the `playlist`, `podcast` and `rss`
webservices, `orderby=custom_fields.rank` on `playlists`. A field typed as a number is ordered as a
number — 9 before 10, where its text would have put 10 first — and anything else as text; what does
not carry the field comes last, whichever direction you ask for. A field left unsortable, or never
declared, is refused as any unknown sort field is: `400 INVALID_SORTS` on the API, `404` on the
webservices.

One rule belongs to the webservices alone: **only the public values take part in the order.** They
serve the public custom fields and those alone, so ordering on a private value would hand it to you
a request at a time; a field whose values are private therefore sorts nothing there and answers the
same list whichever `sortorder` you ask for. The API, read by someone who may read the value
itself, orders on private values like any other.

Neither option is set from an integration: whoever administers your account sets them in the back
office, or through `POST /medias/customfields`, which replaces the whole catalogue on every write.

## 4.4.0 — 2026-09-15

**Every container the encoder reads is now an accepted source** (API 5.33). `.m4a`, `.flac`,
`.aac`, `.ogg`, `.opus`, `.aiff`, `.wma` on the audio side, `.flv`, `.mts`, `.m2ts`, `.mxf`,
`.ogv`, `.dv` and more on the video side used to answer `400 INVALID_FORM` on
`source[encode][media_file]`, `source[encode][media_url]` and the FTP watchfolder. The extension
still decides the media type. An integration that converted to mp4 or mp3 before uploading can
stop doing so. `references/api.md`, « Uploading files ».

## 4.3.2 — 2026-09-14

**Batch actions state their ids ceiling** (API 5.32). Nothing changed in what
`POST /medias/{media_ids}/actions/…` and the hibernation actions accept; the reference now says
what always held: the ids travel in the request line, the front caps it at 8 kB, so a call stays
under 400 ids and a larger batch is split into several calls. Past the cap the answer is the
front's `414`, not an API error. If your integration tags or unpublishes thousands of media in
one call, it has been failing silently on the biggest ones — page the ids.

## 4.3.1 — 2026-09-09

**Renumbering only. No endpoint, field, parameter or rule changed.** Everything the Streamlike
v6 cycle added to the two public surfaces was released as one version each, rather than as the
long run of intermediate versions this bundle used to cite: **API 5.30** and **webservices
5.20**, both dated 11 September 2026. The intermediate numbers — API 5.31 to 5.57, webservices
5.21 to 5.26 — never reached a server and are gone from the published changelogs.

Every version reference in this bundle now points at 5.30 or 5.20. If you wrote a version check
against one of the old numbers, it will never match: compare against 5.30 for the API and 5.20
for the webservices. The entries below keep their own dates and their own wording, so the
history of this bundle still reads in order; only the platform version each one names has moved.

## 4.3.0 — 2026-09-07

**An API key can be restricted to a few roles** (API 5.30). Until now every key held every right
of the user who created it — the key written into an integration that only lists a catalogue could
also delete it. A key of type `api` may now carry its own list of roles: `roles[]` on
`POST /me/keys` and `PATCH /me/keys/{id}`, role names without the `ROLE_` prefix, validated
against what the caller holds (`INVALID_ROLES` otherwise), replaced whole on every write. Two
read-only fields join every key response, `restricted` and `roles`; `roles` is absent on a key
without a list *and* on an empty list, so read `restricted` first. `GET /me` called with a
restricted key answers the effective roles of the key — the intersection of its list and what the
account holds at that moment — which is the call to make to know what a key can do. Existing keys
are untouched and answer `restricted: false`; `ftp` keys do not take the field. In the back
office, the same list is the "Key rights" block of an `api` key.

The security advice moves with it: **give each integration its own key, restricted to the roles it
needs, with an expiration** — `MEDIA_COMPANY_VIEW` for a catalogue feed. A dedicated user account
is now the second answer, for when the grantable roles are not narrow enough. `SKILL.md`,
`references/api.md`, `references/security.md` and the mobile feed recipe said the opposite, and
were rewritten; the recipe gains the two calls that create such a key and read back what it can do.

## 4.2.0 — 2026-09-06

**`inline_throttling` no longer requires the Theo engine.** The reference said so for years; both
engines have honoured it since the 2026 player rewrite, and in Safari for macOS
`hlsjs` is even the only one that can. If you forced `player=theo` to get a bitrate cap, drop
that: it was never needed on the current player, and on Safari for macOS it is now overridden.

**The `player` parameter documents where it is ignored.** Three capability rules win over it: a
live always plays on `theo` (a streamout whose schedule holds a live too), `background_audio=1`
always plays on `hlsjs`, and a quality-capped media always plays on `hlsjs` in Safari for macOS.
Without the parameter, Safari gets `theo` and other browsers follow the player settings, `hlsjs`
by default. Nothing changed in the platform here; the rules were simply undocumented.

**The `words` file of a subtitle track now follows the subtitles.** It used to be written once
by the automatic transcription and to vanish at the first correction of the track; it is now
rebuilt at every write of the track, and every track has one — closed captions and imported
files included. Its shape changes from a bare list to an object saying where the timings come
from (`source`: `asr`, `aligned` or `estimated`, at the file level and on each word) and carrying
the punctuation mark of each word (`mark`). Readers should accept both shapes for a while: a media
nobody touched since still serves the old list. `references/webservices.md` describes the object.

## 4.1.0 — 2026-09-04

**A streamout owned by another company can no longer be edited or deleted** (API 5.30). A token
holding `STREAMOUT_ALL` used to read *and* write every company's streamouts; the second barrier
the media have always had was simply missing from the controller. `POST`, `PATCH` and `DELETE`
on `/streamouts/{streamout_id}` now answer `404` when the streamout is not yours, the same way
the equivalent call on a media always has. Reading is untouched, and so is `POST /streamouts`: a
streamout is born in its creator's company and no field exposes the company. If you built a tool
that edits streamouts across companies on an `_ALL` token, it stops working with this release;
nothing else does.

**Streamout payloads gain `company.id` and `company.name`.** They are what lets a client tell the
streamouts it may write from the ones it may only read, before it sends the write. Media have
carried the same pair all along. Both role descriptions were also fixed in the published spec:
`STREAMOUT_ALL` and `MEDIA_ALL` promised "edit/view all", and neither has ever granted the edit
outside its own company.

`references/api.md` states the rule where the status codes are explained.

## 4.0.0 — 2026-09-04

**Breaking: `data.catalog.{date}.duration_total` in `GET /analytics/company/billable` is no longer
seconds** (API 5.30). It is now hours of weighted catalogue, rounded to two decimals — the unit
`catalog_limit` has always used, so the two finally compare without conversion. Before this, the
response carried the consumption in seconds beside the allowance in weighted hours, and any code
that compared them was silently wrong. Nothing was renamed, so the break is invisible until the
numbers are read: a chart of it drops by three orders of magnitude without raising anything.

The eleven raw durations in the same entry stay in seconds — they are the terms the weighting is
computed from, which is why `duration_total` is deliberately neither their sum nor in their unit.
`GET /analytics/catalogs/{from}/{to}` is untouched: its own `duration_total` is still seconds, so
that key now means one thing in one report and another in the other. `references/analytics.md` has
the arithmetic, the weighting, and the comparison written out.

**`aggregation=subtotal` is not offered by every analytics report, and the skill never said so.**
Fifteen reports take an `aggregation` parameter; all fifteen accept `total`, but only four accept
`subtotal` — `playback`, `storage`, `transfer` and `greenhousegas`. The other eleven answer `400`
`INVALID_AGGREGATION`. Only the main `playback` report takes it, not the narrower playback
breakdowns beside it, which is the easy mistake. This was wrong in the skill before API 5.30, and
not because of it: 5.30 is what made it checkable, by having each endpoint's published description
of `aggregation` name only the roll-ups it actually offers.

**`401` and `403` are now declared on every authenticated operation** (API 5.30) — 250 of 251, the
exception being `POST /authent/token/unique`. Runtime behaviour is unchanged; what changes is that a
client generated from the OpenAPI file now has branches for them, where one generated from an older
copy had none. The maintenance-window rule is unaffected: the `401` a `GET` declares is the
credentials one, and reads still answer during a window.

This release also carries the 3.1.1 corrections below, which were never published on their own.

## 3.1.1 — 2026-09-04

**A live without the DVR still rewinds about 100 seconds.** 3.0.0 said that the rewind window
"only exists when the live runs with the DVR enabled"; that overstated it. The player exposes
whatever the HLS playlist holds, and a live keeps about 100 seconds of segments behind the live
edge whatever its `dvr` value. The DVR extends that window to about 45 minutes; it does not
create it. `references/playback.md` and `references/player-embed.md` now give both figures.

The same pass corrects the `live_dvr` player parameter: it is accepted for compatibility, but
the current player does not read it. Nothing to change in an integration, hence the patch digit.

## 3.1.0 — 2026-09-01

**Reads now answer during a planned maintenance window** (API 5.30). Streamlike closes the
platform for announced maintenance; until this version every endpoint answered `401` with
`API_OFFLINE` for the length of the window, reads included. Reads stay open now, so an
application that only lists or displays a catalogue no longer stops when we do.

Writes are unchanged: `POST`, `PATCH` and `DELETE` still answer `401 API_OFFLINE` and write
nothing. `GET /tools/shorturl` answers to `GET` but mints the short link, so it closes with the
writes. The webservices (`/ws/*`) were never concerned and still are not.

Two rules worth putting in your code, both in `references/api.md`:

- **`API_OFFLINE` is the one `401` worth retrying**, and it is told apart on the message, never on
  the status. Any other `401` means the credentials are the problem, and retrying with the same key
  will never fix it,
- **a listing read during a window can be short, and nothing in the answer says so.** Reindexing
  runs during maintenance, so a collection may return fewer items than it holds, with a `200` and a
  consistent `total_count`. Never reconcile a local store against a listing read during a window:
  what stopped appearing has not been deleted.

`cookbook/server-ingest.md` says what an ingest pipeline should do with a window — hold the queue,
drain it once it closes — and `references/feeds.md` flags the short-url call. Nothing written
against 3.0.0 breaks: the platform only opens what was closed, so code that treats every `401` as
fatal still works, it is merely more cautious than it needs to be.

Corrected in passing, and unrelated to windows: the collection wrapper example showed
`"degraded": false`. The platform never sends that — the key appears **only when it is true**, so
testing for `false` tests for something you will never receive. `degraded` means the full-text
backend was unavailable and your `search` was not applied, so the answer comes back **wider** than
you asked, not shorter.

## 3.0.0 — 2026-09-01

**A live is now created with the DVR off** (API 5.30). `POST /lives` used to store
`live[dvr]=true` when the field was omitted, while its description already said the default was
`false`. The behaviour now matches the words: omit the field and the live runs without a rewind
window.

If your integration creates lives and your viewers pause and rewind them, **send
`live[dvr]=true` at creation** — or set it afterwards with `PATCH /lives/{media_id}`, while the
live is not running. An integration that already sends the field, whichever value, is
unaffected. Existing lives keep the value they have stored, and `live.dvr`, returned on every
live response, tells you where each one stands.

The `live_dvr` player parameter is not a substitute: it shows or hides the DVR controls, but the
rewind window only exists when the live runs with the DVR enabled. `references/playback.md` and
the parameter table in `references/player-embed.md` now say so. Relying on the old default was
relying on an accident rather than a contract, but it is a behaviour change on a public
endpoint, hence the major digit.

## 2.5.0 — 2026-08-31

Encoding complexity comes back to the API, and it now does something. Nothing written against
2.4.0 stops working: this release only widens what is accepted and removes an error you could
receive.

- **`source[complexity]` is accepted again on `POST /medias` and `PATCH /medias/{media_id}`** (API
  5.30). An integer from `1`, a slide deck or a screencast, to `5`, fast motion or fine grain, `3`
  by default. It tells the encoder how hard the picture is to compress and moves the bitrate it
  aims for. It had been dropped from the forms while the encoder of the day ignored the value;
  that encoder reads it now. Out of range answers `400 INVALID_FORM` with
  `INVALID_SOURCE_COMPLEXITY`. The field never stopped being *returned* as `source.complexity`,
- **`POST /medias/{media_ids}/actions/complexity` accepts every video media again**, whichever
  pipeline published it. A media that answered `400 INVALID_GLOBAL_ACTION` with
  `INVALID_MEDIA_ENCODING_V2` now answers `200`, and **no endpoint returns that error code any
  more**. If you special-cased it, the branch is dead code — it was never part of this
  specification, so nothing changed shape,
- **Setting the complexity still encodes nothing**, on the field as on the bulk action: the value
  is stored and applies to the *next* encoding of that media. Nothing is re-queued behind your
  back and the files being served do not change. This was already true and stays true; it is
  written down now because the setting having an effect makes the question worth asking,
- **Bitrates reported for media on the current pipeline are measured, not nominal.** They used to
  come from a table keyed on resolution; they are now what the encode actually spent. A simple
  screencast can report a small fraction of what a comparable media reported before — same
  picture, truer number. Nothing to change unless you compare bitrates across media encoded
  before and after.

## 2.4.0 — 2026-08-26

Three behaviours this bundle described as permanent were defects, and they are fixed (webservices
5.20). A fourth correction is ours alone: a paragraph that told you not to cache something you can
cache. **Nothing written against 2.3.0 stops working** — the first three widen or repair what was
there — with one exception, spelled out below, which only reaches readers who ignored our own
advice.

- **`/ws/vote` accepts `value=0`.** The parameter has always been documented as an integer from 0,
  the worst, to 5, the best, and `0` was rejected anyway. It is stored like any other grade now.
  Outside `0..5` the answer is still `res: false` with a `200`. `references/webservices.md`,
  `references/analytics.md` and `cookbook/mobile-feed-app.md` said "1 to 5, not 0 to 5"; they no
  longer do,
- **`/ws/playlist?query=…&f=xml` returns a document that parses.** Search excerpts came out as
  elements named `<0>` and `<1>`, which are not legal element names, and that broke **the whole
  document**, not the highlight block alone. Each excerpt now sits in a `<value>`, and a matched
  subtitle keeps its `timecode` and its `text` together inside one `<value>`. You no longer have to
  fall back to JSON when you search,
- **`/ws/manifest?f=xml` changes shape, and this is the one item that may need work on your side.**
  A section such as `idevicev1` was a flat run of children: `globalbitrate` three times, `width`
  twice, entries not all carrying the same fields, so nothing paired a `url` with its bitrate
  except counting positions. Each rendition is now its own `<value>`. **If you were counting, your
  path gains one step**: `idevicev1/value[2]/url` where you had `idevicev1/url[2]`. JSON, the
  default, is untouched. The release stays minor because 2.3.0 told you not to read this service in
  XML at all, and this fix is what makes XML usable for it,
- **the `/ws/qr` image URL is stable, and you can cache it.** The description of `media_id` claimed
  that each call minted a new short link, so two codes drawn for the same media would not lead to
  the same place. That was never true: an existing short link is reused, and the same media at the
  same level and size gives back the same image. The `src` is served over `https` now, where a
  fresh code used to come back in `http` and be blocked as mixed content in a secure page. Nothing
  changed in the reuse itself — only the sentence that described it.

**Everything above that changes behaviour ships with webservices 5.20, which is not deployed
everywhere yet** — the short-link reuse is the exception, it has always worked that way. The
reference pages
name the version each behaviour belongs to, and `examples.md` presents the XML search as a call
whose answer depends on the server you point it at.

Two sentences written in 2.2.0 have also stopped being true, and both told you to do more work than
you have to. **`encoding_version` is a filter now**, on both surfaces: `GET /medias?source.encoding_version=2`
in the API (5.30, and the same parameter on `GET /lives` and `GET /analytics/medias/{from}/{to}`),
`/ws/playlist?encoding_version=2` on the webservice side (5.20). `references/api.md` said the
listing "cannot be restricted on it" and `references/webservices.md` said it was "a parameter
nowhere"; both now describe the parameter. Sorting a catalog by pipeline client side is no longer
the only way. A media that publishes nothing is returned by neither value, so asking for `1` and
`2` and adding them up gives you fewer media than the unfiltered listing.

## 2.3.0 — 2026-08-26

Both public surfaces now describe what they **return**, not only what you send (API 5.30,
webservices 5.20). No behaviour changed anywhere; what changed is what you can know before you
write the code. This release carries over the part of it that makes an integration different.

The rule that runs through everything, now stated once in `SKILL.md` and in full in
`references/webservices.md`: **an empty value is an absent key.** Neither surface sends `null` or
`0` to mean "nothing here" — the key is gone, and a container the sweep leaves empty goes with it.
`false`, `0` and `""` are values and survive. The recipes were guarding covers and result lists
badly and now do it properly; `examples.md` shows the rule on a real demo media.

Analytics reports have four habits that break ordinary JSON code, all new in
`references/analytics.md`:

- **an empty report is the array `[]`**, so `response.data[companyId]` throws rather than returning
  nothing,
- **the keys are the values** — you iterate over company ids, dates and country codes rather than
  looking field names up,
- **a gap is a missing key, never a `0`**, so the series have holes: lay down your own calendar
  before plotting one,
- **`aggregation` changes the shape**, replacing the company level with `__all__` and removing a
  level on several reports. The same reading code cannot serve both modes.

Three figures that were being misread, and one content type:

- **`data.transfer` of `/analytics/company/billable` is a running total**: summing the weeks counts
  the same bytes many times over. Catalog and storage figures are snapshots, not amounts added,
- **the ratios of `/analytics/userstats/…` are fractions, not percentages** — `0.0377` is 3.77
  percent, even in the CSV column headed `percentage`,
- **a CSV answer is `application/vnd.ms-excel`**, never `text/csv`.

Four API responses that are not the shape you expect, now in `references/api.md`:

- **`GET /medias/{media_id}/sourceinfo` answers in two shapes** — wrapped once encoded, bare
  before. Test for `info` first,
- **`POST /medias/{media_id}/export/ftp` sends its nulls**, where `GET /pipelines/{pipeline_id}`
  omits the keys. Code shared between the two must test the value, not the key,
- **the `Content-Type` of a downloaded attachment lies**: anything outside a short list of
  extensions is served as `video/mpeg`. Use the name in `Content-Disposition`,
- **`GET /medias/{media_id}/audio-tracks` does send nulls**, unlike the rest of the API.

On the webservice side, `references/webservices.md` gains the response rules and the traps that go
with them: **your public custom fields are merged flat into `metadata.global` after the standard
ones**, so one named `duration` replaces the duration of the media; `nowplaying` counts distinct
viewers over a **fixed two-minute window**; `resume` never omits its value, answers `0` for three
different situations, reads back **the furthest second of the last session** rather than where
playback stopped, and looks back one month only; `vote` takes **1 to 5, not 0 to 5**, and refuses
quietly with a `200`; `related` never returns a live nor an unencoded media; `playlists` types
`view_position` as a **string**; a missing `html5_sources` on every media means the account hides
file URLs, not that the encoding failed. **Two calls must not be made in XML**: `playlist` with a
`query` produces a document that does not parse, and `manifest` loses the grouping of its lists.

`references/feeds.md` finally says what the feeds actually emit: **`enclosure/@length` carries a
duration in seconds**, where RSS expects a size in bytes, and its `url` is a page rather than a
file; the mRSS `<description>` has an `<img>` tag prepended to it; `videositemap` answers
`<error>No profile exists</error>` with an **HTTP 200** when the account has no WebTV profile, which
is how empty sitemaps get published; `podcast` guards on a category (404) and on a description and
link (400); the `qr` `src` comes back as `http://` and is blocked as mixed content until you rewrite
it.

## 2.2.0 — 2026-08-25

A media now says which encoder produced the files it publishes, on both public surfaces (API 5.30,
webservices 5.20):

- **`source.encoding_version`** in the API, **`metadata.global.encoding_version`** on the
  webservice side — in every media payload, so `media`, `playlist` and `related` all carry it. Same
  name, same integer, same meaning: `2` for the current encoding pipeline, `1` for the legacy
  encoder. It describes what is served today, not what was asked for,
- **read the warning before you compare it.** The field is *absent* — not `0`, not `null` — when the
  media publishes nothing at all: never encoded, a live, a first encoding still running. A test
  written as `if (encoding_version == 2) { … } else { … }` therefore files every unplayable media
  under "legacy", which is not what it is. `references/api.md` and `references/webservices.md` both
  spell it out,
- what it replaces: `GET /medias/{media_id}/audio-tracks` and its `encoding_v2` flag, one call per
  media. A whole catalog now sorts itself in a single listing call. It is **read only**, and it is
  a **parameter nowhere**: neither surface can filter a listing on it, so read it off the media
  you already asked for and sort them yourself,
- `is_multiple_audio` is unchanged on both sides — it has been there since the multitrack release
  and this version adds nothing to it.

Catching up on API 5.30, released without a skill update:

- **`waveform_cover_count`** on `GET /companies/preferences`: how many audio media of the account
  carry a cover generated from the waveform, hence get redrawn in the background the next time
  `waveform_color` changes. Absent when the count is zero, read only, and served on that endpoint
  alone: `references/api.md`,
- corrected, in the same breath: an audio media carrying a cover **you** uploaded shows that cover
  rather than the waveform skin, unless the media's `waveform` field says otherwise. This skill said
  the skin was on whenever a peaks file existed, which was too broad —
  `references/player-embed.md`.

Still described ahead of production: check the published OpenAPI description before relying on any
of these fields.

## 2.1.0 — 2026-08-25

Audio media gain a waveform skin in the player, and the data behind it is public:

- the player displays an interactive waveform on audio media that carry a peaks file — click or
  drag seeks, the cover comes back with `waveform=0`. Two new player parameters, `waveform` and
  `waveform_color`, and two CSS custom properties control it: `references/player-embed.md`,
- the peaks sidecar (`peaks/peaks.json`, one `{track}.json` per audio track) is plain public JSON
  an integration can render on its own; format and URLs in `references/playback.md`,
- API 5.30 exposes the controls: the `waveform` media field, `peaks.files.index` in media
  responses, and the `waveform` / `waveform_color` company preferences: `references/api.md`.

Described ahead of production, like the audio-track endpoints before it: check the published
OpenAPI description before relying on the API fields.

## 2.0.0 — 2026-08-23

**`forceplaylist` changes meaning on the `playlist` webservice** (webservices 5.20). It read
its numeric values inverted — `0` turned the filter on, `1` turned it off. They now mean what
they say: `1` and `true` keep only the media filed in at least one playlist, `0` and `false`
do not filter.

Sending `true` or `false` changes nothing for you. Sending `0` or `1` **changes your result**:
if you had settled on a value by trial and error, it now does the opposite. The parameter is
rarely used and the old behaviour was a defect rather than a contract, but it is a behaviour
change on a public endpoint, hence the major digit.

## 1.2.0 — 2026-08-23

- **`forceplaylist` was described wrongly.** It does not keep the playlist order over the
  requested sorting; it keeps only the media filed in at least one playlist. And its legacy
  numeric values are inverted — `0` turns the filter on, `1` turns it off. Send `true` or
  `false`. If you set `forceplaylist=1` expecting an ordering, you were getting neither.
- Every parameter of every webservice now carries a description in the published description
  (webservices 5.20). Two behaviours that were written nowhere are now stated: on `rss`, a
  `playlist_id` always wins over `query`; and `page` remains an offset in items, as this
  reference already said.

## 1.1.0 — 2026-08-23

- **Deleting a live is not open to customer accounts.** `DELETE /lives/{media_id}` requires a
  platform-scope role, and the bulk delete refuses a live too, with `MANDATORY_ROLE`. Stopping a
  live stays yours; removing it afterwards goes through Streamlike support. The endpoint always
  behaved this way and said nothing about it, which is what changed.
- Every parameter of every endpoint now carries a description and a type in the published
  descriptions, nested request-body fields included. Nothing moved in what the endpoints accept;
  `openapi_lookup.py` is simply worth reading now.

## 1.0.0 — 2026-08-23

First numbered release. The content had already been published; this is the point where it starts
being versioned, so an integrator can tell which state of the platform they are reading about.

- covers the three public surfaces: webservices, REST API, hosted player, plus the JS SDK,
  playback, security, analytics and feeds,
- carries the API surface as of API 5.30 and webservices 5.20 — the per-track audio endpoints and
  the `multiple_audio` playlist filter are described and flagged as not yet in production,
- adds a Gemini gem distribution alongside the Claude skill, built from the same files.
