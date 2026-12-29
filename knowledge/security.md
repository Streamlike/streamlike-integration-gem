# Security

Two things are protected, and they have nothing to do with each other: **who may play a media**,
and **who may call the platform on your behalf**.

## Protecting playback

Four mechanisms, combinable, all configured per media in the back office or through the API:

| Mechanism | What it restricts | Weakness |
| --- | --- | --- |
| **Referrer** | Playback only from listed domains | Only meaningful when the Streamlike player is used |
| **IP range** | Playback only from listed addresses | Rules out mobile networks, whose ranges rotate |
| **Password** | The player asks for it before playing | Shareable, like any password |
| **Token** | One device, one IP, one time window | Requires a backend to issue tokens |

Token protection may be combined with referrer or IP-group protection: enable it with dynamic token
generation, then pass the authorized ids in the player URL.

**Wrong passwords are limited**, per media and address, and per address whichever media it tries.
Over a limit, the password page answers `429` with `Retry-After` and shows "Too many attempts, please
try again later", and even the right password waits. The media itself never closes to its audience,
but viewers behind a shared address (a company network, a school) share the count, and a viewer who
gets in does not clear it: it expires by itself. If the service that counts is unavailable, the page
answers `503` with `Retry-After` and shows "Service temporarily unavailable, please try again later",
without looking at the password: a password-protected media cannot be opened for that time.

**The password goes through the player's own form.** `POST /password` answers `403` to a cross-site
call, before anything is counted and without looking at the password. The player's form in an
ordinary iframe on your site is accepted: it posts to the player's own domain. A form hosted outside
the player cannot submit the password, and neither can a player in an `<iframe sandbox>` without
`allow-same-origin`: add that token if you sandbox the player of a password-protected media.

**Reports are limited too.** Too many submissions of the player's report form (`report=1`) from one
address answer `429`, every submission counted whatever the media it names. So do too many reports
of one media, from one address or from all addresses together. Either way the viewer sees the
form's error message and nothing is sent.

Nothing here survives a viewer filming their screen. Referrer protection is nonetheless the
practical answer to bandwidth theft: without it, anyone can copy your embed code — or the direct
file URL if you built your own HTML5 player — and have the traffic billed to your account.

### Issuing a playback token

Server side, for a viewer you have just authenticated:

```bash
curl -X POST "https://api.streamlike.com/medias/MEDIA_ID/token" \
     -H 'X-Streamlike-Authorization: streamlikeAuth token="YOUR_KEY"' \
     -d "expire_at=2026-08-19T18:00:00Z" \
     -d "ip=VIEWER_IP" \
     -d "user_agent=VIEWER_USER_AGENT"
```

`201` returns the token with its `id`, `ip`, `user_agent`, `expire_at`. Hand that `id` to the
player:

```
https://cdn.streamlike.com/play?med_id=MEDIA_ID&sltoken=TOKEN_ID
```

Related player parameters: `sltoken_duration` (validity in seconds), `sltoken_ip_ids` and
`sltoken_referrer_ids` (comma-separated ids of the authorized IP groups or referrers).

Issue the token **per playback request**, from your backend, after your own authorization check.
Never ship an API key to the client so it can mint its own.

### Detecting a restricted media before showing a broken player

`/ws/media` and `/ws/playlist` return, in `metadata.global`:

| Flag | Meaning |
| --- | --- |
| `is_tokenized` | Needs a valid `sltoken` |
| `has_password` | The player will prompt |
| `is_secured` | Restricted by IP or referrer |

A useful rule, the one the JS SDK's playlist player applies:

- tokenized without password → a plain player URL cannot play it. Hide it, or show its cover with a
  message,
- tokenized with password → embed it normally, the player prompts,
- secured by IP or referrer → embed it normally: whether it plays depends on the viewer, not on
  you. Only show a notice if playback actually fails.

To know for sure, probe the player URL with a `HEAD` request: `/play` answers `404` when access
does not pass, and allows cross-origin reads. Treat only that `404` as a failure — a network
error, a CORS rejection or a `5xx` is inconclusive, and hiding a media on an inconclusive probe
removes content that would have played.

### Where a referrer-protected media can be embedded

A media with a referrer rule, its own or a global rule of your company, can only be framed by the
hosts of the rule. The player page says so in its `Content-Security-Policy` (`frame-ancestors`),
and the viewer's browser enforces it.

**The browser checks every ancestor, not only the parent.** Your page on `www.example.com`, listed
in the rule, plays. The same page shown inside an iframe of `portal.example.net` does not, until
`portal.example.net` is in the rule too. Think of intranets and LMS that wrap your site in a frame.

- `example.com` in a rule also covers `www.example.com`, and the other way round. Any other host,
  `app.example.com` or `example.co.uk` for instance, is matched exactly and needs its own entry
  for each variant; a wildcard such as `*.example.com` matches nothing,
- `http` and `https` both pass, on any port,
- `sltoken_referrer_ids` plays no part here: only the rules of the media count,
- a media without a referrer rule can be framed from anywhere, and so can a streamout page. So can
  the waiting screen of a live, which holds no player.

The refusal happens in the browser: `/play` still answers `200`, so the `HEAD` probe above does not
see it. The browser console gives the reason. Test a nested embed from the real page.

### What the player pages send

The pages a viewer opens carry a `Content-Security-Policy` and
`Referrer-Policy: strict-origin-when-cross-origin`. For an integration, this means:

- a page runs its own scripts and what they load, nothing else. If a Google Tag Manager container
  is attached to the player, `gtm.js` loads, but the inline code of a custom HTML tag has to carry
  the page's nonce,
- `http://` sub-resources are upgraded to `https://`,
- the policy does not restrict network destinations: the firewall list below is unchanged,
- other sites receive the origin of the player page as referrer, never its URL, so a `sltoken` in
  that URL stays out of their logs.

## Protecting the platform side

**Webservices.** Calls are checked against a list of authorized server IPs, configured in the back
office under Security → Webservices security. A wildcard (`*`) disables the check for the services
that allow it — convenient, and a standing invitation to bandwidth theft. `vote` cannot be
wildcarded at all, and `manifest` requires whitelisting.

**`company_id` is a secret.** It addresses your entire catalog through the webservices. Keep it
server side; a front end should call your backend, which calls the webservices.

**API keys** act as the user who created them. Store them like database passwords, never in a
mobile bundle or front-end bundle, and rotate through `/me/keys`. Then narrow the blast radius of
a leak, in this order:

- **give each integration its own key, restricted to the roles it needs, with an expiration.** A
  key of type `api` can carry a list of roles narrower than its user (API 5.30): `MEDIA_COMPANY_VIEW`
  for a catalogue feed, `MEDIA_COMPANY_EDIT` and `MEDIA_PUBLISHER` for an ingest pipeline. A key
  that leaks then leaks a read, not the account, and revoking it stops one integration and nothing
  else. `knowledge/api.md` shows the call and how to check what a key can do,
- **a dedicated user account for integrations**, when the roles you can grant are not narrow
  enough — a key never exceeds its user, so a user with the right roles is what bounds them — and
  so that revoking a key never locks out a person.

Existing keys are untouched by 5.30: they still carry every right of their user, and answer
`restricted: false`. Re-create the ones written into integrations with a list, and delete the old
ones.

### User passwords

`POST /users`, `PATCH /users/{user_id}` and `PATCH /me` check every new password and answer `400
INVALID_FORM` with one of these in `data.errors`:

| Error | The password |
| --- | --- |
| `INVALID_PASSWORD` | is shorter than 12 characters, or than the company's `password_rule_min_size` |
| `INVALID_PASSWORD__COMPROMISED` | appears in a public list of breached passwords |
| `INVALID_PASSWORD__CONTEXT` | contains a word of its context: Streamlike, Mediatech, the name of the user's company or of a company above it, the user's login, first name, last name, or the local part of their email |

The context check ignores case, accents, punctuation and the usual substitutions (`@` for `a`,
`0` for `o`), and skips words shorter than 4 characters. A password already set keeps working:
only new ones are checked.

The password is kept and compared exactly as typed. Leading and trailing spaces are part of it,
at creation and at `POST /authent/token/unique` alike: send what the user typed, untrimmed, or a
password with a trailing space or newline will not sign in.

`password_rule_min_size` in `POST /companies/preferences` accepts 12 to 100; a smaller value
answers `400 INVALID_FORM` with `INVALID_PASSWORD_RULE_MIN_SIZE` and nothing is written. A
company that sets nothing reads 12.

## Domains and addresses to allow through a firewall

Corporate networks that block by default need these open, all over HTTPS:

| Purpose | Allow |
| --- | --- |
| Playback (VOD and live) | `*.streamlike.com`, `*.streamlive.cloud`, `*.theoplayer.com`, `storage.googleapis.com` |
| Back office and API | `bo.streamlike.com`, `api.streamlike.com` |
| CDN delivery | `cdn.streamlike.com` — served by Google's CDN, whose IP ranges change; follow Google's published `goog.json` list rather than pinning addresses |
| Websites | `www.streamlike.com`, `www.mediatech.fr`, `*.streamlike.tv` |

Ask your Streamlike contact for the current list before writing firewall rules: it is revised as
infrastructure moves.

The network check page, `https://cdn.streamlike.com/network-check`, tests the four purposes
from the viewer's own browser and prints the list to hand to IT. Send it to attendees before a
live event: a blocked `*.streamlive.cloud` leaves the viewer with the poster and no play button.

## File integrity

Every manifest carries SHA-256 signatures of the encoded files. Keeping the original signature
gives you a way to prove a file has not been altered since ingestion.
