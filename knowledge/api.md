# REST API

```
https://api.streamlike.com/
```

The write path and the administration path: create and edit media, upload files, manage
playlists, users, security, lives, streamouts, and read detailed analytics.

**Not the read path of a front end.** Every call is authenticated and rights-checked against the
account's full data, which makes it the right door for writes and for what must stay protected
(playback tokens, unpublished media, private fields) — and the wrong one for what a page view
needs. Catalog pages, media pages, search and feeds read the webservices
(`knowledge/webservices.md`), cached on your side, even when your backend renders them.

**Server side only.** An API key acts as the user who created it — with every right of that
account, or with the narrower list of roles it was restricted to (API 5.30, see *Restricting a key
to a few roles* below). HTTPS only — plain HTTP answers `404`. Requests and responses are JSON,
except file uploads (multipart).

## Authentication

Three ways in, in order of preference for an integration.

Every call goes over HTTPS. `http://api.streamlike.com` answers `403` ("HTTPS required") and
redirects nowhere: a client that followed a redirect would already have sent its key in clear.

**Permanent key (recommended).** Created in the back office — avatar menu → API/FTP keys, with an
optional expiry date and, on a key of type `api`, the "Key rights" block: every right ticked by
default, and a box greyed out when another ticked right already implies it. Or created through
`POST /me/keys`, below. The key is displayed once. It is bound to the user who created it, never
exceeds that user's rights, and dies with that account.

```http
GET /medias HTTP/1.1
Host: api.streamlike.com
Content-Type: application/json
X-Streamlike-Authorization: streamlikeAuth token="YOUR_KEY"
```

**Single-use token**, when credentials are supplied by a human rather than stored:

```bash
curl -X POST "https://api.streamlike.com/authent/token/unique" \
     -d "login=LOGIN" -d "password=PASSWORD"
```

Answers `200` with a token, `400 INVALID_LOGIN_PASSWORD`, or, after repeated failures, `429`; `503`
is possible too (see *Rate limits* below).

**A company that asks for a second factor: the password alone gives no token** (API 5.105 and
later). When the user's company has two-factor authentication turned on —
`authentication_two_factor_methods` not empty in `GET /companies/preferences` (before 5.105,
`authentication_two_factor` other than `none`) — the right login and password answer `403`, and
from API 5.106 the answer carries what the second step needs:

```json
{
  "message": "TWO_FACTOR_REQUIRED",
  "data": {
    "challenge": "9f2c…",
    "methods": ["totp", "email", "sms"],
    "recovery_code": true,
    "expires_in": 600
  }
}
```

| Field | Meaning |
| --- | --- |
| `challenge` | An opaque string that stands for the password just checked. Send it back as received, keep it in memory only. It gives one token |
| `methods` | The second factors this user can use, in the order to offer them: `totp` (the code of their authentication app), `email`, `sms`. Never empty |
| `recovery_code` | `true` when one of the user's recovery codes is accepted in place of a code |
| `expires_in` | Seconds the challenge is good for. Read it, do not hard-code it |

The `403` is not a failed attempt and says the password was right; a wrong password still answers
`400 INVALID_LOGIN_PASSWORD`. No code has been sent at this point. Then:

1. let the user pick a method when `methods` holds more than one,
2. for `email` or `sms`, ask for the code. Nothing to ask for `totp` nor for a recovery code,

   ```bash
   curl -X POST "https://api.streamlike.com/authent/two-factor/code" \
        -H "Content-Type: application/json" \
        -d '{"challenge":"CHALLENGE","method":"email"}'
   ```

   `204`: the six-digit code went to the address of the account, or to its verified phone number.
   Asking again sends a new code, and the former one stops working,
3. trade the challenge and what the user typed for the token. The password is not sent again.

   ```bash
   curl -X POST "https://api.streamlike.com/authent/two-factor/token" \
        -H "Content-Type: application/json" \
        -d '{"challenge":"CHALLENGE","code":"123456"}'
   ```

   `200` with the same object as `POST /authent/token/unique` answers. `code` is the code that was
   sent, the six digits of the authentication app, or a recovery code: one field for the three, sent
   as typed. A recovery code is used up, and the user is told by mail.

| Answer | On | What to do |
| --- | --- | --- |
| `400 INVALID_FORM` with `INVALID_TWO_FACTOR_CODE` | `…/token` | Wrong code. Let the user type again, on the same challenge |
| `400 INVALID_FORM` with `INVALID_TWO_FACTOR_CHALLENGE` | both | The challenge is unknown, expired, already used, opened through another caller, or no longer stands (the password changed, the user was disabled, the second factor was turned off). One answer for all: start again from `POST /authent/token/unique` |
| `400 INVALID_FORM` with `MANDATORY_CHALLENGE`, `MANDATORY_METHOD`, `MANDATORY_CODE` or `INVALID_METHOD` | both | A field is missing, or `method` is neither `email` nor `sms` |
| `400 METHOD_NOT_OFFERED` | `…/code` | `method` is not one of `data.methods`. A bare code, no `data` |
| `429 TOO_MANY_CODES` | both | Too many wrong codes, or too many codes sent, for this user. Until `Retry-After` has elapsed even the right code is refused, and a code sent before is void: after the wait, ask for a new one. The challenge itself stands until it expires. Two codes sent at once on one challenge are verified one after the other: the call that has to wait gets this answer with a `Retry-After` of one second, its code neither read nor counted — send it again |
| `429 TOO_MANY_ATTEMPTS`, `429 TOO_MANY_REQUESTS`, `503 SERVICE_UNAVAILABLE` | both | As on `POST /authent/token/unique`: wait for `Retry-After` (see *Rate limits*) |
| `502 CODE_NOT_SENT` | `…/code` | The e-mail or the SMS could not leave. Offer another method, or try again |

The wrong codes and the sendings are counted per user, together with those of the sign-in to the
back-office: a user who used up their attempts there is refused here, and the other way round.

A client that reads only the status and the message of the `403` behaves as before 5.106: it stops
there. What runs unattended still calls with a permanent key, which asks for no second factor. A
company created from 5.105 on starts with the second factor by e-mail turned on — except a
Streamlike Eco company, whose users sign in through its identity provider — so an integration that
signs users in with their password must handle this `403`, not treat it as a generic refusal.

**Session token**, for an application already authenticated as a user: `POST
/authent/token/session` issues one, `DELETE /authent/token/session` revokes it. It lasts a day and
never exceeds the token that asked for it: called with a restricted key, it carries the same list
of roles and ends no later than the key. Deleting the key that asked for it revokes it at once,
renewals included.

A new password or a new two-factor phone number on the user closes their other sessions too (API
5.91): every session token of theirs is revoked — single-use tokens, day tokens, the
back-office's, and the ones minted from a permanent key — except the one that made the change and
the tokens it was minted from. Permanent keys keep working. A session token you minted from a key
can therefore answer `401 NO_SUCH_TOKEN` at any time: mint a new one from the key and retry the
call once. If the key itself answers `401`, stop.

Store keys the way you store database passwords: environment or secret manager, never in a repo, a
mobile bundle or front-end JavaScript. Rotate by creating a new key and deleting the old one
through `/me/keys` — and take the rotation as the moment to give each integration a key of its
own, restricted to the roles it uses, with an expiration. Before deleting the old key, read its
`last_used_at` (API 5.70 and later): once it stops moving, nothing calls with that key any more.
The same field finds the keys nobody uses, which are the ones to delete first.

### Restricting a key to a few roles

API 5.30 and later. A key of type `api` may carry its own list of roles, narrower than the account
that created it. Until then every key held every right of its user: the key written into an
integration that only lists a catalogue could also delete it.

`POST /me/keys` and `PATCH /me/keys/{id}` take `roles[]` — `roles`, a JSON array — of role names
**without** the `ROLE_` prefix: the names `GET /me` returns in `roles`. `MEDIA_VIEW` is accepted,
`ROLE_MEDIA_VIEW` is refused.

```bash
curl -X POST "https://api.streamlike.com/me/keys" \
     -H 'X-Streamlike-Authorization: streamlikeAuth token="YOUR_KEY"' \
     -H "Content-Type: application/json" \
     -d '{"type":"api","name":"catalogue feed","expiration":"2027-09-07T00:00:00Z",
          "roles":["MEDIA_COMPANY_VIEW"]}'
```

`201` returns the key, `token` included — shown once, like a key created in the back office — with
`"restricted": true` and `"roles": ["MEDIA_COMPANY_VIEW"]`. Then check what it can do, with the new
key itself:

```bash
curl -G "https://api.streamlike.com/me" \
     -H 'X-Streamlike-Authorization: streamlikeAuth token="THE_NEW_KEY"' \
     --data-urlencode "fields[]=roles"
```

```json
{"kind": "user", "roles": ["MEDIA_VIEW", "MEDIA_COMPANY_VIEW"]}
```

`GET /me` called with a restricted key answers **the effective roles of the key**, not those of the
account. It is the call to make when you want to know what a key can do, and it says more than the
list you sent: `MEDIA_COMPANY_VIEW` implies `MEDIA_VIEW`, so the key holds both. The rules, in the
order they bite:

- **the list is validated against the caller.** A role the caller does not hold, a name that does
  not exist, the `ROLE_` prefix, or anything that is not a list, answers `400 INVALID_FORM` with
  `INVALID_ROLES`. A caller authenticated with a restricted key can only grant roles that key has:
  a key cannot mint a wider one,
- **a restricted key passes its limits on.** A key it creates without `roles` takes its list, not
  every right of the account; a key it creates or edits never ends after it does (a later
  `expiration`, or none, is brought back to its own); an `ftp` key is refused with `400
  INVALID_TYPE` unless its list grants `FTP_ACCESS`. A restricted key cannot change the account's
  password, two-factor phone number, e-mail or login either, nor ask for the SMS that verifies a
  number: `PATCH /me`, `PATCH /users/{user_id}` on itself and `/me/phone_number/verification`
  answer `403`, even with the current password (see *Changing a password, a phone number or an
  e-mail* below),
- **the field exists on `api` keys only.** Sent on an `ftp` key, at creation or on edit, it answers
  `400 INVALID_FORM` with `UNKNOWN_FIELDS` — the same answer an older server gives, since it does
  not know the field,
- **omit the field at creation for a key that carries every right of the account, now and later.**
  That is what every key did before 5.30, and what an integration that does not send the field goes
  on getting — when the caller is itself an unrestricted key or a user session,
- **send the whole list on every write: what you omit is revoked.** A `PATCH` with `roles`
  replaces the list, it does not add to it. An empty list is accepted, and leaves a key that can
  call `GET /me` and nothing else,
- **a role that implies others grants them too**, and `USER` is always kept. The key's own `roles`
  field carries the list as you sent it; the implied roles show up in `GET /me`,
- **a restricted key never exceeds its user.** At every call its rights are the intersection of its
  list and the rights its user holds *at that moment*: a role the account loses, the key loses too,
  whatever its list says.

Every key response — `GET /me/keys`, `GET /me/keys/{id}`, the `201` of the creation and the `200`
of the edit — carries three **read-only** fields, all selectable with `fields[]`:

| Field | Meaning |
| --- | --- |
| `restricted` | `true` when the key carries its own list, `false` when it carries every right of its user |
| `roles` | That list. **Absent** both when the key has no list and when the list is empty — read `restricted` first |
| `last_used_at` | API 5.70 and later. The last time the key, or a session token obtained with it (renewals included), authenticated an API request or an FTP session, to the nearest five minutes. **Absent** while the key has not been used since 5.70 — a new key, or an old one nobody has called with since |

`last_used_at` is written as the key is used, not before: the response to a call made with a key
still shows the previous value, and the next call shows the new one.

`restricted` and `last_used_at` are not form fields: posting a read-back key with either answers
`400 INVALID_FORM` with `UNKNOWN_FIELDS`, so strip them before sending the object back, as with any
read-only field.

Existing keys are untouched: they carry every right of their user, as before, and answer
`restricted: false` with no `roles` field. Nothing changed for `ftp` keys. Check the published
description before relying on this: an older server refuses `roles` with `UNKNOWN_FIELDS`.

### Creating a user with its key

API 5.106 and later. A server that creates the accounts of its own users can get, in the same call,
the permanent key it will call the API with in their name: `POST /users` takes an optional
`api_key` object.

```bash
curl -X POST "https://api.streamlike.com/users" \
     -H 'X-Streamlike-Authorization: streamlikeAuth token="YOUR_KEY"' \
     -H "Content-Type: application/json" \
     -d '{"login":"jane.doe","password":"PASSWORD","email":"jane@example.org",
          "firstname":"Jane","lastname":"Doe","is_enabled":true,
          "company_id":"COMPANY_ID","group_ids":["GROUP_ID"],
          "api_key":{"name":"portal","roles":["MEDIA_VIEW"],"expiration":"2027-09-07T00:00:00Z"}}'
```

`api_key` takes the fields of `POST /me/keys` except `type` — the key is always an `api` one:
`name` (mandatory), `roles` (optional) and `expiration` (optional). The `201` is the user, plus
`api_key`: the key as `POST /me/keys` answers one, `token` included, whatever `fields[]` you ask
for.

- **`api_key.token` is shown in that answer only.** Neither `GET /users/{user_id}` nor
  `GET /me/keys` gives it again: store it before doing anything else,
- **`api_key` is not a field of the user.** Strip it before posting the object back:
  `PATCH /users/{user_id}` and `PATCH /me` answer `400 INVALID_FORM` with `UNKNOWN_FIELDS`. A key
  for an account that already exists is created by its user, through `POST /me/keys`,
- **the roles are capped twice**: a role of the list must be held by the new user through its
  groups, and by you. Any other answers `400 INVALID_FORM` with `INVALID_ROLES`. Without `roles`,
  the key carries every right of the user, now and later — unless the groups you gave the user
  hold rights you do not hold yourself: the key then comes back restricted to the roles you both
  hold. Read `api_key.restricted` and `api_key.roles` in the `201` rather than assume,
- **a restricted key passes its limits on here too**: the new key takes its list at most, and never
  ends after it does,
- **the company of the user must carry the `sl_api_access` option**: otherwise `400 INVALID_FORM`
  with `API_KEY_NOT_AVAILABLE`,
- **a key refused, and no user is created.** The key is validated as on `POST /me/keys`
  (`MANDATORY_NAME`, `INVALID_NAME`, `INVALID_EXPIRATION`, `INVALID_ROLES`; `UNKNOWN_FIELDS` if you
  send `type`; `INVALID_API_KEY` for anything but an object), and its errors come with those of the
  user,
- **left out or `null`, no key is created** and the answer is the user alone. A key created with a
  user that is not enabled answers `401` until the user is.

### Changing a password, a phone number or an e-mail

API 5.99 and later. A key alone no longer moves the credentials of an account: the call also
carries a password, in a write-only field `current_password`, sent in clear as typed.

| Call | Asks for `current_password` when it | Whose password |
| --- | --- | --- |
| `PATCH /me` | sets `password`, or changes `phone_number` (from API 5.105, removing the verified number also asks for a code of a current factor: see *Proving a current second factor*) | the account's own |
| `PATCH /users/{user_id}` | sets `password`, or changes `phone_number`, `email` or (API 5.104) `login` of the user edited | **the caller's**, the user the key belongs to — not the user edited |

```bash
curl -X PATCH "https://api.streamlike.com/users/USER_ID" \
     -H 'X-Streamlike-Authorization: streamlikeAuth token="YOUR_KEY"' \
     -H "Content-Type: application/json" \
     -d '{"email":"new.address@example.com","current_password":"PASSWORD_OF_THE_KEY_OWNER"}'
```

- **missing**: `400 INVALID_FORM` with `MANDATORY_CURRENT_PASSWORD`; **wrong**: `400 INVALID_FORM`
  with `INVALID_CURRENT_PASSWORD`. Nothing of the call is saved,
- **five wrong passwords in 15 minutes**, counted per user across both endpoints, and the next call
  that needs one answers `429` with `{"message": "TOO_MANY_CURRENT_PASSWORD_ATTEMPTS"}` and a
  `Retry-After` header in seconds — the right password included. A right one clears the count. Do
  not retry `INVALID_CURRENT_PASSWORD` in a loop: ask the human again,
- **the value already stored is not a change**, and the other fields (names, avatar, groups,
  `is_enabled`) ask for nothing; before 5.104, neither did `login`,
- **a user of a company that signs in through its SSO** has no password to give: such a change on
  `/users/{user_id}` answers `403`. `PATCH /me` was already closed to them,
- **a restricted key or an impersonated session** still gets `403` on `PATCH /me` for a password or
  a phone number, whatever `current_password` says, and (API 5.104) on `PATCH /users/{user_id}` on
  its own user for any of the four values.

**An integration that creates and runs the accounts of its clients** has no password to send for
them. Ask Streamlike for the role `USER_CREDENTIALS_MANAGE` on the account your integration uses,
then call with a key restricted to a role list that names it — `roles` on `POST /me/keys`, with
`USER_EDIT` and nothing your provisioning does not need:

```bash
curl -X POST "https://api.streamlike.com/me/keys" \
     -H 'X-Streamlike-Authorization: streamlikeAuth token="YOUR_KEY"' \
     -H "Content-Type: application/json" \
     -d '{"type":"api","name":"Provisioning","roles":["USER_VIEW","USER_EDIT","USER_CREDENTIALS_MANAGE"]}'
```

- that key sets `password`, `phone_number`, `email` and `login` on `PATCH /users/{user_id}` **without
  `current_password`**, for the users of the subsidiaries of its company — the client companies the
  integration created or runs — whether or not they sign in through an SSO,
- **the users of the integration's own company still need the password**, and so does a key that
  carries every right of its user (no `roles`), a back-office session, or `PATCH /me`,
- each such change is written to the action journal of the client's company, under the name of the
  account the key belongs to,
- the role is implied by no other: a key gets it only by naming it, and only if its account holds it.

Without that role, an integration that writes the e-mail, password, phone number or login of an account
needs the password of the account its key belongs to, kept with the same care as the key. A server
older than 5.99 answers `400 INVALID_FORM` with `UNKNOWN_FIELDS` to `current_password`: check the
published version before sending it.

**A new phone number of your own is verified by SMS first** (API 5.104). On `PATCH /me`, and on
`PATCH /users/{user_id}` when the user is yourself, a new `phone_number` (not `null`) also needs
proof that you hold it:

1. `POST /me/phone_number/verification` with `phone_number` (E.164, `+33612345678`, a mobile line)
   sends a six-digit code by SMS and answers `204`. The code is short-lived; a new request replaces
   it,
2. `POST /me/phone_number/verification/confirm` with `phone_number` and `code` answers `204`: that
   number is verified, for one change, for as long as a code lives,
3. `PATCH /me` with `phone_number` and `current_password` sets it.

- without the proof, or with a proof for another number or already used: `400 INVALID_FORM` with
  `PHONE_NUMBER_NOT_VERIFIED`. The proof is looked at only once `current_password` is right, so
  fix the password error first,
- removing the number (`null`), sending the one already stored, or setting the number of
  **another** user takes no SMS,
- the verification endpoints answer `400 INVALID_FORM` with `INVALID_PHONENUMBER` (missing or
  invalid, or not a mobile line: a landline, a premium-rate number) or, on the confirmation,
  `INVALID_CODE` (wrong or expired, or sent to another number); `503 SMS_UNAVAILABLE` when the SMS
  could not be sent; `403` to a restricted key, an impersonated session or a user of a company
  that signs in through its SSO,
- they are bounded, with `429 TOO_MANY_ATTEMPTS` and `Retry-After` in seconds: the SMS per user,
  together with the two-factor codes of the sign-in, and per number whoever asks; the codes tried
  per user, the right one included (past the limit the pending code is dropped: ask for a new
  SMS). No limit is published as a figure (see *Rate limits*). Wait for `Retry-After`; never loop
  on these. When the service that counts is unavailable, both answer `503 SERVICE_UNAVAILABLE` with
  `Retry-After`, and no SMS goes, no code is looked at.

Code written for 5.99 that sends a new number with the right `current_password` alone gets
`PHONE_NUMBER_NOT_VERIFIED` from 5.104 on: the person who holds the phone has to type the code.

**Two-factor codes are texted only to a verified number** (API 5.105). A `phone_number` written
through `POST /users` or `PATCH /users/{user_id}` by an administrator is stored, but until its holder
verifies it the user receives the codes by e-mail; a number already on an account before 5.105 keeps
receiving them. The holder verifies a number already on the account with the same two calls, with
their own key: the right code makes it the verified one, no `PATCH /me` needed. `GET /me` carries
`phone_number_verified_at`, the date the number was proven, absent while it is not (and for a number
trusted because it predates 5.105). It is read-only: strip it before posting the object back to
`PATCH /me`, which answers `400 INVALID_FORM` with `UNKNOWN_FIELDS`.

### The second factors a company allows

API 5.105 and later. `GET`, `PATCH` and `POST /companies/preferences` carry
`authentication_two_factor_methods`, a list of any of `totp` (an authentication app), `email` and
`sms`. The API answers it in that order, and leaves it out when no second factor is asked; an empty
list turns the second factor off. At sign-in, to the back-office or through
`POST /authent/token/unique` (see *Authentication*), the user chooses among the allowed
factors they can use: the app once set up, the SMS on a verified number only; a user left with none
gets the code by e-mail.

- **`authentication_two_factor` remains, as the former form of the list** (`none`, `email`, `sms`,
  `email_sms`). Written, it replaces the whole list, `totp` included: `none` turns every second factor
  off. Sent with the list, the list wins, so posting back an object you read keeps working,
- **read, `authentication_two_factor` is absent when the list holds `totp`**, which it cannot
  express. Do not take its absence for "no second factor": read `authentication_two_factor_methods`,
  and on a server older than 5.105, which does not send the list, fall back to the former key,
- **an authentication app is set up and turned off in the back-office only**, by the user on their
  My account screen. `POST /me/totp/setup`, `/verify` and `/disable` serve that screen and answer
  `403` to any API key, restricted or not: an integration cannot enrol or remove a user's app,
- **`GET /me` carries `totp_enabled_at`**, absent while the user has no app. Read-only: strip it
  before posting the object back to `PATCH /me`,
- **the app comes with ten recovery codes** (API 5.105), each good once in place of a code of the
  app, handed over and drawn again on the same My account screen (`POST /me/totp/verify`,
  `POST /me/totp/recovery-codes`, `403` to any API key). `GET /me` carries
  `recovery_codes_remaining`, `0` included, absent while the user has no app. Read-only: strip it
  before posting the object back to `PATCH /me`.

### Proving a current second factor

API 5.105 and later. In a company that asks for a second factor at sign-in, a password alone no
longer moves the SMS to another number: the call also carries `current_factor_code`, a write-only
code of a factor the user holds. A user with no app nor verified number still holds one: the e-mail
address of the account. Read `current_factor_methods` in `GET /me` first:

- **absent**: no code is asked. Only a company without a second factor asks for none,
- **present**: the factors the code may come from, among `totp` (the six digits the app shows),
  `recovery_code` (one of the app's recovery codes, used up), `sms` and `email`; `["email"]` for a
  user with no app nor verified number. For `sms` and `email`, ask for the code first:

```bash
curl -X POST "https://api.streamlike.com/me/factor-code" \
     -H 'X-Streamlike-Authorization: streamlikeAuth token="YOUR_KEY"' \
     -H "Content-Type: application/json" \
     -d '{"method":"email"}'
```

`POST /me/factor-code` sends the code to the verified number (`sms`) or to the account's address
(`email`) and answers `204`. A method that is not in `current_factor_methods` answers
`400 METHOD_NOT_OFFERED`; `429 TOO_MANY_CODES` with `Retry-After` (the sendings count with the
codes of the sign-in), `502 CODE_NOT_SENT`, `503 SERVICE_UNAVAILABLE` with `Retry-After`; `403` to a
restricted key, an impersonated session and the users of a company that signs in through its SSO.

Where the code is asked, when the company texts two-factor codes (`sms` in
`authentication_two_factor_methods`), whatever factors the user has:

| Call | Asks for `current_factor_code` when it |
| --- | --- |
| `POST /me/phone_number/verification/confirm` | proves a number other than the verified one; `current_password` is asked too |
| `PATCH /me` | removes the verified `phone_number` |
| `PATCH /users/{user_id}` on the key owner's own account | the same as `PATCH /me` for `phone_number`; and, whenever the company asks for a second factor, a new `email`, since the address receives codes |

- **to change a number**: `POST /me/phone_number/verification`, then
  `POST /me/phone_number/verification/confirm` with the SMS code, `current_password` and
  `current_factor_code`, then `PATCH /me` with the new number and `current_password` only: the
  verified number needs no code,
- **on the confirmation, the password and the factor code are checked once the SMS code is known right**;
  refused, the SMS code stays valid for another try,
- **missing**: `400 INVALID_FORM` with `MANDATORY_CURRENT_FACTOR_CODE`; **wrong**:
  `INVALID_CURRENT_FACTOR_CODE`. Wrong codes count against the attempts of the sign-in: past five,
  `429 TOO_MANY_CODES` with `Retry-After`. Ask the human again rather than retrying,
- **`current_factor_methods` is read-only**: strip it before posting the object back to `PATCH /me`,
  which answers `400 INVALID_FORM` with `UNKNOWN_FIELDS`. A server older than 5.105 answers the same
  to `current_factor_code`.

The back-office screens use the same code to set up an authentication app; those routes stay closed
to API keys.

### Resetting a lost second factor

API 5.105 and later. When a user has lost their phone or their app, an administrator of the company
resets their second factor:

```bash
curl -X POST "https://api.streamlike.com/users/USER_ID/two-factor/reset" \
     -H 'X-Streamlike-Authorization: streamlikeAuth token="YOUR_KEY"' \
     -H "Content-Type: application/json" \
     -d '{"current_password":"PASSWORD_OF_THE_KEY_OWNER"}'
```

- **answers `200` with the user**. Its phone number stays on the account but is no longer verified,
  its authentication app and recovery codes are revoked, and all its sessions are closed: session
  tokens are revoked, **its permanent API keys keep working**,
- **the user receives a mail** naming who reset it, with a link good once for 24 hours to enrol a new
  factor among those the company allows. Until then, the sign-in sends its code by e-mail,
- **needs `USER_EDIT`** and the caller's own `current_password` (same errors and same `429` as in
  *Changing a password, a phone number or an e-mail*). The password is judged first: a wrong or
  missing one answers `400` before the user is even looked up,
- **then refused with `403`**: `INVALID_USER` for the caller's own account, `USER_HOLDS_MORE_ROLES`
  for a user holding a role the caller lacks, `USER_SIGNS_IN_WITH_SSO` for a user whose company signs
  in through its SSO, `USER_EMAIL_RECENTLY_CHANGED` for seven days after someone else changed the
  user's e-mail address (the Streamlike support resets meanwhile). A user outside the caller's
  company answers `404`. A restricted key or an impersonated session gets `403` before anything else,
- **moving the address of another user** through `PATCH /users/{user_id}` mails the former address
  (who changed it, and to what) and kills a lost password link already sent there. It is refused,
  `400 INVALID_FORM` with `USER_TWO_FACTOR_RESET_PENDING`, while a reset of that user's second factor
  waits for a new factor, even once the enrolment link expired (the Streamlike support may then),
- **written in the action log** of the company as `two_factor_reset`.

## Conventions

| Method | Use |
| --- | --- |
| `GET` | Read and search |
| `POST` | Create — and also update when the request carries a file (multipart) |
| `PATCH` | Update |
| `DELETE` | Delete |

Updates are partial: send only what changes. **Nested collections are the exception** — to add one
keyword you send the full list of keywords, because a partial list would be ambiguous. To empty a
collection, send an empty array:

```json
{"keyword_ids": []}
```

Dates follow ISO 8601: `2026-08-19T14:30:00Z` or `2026-08-19T14:30:00+02:00`.

**Batch actions carry their ids in the path** — `POST /medias/{media_ids}/actions/…`,
`DELETE /hibernation/{hibernated_ids}/actions/delete` — as a comma-separated list, and the
request line is capped at 8 kB by the front. That is about 470 ids; keep a call under 400 and
split a larger batch into several calls, played one after the other. Past the cap the answer is
the front's own `414`, not an API error. The back-office sends 100 ids per call.

## Listing, paging and shaping

```bash
curl -G "https://api.streamlike.com/medias" \
     -H 'X-Streamlike-Authorization: streamlikeAuth token="YOUR_KEY"' \
     --data-urlencode "range=0-49" \
     --data-urlencode "sorts[]=created_at|desc" \
     --data-urlencode "fields[]=id" \
     --data-urlencode "fields[]=name" \
     --data-urlencode "fields[]=visibility.state"
```

- `range` uses first-last indexes, default `0-25`. `range=no` returns the count alone, which is the
  cheap way to know how much there is to walk,
- `sorts[]` takes `field|asc` or `field|desc`, repeatable. Sorting is ignored when `search` is
  supplied. A custom field your company opened to sorting is named `customs.<field>` on the media
  and `custom_fields.<field>` on the playlists — see *Custom fields can be typed, and sorted on*,
- **`fields[]` must be repeated, one per value.** A comma-joined list answers `400
  INVALID_FIELDS`. Dotted paths select nested fields (`source.duration`),
- `search` is full text over the resource. A term holds 255 characters at most, counted in
  characters: from API 5.89 a longer one answers `400 INVALID_PARAMETER`, so cut what a visitor
  typed before you send it,
- `filter` (API 5.68, on `GET /medias` and `GET /analytics/medias/{from}/{to}`, **not** on
  `GET /lives`, which answers `400 FILTER_NOT_SUPPORTED`) takes one multi-criteria expression —
  see *Filtering on several criteria* below,
- **a parameter of the wrong shape answers `400`** (API 5.88). A list sent to a filter that takes
  one value (`search[]=x`, `encoded[]=1`) and a list inside a list (`keyword_ids[0][]=x`) answer
  `400 INVALID_PARAMETER`; a sort that is not a string (`sorts[0][]=x`) answers `400 INVALID_SORTS`.
  The answer does not name the parameter. A filter that takes several values still accepts one value
  or a flat list, and an unknown value of a boolean filter (`encoded=maybe`) is still ignored.
  Older versions answered `500` for most of these; `encoded[]=1` and the other boolean filters
  answered `200` with the filter ignored, so check that your code sends them as `encoded=1`.

Responses wrap the payload:

```json
{"data": [ … ], "total_count": 1240, "returned_count": 50,
 "returned_first_index": 0, "returned_last_index": 49}
```

`200` means the whole set is in the response, `206` means it is a slice — page on `total_count`,
not on an empty page.

**`degraded` appears only when it is true.** The platform never sends `"degraded": false`, so
testing for that value tests for something you will never receive — test the key's presence. It
means the full-text backend was unavailable and the answer was built **without applying your
`search`**: the other criteria still hold, but the term did not filter anything. So the set comes
back wider than you asked, not shorter. Treat it as "my search was ignored" and run it again later,
never as "these are the matches".

**Filtering on several criteria (API 5.68).** `filter` takes comparisons `field operator value`
joined by `and` / `or` (lowercase, `and` binds tighter) and grouped with parentheses:

```bash
curl -G "https://api.streamlike.com/medias" \
     -H 'X-Streamlike-Authorization: streamlikeAuth token="YOUR_KEY"' \
     --data-urlencode 'filter=((type = video) and (created_at >= "2026-01-01")) or (with_subtitles = false)'
```

- the expression is ANDed with every other parameter and with the key's rights: it only narrows,
- `GET /medias/filterfields` returns the fields a program can use, each with its `type`, the
  `operators` it takes, its `choices` when the list is closed and, for ids and codes, `values_from`:
  the endpoint that lists them (`/organization/tags`, `/resources/countries`…). Read it rather than
  hard-coding the list; the "Filtering Media" section of the API introduction says the same in
  prose. Ids are the encrypted ones for tags,
  keywords and playlists, numeric for referrers and ips,
- **negations keep the media that lack the field**: `tags != X` returns the media without any tag
  too. `countries` is the exception: it reads "playable in", so a media without countries is
  matched by `=` and `in` and excluded by `!=` and `notIn`. `language` reads "offered in" (API
  5.84): it matches every language a media lists in `languages`, not only its main one,
- dates take the API format (offset within ±14:00) or `YYYY-MM-DD[THH:MM[:SS]]` read in UTC, and
  compare by range only; a media never played matches no range on `last_playback_at`, so add
  `played = false` (API 5.74) to catch it: the media to archive are
  `last_playback_at < "2026-01-01" or played = false`,
- at most 4000 bytes of UTF-8 and 20 levels of parentheses. A wrong expression answers `400
  INVALID_FILTER`, `data.reason` saying why (`UNKNOWN_FIELD`, `OPERATOR_NOT_ALLOWED`,
  `INVALID_VALUE`, `INVALID_ENCODING`…) and `data.position` where, as a byte offset,
- **it fails the opposite way to `search`.** When the search index is unavailable, a request
  carrying `filter` answers `503 FILTER_UNAVAILABLE` instead of a widened list. Retry later; never
  replay the request without `filter` and treat the answer as the same set. Against a server older
  than 5.68 the parameter is silently dropped and the full list comes back — check the API version
  before relying on it.

## Status codes and errors

| Code | Meaning |
| --- | --- |
| `200` | Read or update succeeded, full result |
| `201` | Created, the new resource is in the body |
| `204` | Succeeded, nothing to return (deletions) |
| `206` | Partial content, a slice of the collection |
| `400` | Invalid or missing values, details in the body |
| `401` | No or invalid token — or a write during a maintenance window (`API_OFFLINE`), see below |
| `403` | Authenticated, but not allowed on this resource — or `TWO_FACTOR_REQUIRED` on `POST /authent/token/unique`, the right password of a user who owes a second factor, with the challenge to go on with (see *Authentication*) |
| `404` | Unknown resource or endpoint — **also returned when you may not see it** |
| `409` | Conflict, e.g. an encoding operation already running on that media, or a live scheduled while the platform is `quiet` (`PLATFORM_QUIET`, see below) |
| `429` | Too many wrong attempts or calls: wait the seconds of `Retry-After` — `TOO_MANY_CURRENT_PASSWORD_ATTEMPTS` (see *Changing a password, a phone number or an e-mail*), `TOO_MANY_ATTEMPTS` (on the phone number verification, see the same section, and on sign-in, see *Rate limits* below), `TOO_MANY_CODES` (on `current_factor_code` and `POST /me/factor-code`, see *Proving a current second factor*, and on the second step of a sign-in, see *Authentication*) and `TOO_MANY_REQUESTS` (see *Rate limits*) |
| `5xx` | Server side, retry later |

Validation errors come back as machine-readable codes:

```json
{"message": "INVALID_FORM",
 "data": {"errors": ["INVALID_PERMALINK", "INVALID_TYPE", "MANDATORY_VISIBILITY_STATE"]}}
```

Each endpoint documents its own error codes; `scripts/openapi_lookup.py errors /medias` lists them.
Match on the code, never on the message text.

**Every answer carries an `X-Request-Id` header**, refusals and errors included. Send your own
`X-Request-Id` on a call and the answer carries it back, as long as it is 1 to 128 characters of
`A-Z`, `a-z`, `0-9`, `.`, `_`, `:` and `-`; anything else is replaced by an id of 32 hexadecimal
characters. Log it on your side, and quote it when you ask Streamlike support about a call: it
finds that call in our logs, and the encoding or dubbing it started.

A malformed query string is not a form, so it comes back as a bare code, with no `data`:
`{"message": "INVALID_PARAMETER"}` — see *Listing, paging and shaping*.

**Since API 5.30 the published description declares `401` and `403` on every operation that needs
authentication** — all but the sign-in routes, `POST /authent/token/unique` and, from 5.106,
`POST /authent/two-factor/code` and `POST /authent/two-factor/token`, which are what issues a token
in the first place. Nothing changed at runtime: both answers were always possible,
they were simply missing from the description, so a client generated from an older copy of the
OpenAPI file has no branch for either. Regenerate yours and handle both — a generator that only
emits the declared responses was, until then, producing clients that treated an expired token as an
unexpected error.

**A resource you can read is not always a resource you can write.** The roles whose name ends
in `_ALL` — `MEDIA_ALL`, `STREAMOUT_ALL` — open the reading of every company's objects, not the
writing. An edit or a delete on an object owned by another company answers `404`, not `403`: the
resource stops existing for you the moment you try to change it. Since API 5.30 this holds for
streamouts too, where the second barrier had been missing and the write went through. Media and
streamout payloads both carry `company.id` and `company.name`, so a client can tell its own
objects from the ones it may only read, before it sends the write rather than after the refusal.

One restriction worth knowing before you build around it: **deleting a live is not open to
customer accounts.** `DELETE /lives/{media_id}` requires a platform-scope role, and the bulk
delete refuses a live too, with `MANDATORY_ROLE`. Stopping a live is yours
(`POST /lives/{media_id}/stop`); removing it afterwards goes through Streamlike support.

## Rate limits

From API 5.103 the platform caps what one caller can do in a given time. Beyond a limit the call is
refused, changes nothing, and tells you how long to wait:

```http
HTTP/1.1 429 Too Many Requests
Retry-After: 240

{"message": "TOO_MANY_ATTEMPTS"}
```

`Retry-After` is a number of seconds, at least 1. Wait that long, then send the same call again.
Retrying sooner only earns another `429`.

```js
if (res.status === 429) {
  const seconds = Number(res.headers.get('Retry-After')) || 60;   // no header: back off anyway
  await new Promise((resolve) => setTimeout(resolve, seconds * 1000));
  return send();
}
```

| `message` | Where | Counted |
| --- | --- | --- |
| `TOO_MANY_ATTEMPTS` | `POST /authent/token/unique` | Failed attempts, per login and address, and per address alone |
| `TOO_MANY_ATTEMPTS` | `POST /authent/two-factor/code` and `…/token` (API 5.106) | Wrong codes and challenges that open nothing, per address, with the failed logins of that address |
| `TOO_MANY_CODES` | `POST /authent/two-factor/code` and `…/token` (API 5.106) | Codes sent and wrong codes, per user, with those of the sign-in to the back-office |
| `TOO_MANY_ATTEMPTS` | Any endpoint, on a refused token, in place of the `401` | Refused tokens, per address; a valid token is never refused, a call without a token is not counted |
| `TOO_MANY_ATTEMPTS` | `POST /me/phone_number/verification` and `…/confirm` (API 5.104) | SMS sent, per user with its two-factor codes and per number whoever asks; codes tried, per user |
| `TOO_MANY_REQUESTS` | Any endpoint | Every request, per user; per address for a call that identifies nobody |

**Failed logins.** Repeated failures for one login from one address close that login from that
address, and attempts come back over time. Repeated failures from one address close it for every
login. Only failures count: a success is not counted and gives the login its attempts back, and an
unknown login is treated like any other.

- **once refused, even the right password answers `429`.** The password is not looked at, so a `429`
  says nothing about it. Do not tell a user their password is wrong, and do not let them keep
  trying: show the wait,
- **a backend that signs users in shares one address.** Its users' failures add up, and enough of
  them lock everybody out of this endpoint for a while. Name each user's address instead (below).
  Stop retrying on `INVALID_LOGIN_PASSWORD`, which never fixes itself, and use a permanent key for
  what runs unattended: it does not go through this door,
- **a call a browser marks as cross-site is not refused, but it is counted apart.** That covers a
  page of your own site calling the API. Its failures have their own ceilings, per address and per
  login, so a third-party page cannot use up the attempts of the servers behind that address, nor
  block one of their logins, and the reverse holds too.

**A backend that signs its users in.** If your server calls `POST /authent/token/unique` with
the login and password your users type into your own portal, send the address of each user in
`X-Streamlike-Client-IP`, and a key of your own in `X-Streamlike-Authorization` that carries the
`LOGIN_RELAY` role. Streamlike grants that role on request, to a group of your company; then give it
to the key your server holds. The failures of each user then count on that user's address, and
one visitor can no longer lock the others out.

```http
POST /authent/token/unique
X-Streamlike-Authorization: streamlikeAuth token="<your relay key>"
X-Streamlike-Client-IP: 203.0.113.42
Content-Type: application/json

{"login": "jane@example.org", "password": "…"}
```

- **send the address you saw yourself**: the one your own load balancer hands you, never a header
  the browser could write. The API believes your key, so a wrong address only fools your own
  limits: the addresses you name are counted for your key alone, apart from the same addresses
  calling the API by themselves or through another server,
- **only the users of the company of the key are signed in.** Any other login, known or not,
  answers `400 INVALID_LOGIN_PASSWORD`, its password never looked at,
- **without a valid key carrying the role, the header is ignored**: the attempt counts on your
  server's address, as if the header were not there. A malformed address is ignored the same way,
- **the answers do not change**: `200` with the token, `400 INVALID_LOGIN_PASSWORD`, `429` with
  `Retry-After` and `503`. Show your user the wait of a `429`, which is theirs alone now,
- **users whose company asks for a second factor answer `403 TWO_FACTOR_REQUIRED` with a
  challenge** (API 5.106, see *Authentication*): your portal asks them for the code and finishes
  with `POST /authent/two-factor/code` and `POST /authent/two-factor/token`. **Send the same two
  headers on both**: a challenge opened through your relay key is only taken from that key, and
  answers `INVALID_TWO_FACTOR_CHALLENGE` to anyone else, your own server without the headers
  included. On a server older than 5.106 the `403` carries no `data`, and such users cannot sign
  in through a portal.

**Refused tokens.** When an address has presented too many refused tokens, the next refused token
answers `429 TOO_MANY_ATTEMPTS` instead of the `401` it would have got. **A valid token is never
refused by this limit**, whatever its address: other clients behind that address keep working. A
call without a token is not counted.

The trap is a client that waits for a `401` to sign in again: an expired token can get this `429`
instead, through no fault of its own, if something else on the address used up the count. On a call
that carried a token, treat `TOO_MANY_ATTEMPTS` like that `401`, after the wait: let `Retry-After`
elapse, then renew the token or sign in again. Sending the same token back only gets it refused
again.

**Overall rate.** Counted per user: all the keys and tokens of a user share one count, along with
the calls that user makes from the back office. Creating more keys or session tokens adds no
room, and a person working in the back office draws on the same count as a key of theirs. Give an
integration that must not be slowed by another a dedicated user. Workers on one user share its
count: when one of them gets a `429`, pause them all, or they will spend the wait being refused. To
send fewer calls in the first place, use the `Medias - Actions` family, which takes a list of ids,
instead of a loop of single calls.

**No limit here is published as a figure, and all of them may change.** Never pace a client against
a number: follow `Retry-After`.

**The published description declares `429` on the sign-in routes and on a few routes of `/me` and
`/users` only, and any endpoint can answer it.** A generated client has no branch for the others, so handle it once, in the layer
that sends your requests, rather than per operation.

**`503` on `POST /authent/token/unique`.** When the service that counts attempts is unavailable, the
call answers `503 SERVICE_UNAVAILABLE` with a `Retry-After` header. The password was not looked at,
so this says nothing about it: show a temporary failure and send the call again after the delay.
The two `/authent/two-factor/*` routes answer the same way, and the code was not looked at either.

The webservices (`/ws/*`) carry no key and do not count against the overall rate. The delivery
network in front of them keeps a ceiling of its own per address, which can also answer `429`, and
that answer is not this JSON: do not count on a body or a `Retry-After` there, back off and try
again. What a viewer meets in the player is in `knowledge/security.md`.

## Maintenance windows

Streamlike closes the platform for planned maintenance, announced in advance. The platform is
always in one of three modes, and **every API answer names the current one in the
`X-Sl-Platform-Mode` header**: `open`, `quiet` or `frozen`. `X-Sl-Bo-Online` (`1` or `0`) is still
sent beside it and reads `0` only in `frozen`; read the mode header when it is there, the older one
when it is not.

| Mode | What it means for an integration |
| --- | --- |
| `open` | Normal service |
| `quiet` | Every call answers, reads and writes alike. What you launch is **accepted and held**: an encoding, a dubbing, a voice cloning or a transcription asked for in `quiet` starts by itself once the platform is `open` again, with nothing to resend. Scheduling or starting a live is refused: `POST /lives` and `PATCH /lives/{media_id}` answer `409` with `PLATFORM_QUIET`. A live already on air carries on. |
| `frozen` | The maintenance window proper: reads answer, writes are refused |

A maintenance usually goes `quiet`, then `frozen` for the minutes the database or the search
index are being worked on, then `quiet` again, then `open`. A release that touches neither stays
`quiet` throughout and is never `frozen`.

**In `frozen`**, since API 5.30 a window no longer stops everything:

- **reads keep answering.** `GET`, `HEAD` and `OPTIONS` stay reachable, along with the
  authentication endpoints and `POST /medias/{media_id}/token` — so playback of token-protected
  media is never interrupted,
- **writes answer `401` with `API_OFFLINE`**, and write nothing. `POST`, `PATCH` and `DELETE` are
  refused for the length of the window,
- **`GET /tools/shorturl` is refused as well.** It answers to `GET`, but it mints the short link and
  its QR code, so it closes with the writes,
- **the webservices (`/ws/*`) and the player are not concerned at all**, in any mode. A front end
  that reads its catalog through them never notices a window.

Before API 5.30 every endpoint answered `401 API_OFFLINE` for the whole window, reads included.

Reads declare a `401` of their own since 5.30, and it is the credentials one, not this one: a `GET`
still answers during a window. Do not read that declaration as "reads can be refused for
maintenance".

**This is the one `401` worth retrying.** Tell them apart on the message, never on the status:
`API_OFFLINE` means come back later and your key is fine, while any other `401` means the
credentials are the problem and retrying with the same key will never work. The one nuance is a session
token you minted from a key you still hold: a password or phone number change can revoke it at any
time, and the cure is a new session token from the key, not a retry with the old token. Code that reads `401`
as "my key died" will wake somebody up at every maintenance window, and code that retries every
`401` will hammer the platform with a dead key.

**Work in flight is held, not lost.** A job that ends while the platform is `frozen` — an encoding,
a dubbing, a live recording — is reported to the platform once the window closes: the engines'
own reports answer `503` with a `Retry-After` during the window and come back after it. On your
side the job simply finishes later: `source.encoding_operation_running` stays true until then, the
pipeline ends after the window, and the `callbacks` URL you gave with the source is called at that
point. Keep polling, do not treat a job that outlives the announced window by a few minutes as
stuck.

**A listing read during a window can be short, and nothing in the answer says so.** Reindexing runs
during maintenance, so a collection may return fewer items than it holds — with a `200`, a
consistent `total_count`, and no flag of any kind (`degraded` answers a different question, see
above). Never reconcile a local store against a listing you read during a window: what stopped
appearing has not been deleted. Read it again once the window is closed.

## Four responses that are not the shape you expect

Most of this API answers a described JSON object. These four do not, and each of them breaks an
integration that was working right up to the media that triggers it.

**`GET /medias/{media_id}/sourceinfo` comes in two shapes** — same for
`GET /hibernation/{hibernated_id}/sourceinfo`. Once the media has been through the encoder the
probe is wrapped as `{"media_path", "extra_data", "info"}`. Before that, for a source registered
but not yet encoded, the MediaInfo report is returned **bare, at the top level**, with no
`media_path` and no `extra_data`. **Test for `info` before reading anything:**

```js
const report = body.info ?? body;   // wrapped once encoded, bare before
```

Reading `response.info.general` on an unencoded media has always returned nothing. Inside the
report, MediaInfo's own vocabulary and units apply and the keys depend entirely on the source file
— do not assume a fixed set.

**`POST /medias/{media_id}/export/ftp` sends its nulls, and `GET /pipelines/{pipeline_id}` does
not.** The `201` body is a pipeline object of the same shape, but here `started_at`, `ended_at`,
`duration` and — inside each job — `previous_id`, `encoding_v2_job_id` and `update_kind` come back
**present and `null`**, where `/pipelines` leaves the key out entirely. `creator` is an empty
**array** `[]` rather than an object, because an export pipeline records no creator. Code shared
between the two endpoints that tests key presence reads those nulls as real values: **test the
value, not the key**, on anything that may see both.

**The `Content-Type` of a downloaded attachment says little.**
`GET /medias/{media_id}/attachments/{position}/file` and its hibernation twin answer with bytes,
and the type is guessed from the file name extension against a short list — everything outside it,
a `.docx`, a `.zip`, a `.csv`, a `.bin`, is served as `application/octet-stream` (`video/mpeg`
before API 5.89). Use the filename in `Content-Disposition` to name and type what you save, and
never branch on `Content-Type`. Since API 5.87 an attachment written by `POST`/`PATCH` is
stored under the extension of its **content** — `.pdf`, `.png`, `.jpg` or `.gif`, `.bin` for a
fetched `url` that is none of them — whatever name you sent (`contract.html` holding a PDF comes
back as `contract.pdf`): read `filename` and `public_url` from the response rather than rebuilding
them. Attachments stored earlier keep their name. `GET /medias/{media_id}/scorm` is the honest one:
`application/zip`, named `scorm12-{media_id}.zip`, and it must not be cached — a tokenized package
expires after four hours.

**A CSV answer is `application/vnd.ms-excel`**, never `text/csv`, everywhere the `format` parameter
offers it. See `knowledge/analytics-and-feeds.md`.

## Uploading files

Any request carrying a file is `POST`, even when it updates. The JSON payload goes into a
multipart part named `resource`:

```http
POST /medias HTTP/1.1
Content-Type: multipart/form-data; boundary="STREAMLIKEBOUND"
X-Streamlike-Authorization: streamlikeAuth token="YOUR_KEY"

--STREAMLIKEBOUND
Content-Disposition: form-data; name="resource"

{"permalink":"my-new-video","type":"video","visibility":{"state":"online"}}
--STREAMLIKEBOUND
Content-Type: video/mp4
Content-Disposition: form-data; name="source[encode][media_file]"; filename="mynewvideo.mp4"

[BINARY]
--STREAMLIKEBOUND
Content-Type: image/jpg
Content-Disposition: form-data; name="cover"; filename="mynewcover.jpg"

[BINARY]
--STREAMLIKEBOUND--
```

The source file lives under `source[encode]`, not directly under `source`: the three ways of
handing over a file — `source[encode][media_file]` (the bytes, as above),
`source[encode][media_url]` (a public URL Streamlike downloads from) and
`source[encode][media_ftp_filename]` (a file already in your FTP watchfolder) — are exclusive,
send exactly one. `source[complexity]`, below, sits one level up.

A `media_url`, like every URL you hand over for us to fetch or call back (subtitles, chapters,
attachments, `callbacks`), must be `http` or `https` on port 80 or 443, carry no `user:password@`,
and resolve to a public address — on every redirect too. Anything else answers `400` with the
field's code (`INVALID_SOURCE_ENCODE_URL`, `INVALID_SOURCE_ENCODE_CALLBACKS`…). A file sent as
`source[media_file]` answers `400 INVALID_FORM` with `UNKNOWN_FIELDS`.

**Every file field states its largest size** (API 5.78): `x-max-size`, in bytes, on the field in
the OpenAPI description — a cover, a logo, an avatar, a skin, and the fields that take their file
in a sub-field (`srt[file]`, `attachment[file]`, `track[file]`, `video[file]`, chapter `pictures`),
which carry the size of that file. A file one byte larger answers `400 INVALID_FORM` with the
field's code (`INVALID_SRT_FILE`, `INVALID_ATTACHMENT_FILE`…): check the size before sending. The
media source has no fixed ceiling: it is your company's maximum upload size, set by Streamlike.
Read these values from the OpenAPI file rather than copying them into your code: they can change.

One quirk of the form layer: a form key must not start with a digit, or it is read as an array
index. Order `source[plop]` before `source[360]` when both are present.

Large sources can also be dropped on the account's FTP watchfolder and pulled in with
`POST /medias/{media_ids}/actions/retrieve` — steadier than a long HTTP upload over a poor link.
**A file written to during the last 60 seconds counts as still uploading** (API 5.66): `GET
/ftp/files` leaves it out and `media_ftp_filename` answers `400 INVALID_FORM` with
`INVALID_SOURCE_ENCODE_FTPFILENAME`. Wait a minute after your FTP upload ends before creating the
media — before 5.66 the half-sent file was taken and the encoding failed later.

**Any container the encoder reads is accepted** (API 5.33): `mp4`, `mov`, `mkv`, `webm`, `avi`,
`wmv`, `flv`, `mpg`, `ts`, `m2ts`, `mts`, `mxf`, `ogv`, `dv` on the video side, `mp3`, `wav`,
`m4a`, `aac`, `flac`, `ogg`, `opus`, `aiff`, `wma` on the audio side, and their kin. The extension
decides the media type: a `.m4a` makes an audio media, a `.mov` a video one, and `type` in
`resource` must agree with it. **The content must not contradict it** (API 5.89): a file sent or
taken from the FTP watchfolder answers `400 INVALID_FORM` with `INVALID_SOURCE_ENCODE_CONTENT` when
it carries a video stream for an audio media — a video renamed `.mp3` — or only sound for a video
media — an mp3 renamed `.mp4`. Cover art embedded in an audio file is not a video stream and is
accepted. Before 5.33 the list was short — `mp3` and `wav` for audio, fifteen video containers —
and everything else answered `400 INVALID_FORM`; if your integration converts to mp4 or mp3
before uploading, it no longer needs to.

**The file itself is read when you send it** (API 5.84): a `media_file` or a `media_ftp_filename`
that is neither an audio nor a video file — an image, a PDF, a file with no audio and no video
stream, even named `.mp4` — answers `400 INVALID_FORM` with `INVALID_SOURCE_ENCODE_MEDIA_TYPE`,
and no media is created. An audio file and a video with no audio track pass. A `media_url` is
not read at that point: it is downloaded afterwards, and a file that is not a media fails at
encoding. A hibernation takes any kind of file.

**A file cut short is refused, and the media says why** (API 5.84). An MP4 or MOV whose data stops
well before the end its header announces — a transfer that broke off, a copy made while the file
was still being written — used to be encoded as far as it went and published under the full
duration. It is now refused when more than 2 seconds or 5 % of the announced duration is missing,
or more than 30 seconds whatever the length:

- a `media_file` or a `media_ftp_filename` answers `400` with the code `INVALID_SOURCE_TRUNCATED`
  in `message` (not inside `INVALID_FORM`), and two details in `data`, in seconds:
  `{"message":"INVALID_SOURCE_TRUNCATED","data":{"readable_duration":2011,"announced_duration":3724}}`.
  No media is created: upload the complete file again,
- a `media_url` is checked once downloaded: the media goes to `source.encoding_status` `error`
  and `source.encoding_error` says why, `{"code":"SOURCE_TRUNCATED","readable_duration":2011,
  "announced_duration":3724}`. The `callbacks` you gave are called with `res=ko` and
  `error=SOURCE_TRUNCATED`, and the failure email, for an owner who receives them, gives the reason.

`source.encoding_error` is present only while `encoding_status` is `error` and the reason is known;
it goes as soon as the media leaves the error state (new source, re-encode). `SOURCE_TRUNCATED` is
the only code today: treat an unknown one as a plain encoding failure. A failed download of a
`media_url` or an FTP file now calls the callbacks with `res=ko` too, where it used to call nothing.

### Telling the encoder how hard the video is

`source[complexity]` is an integer from `1` to `5`, `3` by default, and it is worth setting when
you know what you are uploading. It says how hard the picture is to compress — `1` for a slide
deck or a screencast, `5` for fast motion or fine grain — and the encoder spends bitrate
accordingly. A wrong value costs bandwidth on one side or quality on the other. Out of range, the
call answers `400 INVALID_FORM` with `INVALID_SOURCE_COMPLEXITY`.

Accepted on `POST /medias` and on `PATCH /medias/{media_id}`, and readable back as
`source.complexity`. It was dropped from both for a while — it was inert on the encoder of the
day — and API 5.30 brought it back, wired to what the encoder actually does.

`POST /medias/{media_ids}/actions/complexity` sets it on media that already exist, in bulk. Two
things about it:

- **it encodes nothing.** The value is stored and applies to the *next* encoding of that media —
  a re-encode you order, a replacement video you upload. Nothing is re-queued behind your back and
  the files being served do not change. To apply it to what is published today, order the
  re-encode yourself,
- it used to refuse media produced by the current pipeline with `INVALID_MEDIA_ENCODING_V2`. It
  no longer does, and that error code is not returned by any endpoint any more.

One consequence worth knowing if you read bitrates. On media encoded by the current pipeline, the
bitrate reported for a rendition is what the encode **actually spent**, not a nominal value from a
table — so a simple screencast can report a small fraction of what a comparable media reported
before. It is the same picture; the number is simply true now.

## Audio tracks and video replacement

API 5.30 and later, on media produced by the current encoding pipeline. `GET
/medias/{media_id}/audio-tracks` says whether a media is one of them, and what it carries:

```json
{"encoding_v2": true,
 "audio": [{"language": "fr", "kind": "audio", "label": "Français", "default": true},
           {"language": "en", "kind": "audio", "label": "English", "default": false}],
 "audio_default": "fr", "manageable": true, "promotable": false, "flattenable": true,
 "blocked_by": null, "blocked": []}
```

`manageable` false means the media predates the pipeline: read its tracks, do not try to write
them. `promotable` true means the opposite corner — a single-track media that can join per-track
management (see below). They answer two different questions and neither substitutes for the other:
a media that declares tracks is never promotable, one that declares none is never manageable. Read
`manageable` before you draw an edit control, or the write endpoints answer `404`. `flattenable`
is the way back out, described below.

`manageable` says you are allowed to write; **`blocked_by` says whether you may write now.** It is
the first reason a track write would answer `409` — `ENCODING_IN_PROGRESS`,
`SOURCE_RESTORE_IN_PROGRESS`, `SPEECH_TO_TEXT_IN_PROGRESS`, `DUBBING_IN_PROGRESS`, `LIVE_RUNNING` —
or `null` when nothing runs. `blocked` lists every action the media refuses right now, one
`{action, reason}` entry per action and per reason: `audio_track.write`, `audio_track.flatten`,
`video.replace`, `subtitle.write`, `speech_to_text.launch`, `dubbing.launch`, `media.delete` and
the rest. An action held by two operations appears twice, on purpose: grey a control with the
first reason only and your user lifts one obstacle to hit the next. Map the codes to your own
sentences; they are stable, not meant to be displayed. An action missing from `blocked` is not
held by anything running, which does not make it possible — its own preconditions are what
`manageable`, `promotable` and `flattenable` answer. The same list is served on the media,
`GET /medias/{media_id}?fields[]=availability`.

**This endpoint is one of the few here that sends nulls.** Every field is always present, and
`audio_default`, `audio[].label` and `blocked_by` come back as `null` rather than being omitted — test them for
`null`, not for absence, and fall back to the language code when a label is missing. `audio` is an
**empty array**, never a missing key, on a mono-audio media, a silent video or one never encoded.
And `audio[].language` is not an identifier: a regular track and its audio description share it.
Use the token — `audio_default` carries one — for anything you pass back to a write endpoint.

If all you need is the `encoding_v2` answer, do not make this call: since API 5.30 every media
response carries `source.encoding_version`, listings included — see *Which pipeline encoded a
media* below.

`{language_id}` is a **track token**, not just a language code: `en` for the regular track, `en-ad`
for its audio description (API 5.30 and later). The suffix is what types the track; there is no
separate field. Subtitles follow the same convention, `fr-cc` for closed captions.

| Call | Effect |
| --- | --- |
| `POST …/audio-tracks/{language_id}` | Adds the track, or replaces it when the language already exists |
| `PATCH …/audio-tracks/{language_id}` | Renames it (`label`) or makes it the default (`default`) |
| `DELETE …/audio-tracks/{language_id}` | Removes it |
| `POST …/audio-tracks/{language_id}/promote` | Declares the language of a single-track media's audio (API 5.30) |
| `POST …/audio-tracks/flatten` | Drops every declared track: the media plays one languageless audio again |
| `POST /medias/{media_id}/video/replace` | New video, every audio track and subtitle kept |

The content of a track is `track[file]` (multipart) or `track[url]` for the platform to fetch;
`video[file]` / `video[url]` likewise. `label` and `default` are optional.

Two of these do less work than they look like. `promote` re-extracts the audio the media already
publishes under a proper language name — the video is never re-encoded. `video/replace` swaps the
picture alone, and refuses a source whose duration diverges from the published one by more than
`max(2 s, 5 %)`.

**`flatten` is destructive and cannot be undone.** It is the symmetric of `promote`: every declared
track is dropped and the media publishes one languageless audio again, rebuilt from the stored
source, the video untouched. Each removed track loses its files, the audio you uploaded for it
included, so getting a language back means uploading it again. A synthetic-voice track published
in one of those languages goes with it. It takes no token — it is about the whole track table —
and it is the only way to empty that table: `DELETE` stops at the last track with
`INVALID_LAST_AUDIO_TRACK`. Offer it behind a confirmation that says what is lost, and only when
`flattenable` is true; it is false on a media whose stored source carries no audio of its own,
which flattening would leave silent.

Writes are asynchronous and exclusive: while one runs, the media answers `409
ENCODING_V2_JOB_ACTIVE` and `source.encoding_operation_running` is true on `GET
/medias/{media_id}`. Poll that field rather than retrying blind.

One write is never refused for that reason: `POST /medias/{media_ids}/actions/speechtotext`.
The transcription runs at once; if the media is still busy when its subtitles are ready to be
published, the publication waits — up to 24 hours — and goes through by itself once the running
operation ends. `GET /pipelines/{id}` shows the wait on the `subtitles` job as `jobs.waiting_for`
(`pipeline_id`, `encoding_job_id`, `since`), null once it went through (API 5.39 and later).

It does wait for another transcription, though: a media runs one speech-to-text at a time, and a
second one answers `400 INVALID_MEDIA_SPEECHTOTEXT_RUNNING` rather than billing the engine twice
to overwrite its own subtitles.

A transcription is debited in tokens, one estimate per language asked for, and a launch the
balance does not cover answers `400 TOKENS_EXHAUSTED`. Asked for several media at once, the call
launches the ones the balance covers and lists the others: see Tokens, below.

**Several subtitle languages in one call** (API 5.45 and later). `speech_to_text[languages][]`
takes a list of target languages in place of the single `speech_to_text[language]`, alongside
`automatic_translation: true`: one subtitle set per language, produced one after the other, in the
order given. Nothing runs faster — the media still takes one at a time — but nothing has to be
asked for twice, and the loop that polled the pipeline to post the next language when the previous
one ended becomes one call:

```bash
curl -X POST "https://api.streamlike.com/medias/MEDIA_ID/actions/speechtotext" \
  -H 'X-Streamlike-Authorization: streamlikeAuth token="YOUR_KEY"' \
  -H "Content-Type: application/json" \
  -d '{"speech_to_text":{"type":"subtitle","automatic_translation":true,"languages":["de","it","es"]}}'
```

Twenty languages at most, duplicates ignored, and `languages` without `automatic_translation`
answers `INVALID_SPEECHTOTEXT_LANGUAGES` — the same audio transcribed twice gives the same
subtitles, billed twice. A translation posted while a queue is running joins that queue instead of
being refused; a plain transcription still waits for it to end.

`GET /medias/{media_id}?fields[]=availability` is where the queue is read: one `SPEECH_TO_TEXT`
entry per language under `availability.operations`, in the order they will run, `step: "queued"`
on those still waiting their turn and no `step` on the one under way.

Reading the same thing from the catalog side:

- `GET /medias/{media_id}` returns `source.audio_tracks`, the published tracks with their
  `language`, `kind`, `label` and `default`. **Single media only** — it costs a manifest read, so
  it is not served in listings (API 5.30 and later),
- `source.is_multiple_audio` is a boolean on every video and audio media, listings included, and
  `GET /medias?source.is_multiple_audio=1` filters on it,
- mass re-encoding refuses these media (`INVALID_MEDIA_IS_MULTIPLE_AUDIO`): their tracks are
  managed one by one through the endpoints above.

### Audio versions of a video

`POST /medias/{media_ids}/actions/audio/generate` makes an `audio` media out of each video of the
list — for a podcast feed, an audio-only playlist. A multi-track video gives one audio media per
language track, named after the video with the language code appended (`My video (FR)`) and
carrying that language; any other video gives one, without suffix nor language. Audio description
tracks give nothing. Each audio media takes the video's description, keywords, tags, cover, owner
and visibility, and a tag named `audio_{permalink of the video}`, set on the video too: filter the
media list on that tag to find the family.

Two things to know. **Access rights and token security are not carried over**: the audio media get
your company's defaults, like any new media, so a protected video can give an open audio — set the
security on them yourself. And the call is **idempotent**: run it again and only the versions not
yet generated are created; deleting the video leaves its audio media alone.

Refusals are per media, as for every bulk action: `INVALID_MEDIA_NOT_A_VIDEO`,
`INVALID_MEDIA_SOURCE` (no audio to take, or audio description only), and `INVALID_MEDIA_ENCODING`,
`INVALID_MEDIA_SOURCE_RESTORING` or `DUBBING_IN_PROGRESS` while an operation is rewriting the audio
— retry once it is over.

## Synthetic-voice dubbing

A media can be given an audio track in another language, spoken by synthetic voices from its
subtitles. From API 5.84 every company can dub, with no option to ask for: the token balance is
the only bar (before 5.84 the calls answered `400 INVALID_COMPANY_OPTIONS` to a company without
the `media_dubbing` option). It needs a multi-track media: one still publishing a single
undeclared audio answers `400 INVALID_MEDIA_MONO_AUDIO` at the launch and at the publication, and
the `promote` call above lifts it.

The same calls produce an **audio description** (API 5.84 and later): a track read from a
closed-captions file by one narrator, over an audio track of the media. See *Audio description*
at the end of this section.

The flow, one track per language:

| Step | Call |
| --- | --- |
| What a launch needs: subtitle languages and their phrase count, the speakers, the voices, your credit and defaults | `GET /medias/{media_id}/dubbing/context` |
| Hear a voice, on a phrase of the media or a sentence of yours (300 characters, MP3 in base64) | `POST /medias/{media_id}/dubbing/sample`, `POST /companies/dubbing/sample` |
| Launch — answers `202`, tracks in state `generating` | `POST /medias/{media_id}/dubbings` |
| Follow — this is the call to poll | `GET /medias/{media_id}/dubbings` |
| Listen before publishing: `listen_url`, signed for ten minutes | `GET /medias/{media_id}/dubbings/{lang}` |
| Say one line again with a new text, then keep it | `POST …/dubbings/{lang}/lines/{index}/preview`, then `PATCH …/lines/{index}` with the `audio_ref` the preview gave |
| Put the track on the media — `202`, then state `published` | `POST /medias/{media_id}/dubbings/{lang}/publish` |

A launch body names the source subtitles, the languages, and one voice per speaker and per
language, voices being ids from `GET /companies/dubbing/voices`:

```json
{"source_lang": "fr", "languages": ["en", "de"],
 "speakers": {"en": {"1": {"gender": "male", "voice": "VOICE_ID"}}, "de": {"1": {"gender": "male", "voice": "VOICE_ID"}}},
 "original_sound_level_percent": 15}
```

What to build in:

- **the subtitles are what gets spoken.** When they are the transcription's, never rewritten,
  `dubbing/context` says `from_transcription: true`: a transcription error would be spoken as is,
  so have someone read them first. A speaker tag at the head of a cue, `[Henri] …`, names that
  speaker and is not spoken,
- **a language without subtitles is translated first**, and the translated subtitles land on the
  media. The track fails with `TRANSLATION_FAILED` if that step does,
- **a closed-captions file is a source too** (API 5.84 and later): `source_lang` takes its token,
  `fr-cc`, and `subtitles` of `dubbing/context` lists it with `captions: true` (false on the
  others). It is read like any other subtitles — a bracket at the head of a cue, `[Music] …`, is
  taken for a speaker name and not spoken. Its translation is written as ordinary subtitles of
  the target language (`it`, not `it-cc`), and a target language that already has subtitles keeps
  them as the text said. Without `?source=`, the context reads a captions file only when the
  media has no other subtitles,
- **states**: `generating`, then `review` (waiting for a listen and a publish), `publishing`,
  `published`. A failed track carries an `error` code; `GENERATION_LOST` and `LINES_PURGED` say
  that nothing can be resumed, and are answered by launching that language again,
- **publishing adds that one track and touches nothing else**: the media stays playable throughout,
  and a track already published in that language is replaced. A published track stays open to
  corrections; publishing again applies the ones kept since (`corrections_pending`), and with none
  it answers `400 NOTHING_TO_PUBLISH`,
- **`DELETE /medias/{media_id}/dubbings/{lang}`** throws away the dubbing work — report,
  corrections, unpublished audio. On a published track the audio track itself stays; remove it
  through the audio tracks endpoints. The other way round, writing a real track under that token
  replaces the dubbing,
- **one operation at a time**, as for the audio tracks: `409` while something runs on the media,
  and `blocked` on `GET /medias/{media_id}/audio-tracks` says what,
- **the dubbing is debited in tokens**, the prepaid credit of the company that the transcription
  draws on too: `GET /companies/tokens/balance` answers `balance`, `low` and `threshold`, and
  `GET /companies/tokens/estimate?service=tts&duration_ms=…&languages=…` says what a launch
  reserves (the media duration per language, at the dubbing rate). A track generated again counts
  again; samples and re-said lines do not. A launch the balance cannot cover is refused with
  `400 TOKENS_EXHAUSTED` (`data`: `balance`, `needed`, `threshold`); the context carries the same
  figures under `tokens`. From API 5.81, a launch that lost the balance to another one while it
  was being written answers the same `400` and leaves its tracks `failed` with
  `error: "TOKENS_EXHAUSTED"`: nothing was generated, launch those languages again once the
  balance covers them,
- **keeping a speaker's own voice** (`preserve_original: true` on its entry of `speakers`) needs a
  company option that Streamlike enables (`400 INVALID_COMPANY_OPTIONS` without it) and
  `voice_consent: true` on the launch, the warrant that the voice may be
  cloned. The voice cast beside it stays required: it speaks when the media gives too little clean
  audio of that speaker, and the track says so per speaker in `original_voice` (`kept`,
  `not_enough_audio`, `failed`). The allowance of such voices is in `dubbing/context`, under
  `voice_cloning`.

The company defaults — languages, voices, how much original sound stays under the voices — are the
`dubbing_*` preferences of `POST`/`PATCH /companies/preferences`.

### Audio description

API 5.84 and later. The script is a closed-captions file that holds the descriptions and nothing
else, timed in the silences of the media: upload it as subtitles under the `-cc` token
(`POST /medias/{media_id}/subtitles/fr-cc`). The launch names it as the source and the
audio-description token as the one target:

```json
{"source_lang": "fr-cc", "languages": ["fr-ad"],
 "speakers": {"fr-ad": {"1": {"gender": "female", "voice": "VOICE_ID"}}},
 "mix_track": "fr"}
```

The rest of the flow is the dubbing's, with `fr-ad` as `{lang}`: poll
`GET /medias/{media_id}/dubbings`, listen on `GET …/dubbings/fr-ad`, correct lines, then
`POST …/dubbings/fr-ad/publish`. What differs:

- **each cue is said as it is written**, in the language of the script: no translation, and a
  line is never rewritten to fit its slot. A text too long for its silence is sped up and
  reported; shortening it is yours to do, with the line preview. A bracket at the head of a cue
  is said too,
- **one voice, the narrator**: more than one entry in `speakers`, or `preserve_original`,
  answers `400 INVALID_SPEAKERS`. `POST /medias/{media_id}/dubbing/sample` with
  `"source": "fr-cc"` says a description of the media with the voice you are about to pick,
- **the target stands alone and in the language of the script**: `fr-ad` beside another entry of
  `languages`, or `en-ad` from `fr-cc`, answers `400 INVALID_LANGUAGES`; a source that is not a
  `-cc` file answers `400 INVALID_SOURCE_LANG`,
- **`mix_track` is the audio track under the narrator**, by its token. `media.audio_tracks` of
  `dubbing/context` lists the published tracks with `description`, true on an audio description:
  the others are the ones `mix_track` takes. Any other value, an empty string included, answers
  `400 INVALID_MIX_TRACK`. Left out, it is the track of the language of the script when the media
  has one, the default track otherwise — `en-cc` laid over the `en` track, dubbed or not, gives
  `en-ad`. A dubbing ignores the key,
- **that track is kept at its full level**: `original_sound_level_percent` is 100 whatever you
  send and may be left out. `same_voice_across_languages` is ignored and the company defaults
  are not rewritten,
- **descriptions said over speech are counted before the launch**: a `-cc` entry of `subtitles`
  in the context carries `speech_overlaps`, `[{index, start_ms, end_ms}]`, its cues that share
  time with a cue of the ordinary subtitles of the same language. `index` is the 1-based position
  of the cue and the index of its line in the report of the track. The list is empty when the
  media has no ordinary subtitles in that language: nothing could be compared,
- **every dubbed track says what it is**: `kind` is `audio` for a dubbing, `description` for an
  audio description, which also carries `mix_track` (absent on a dubbing). `fr` and `fr-ad` live
  side by side on a media, one track per token, and publishing `fr-ad` leaves the `fr` track
  alone. A real file written on `fr-ad` through the audio tracks endpoints replaces the audio
  description, not the dubbing `fr`,
- **once published, the track no longer depends on its script**: the `-cc` file may be replaced
  or deleted (`DELETE /medias/{media_id}/subtitles/fr-cc`), the track stays on the media and
  `subtitles_changed_since` stays false,
- **it is debited in tokens like a dubbing**, on the duration of the media.

## Tokens

API 5.77 and later; the live estimate, the job restart and the per-media listing from 5.81; what
a movement was for and the acts from 5.82; the AI requests of the StreamApps from 5.84. The
automatic transcription, the synthetic-voice dubbing and the subtitles of a live are debited from
the tokens of the company, a prepaid credit that Streamlike adds to. A launch reserves an
estimate, the real duration settles it when the act ends, and an act that fails gives its estimate
back.

From API 5.84 the requests the StreamApps of a company send to an AI draw on the same balance,
for any company: no option opens them, the balance is the only bar.
No call of this API launches or estimates such a request: a StreamApp sends it, and it is refused
there when the balance does not cover it. What this API gives is the reading of what they cost,
below.

Ask before you launch, with `COMPANY_PREF` or `MEDIA_EDIT`:

- `GET /companies/tokens/balance` answers `balance`, `low` and `threshold`. Every company has a
  balance, whatever its options. `low` is true when the balance is under `threshold` and the
  company already had tokens; a company that never had any reads `balance` 0 and `low` false, so
  do not read `low` false as "enough": `enough`, below, is the test,
- `GET /companies/tokens/estimate?service=stt&duration_ms=…&languages=…` (`tts` for a dubbing)
  answers `tokens`, `balance` and `enough`, the very test the launch makes. For a live to be
  subtitled, `duration_ms` is its scheduled window, `languages` counts the language transcribed
  plus each translation, and `overrun=1` adds the overrun the platform grants a live whose
  `live.allow_overrun` is set.

**No launch is accepted on a balance that does not cover its estimate.** The refusal is
`400 TOKENS_EXHAUSTED`, with `balance`, `needed` and `threshold` in `data`, before anything runs:

| Launch | What to expect |
| --- | --- |
| `POST /medias/{media_ids}/actions/speechtotext`, one media | `TOKENS_EXHAUSTED` as the answer |
| the same call, several media | Each media is taken in its turn. The answer is `400 INVALID_GLOBAL_ACTION`, and its `data` lists `["TOKENS_EXHAUSTED"]` under each media the balance no longer covered, like any other media the action could not take. **The other media were launched**: read `data`, do not send the whole list again |
| `POST /jobs/{job_id}/restart` on a transcription job | `TOKENS_EXHAUSTED` as the answer. The transcription runs again, so it is debited again |
| `POST /medias/{media_id}/dubbings` | `TOKENS_EXHAUSTED` as the answer; see Synthetic-voice dubbing for the tracks a refused launch may leave `failed` |
| `POST /lives`, `PATCH /lives/{media_id}` with `live.gladia_enabled` | `TOKENS_EXHAUSTED` as the answer, `data` also carrying `seconds` and `tracks`, what `needed` was measured on |

The estimate of a live is its window (`live.ends_at` minus `live.begins_at`, or what is left of it
once it has begun), plus the overrun when `live.allow_overrun` is set, once per subtitle language:
`live.gladia_language` and each of `live.gladia_translation_languages`. It is checked when the
live is saved and reserved when the live starts. A live saved on a sufficient balance is **not
started** if the balance was spent in the meantime: it stays offline, its creator and the users
holding `COMPANY_PREF` are notified, and it starts once the balance covers it, as long as its
window is open. Ask for the estimate again before the window opens.

Reading what was spent:

- `GET /companies/tokens/movements` (`COMPANY_PREF`) is the ledger, paged with `page` and
  `per_page`. From API 5.84 it answers **one entry per act**, and one per credit: the estimate
  reserved at the launch and what closed it are added up, so an act reserved at 79 tokens and
  settled at 3 is one entry of −3. `type` says where the entry stands: `credit`, `consumption`
  (reserved, then settled: `tokens` is the real cost), `pending` (reserved, not settled yet:
  `tokens` is the estimate) or `released` (the estimate given back whole, the act failed or was
  cancelled: `tokens` is `0`). A `credit` can be negative: Streamlike took tokens back to
  correct a credit. Before 5.84 the same call answered one line per movement, typed `credit`,
  `reservation`, `settlement` or `release`: those three values are gone, as values and as a
  `type` filter (`400 INVALID_TYPE`). `created_at` is when the entry was opened (the launch);
  the entries are sorted on the last time they were written about, newest first, and
  `balance_after` is the balance at that moment, which is also what `from` and `to` bear on. A
  live reads `pending` when it starts and `consumption` once its session ends. A dubbed track
  generated a second time is a new act under the same `reference`: each launch is an entry of
  its own. From API 5.82 each entry says what it was for in `subject`:
  `{kind, media_id, media_name, languages}`, `kind` being `transcription`, `dubbing` or `live`,
  the name a copy taken when the act was last written about, and `languages` the subtitle
  languages of a transcription or of a live, or the voice of a dubbing. `subject` is `null` on
  a credit, and may be on an entry older than 5.82. The language of a plain transcription is
  detected by the engine: `languages` is empty while the entry is `pending`, read it once it is
  a `consumption`. An AI request (API 5.84) is an entry of `service` `ai`, under a `reference`
  that starts with `ai:`; its `subject` has two more keys,
  `{kind: "ai", media_id: null, media_name: null, languages: [], app, nature}`: the StreamApp
  that asked and the nature of the request, 64 characters at most each, either possibly `null`.
  `service=ai` filters the ledger on these entries, as `stt` and `tts` do on theirs,
- `GET /companies/tokens/usage?period=month&from=…&to=…` (`COMPANY_PREF` or
  `ANALYTICS_REPORTING`) answers one entry per period, empty ones included: `stt`, `tts`, `ai`
  (API 5.84, the tokens the AI requests cost, `0` without any), `credits` and `balance_end`.
  `credits` is net of the corrections, so read it as a signed figure.
  The window holds 366 days with `period=day` and 600 months with `period=month`; a wider one
  answers `400 WINDOW_TOO_WIDE`,
- `GET /companies/tokens/acts?from=…&to=…` (API 5.82, `COMPANY_PREF` or `ANALYTICS_REPORTING`)
  is the detail of `usage`: one entry per act and per credit of the window, newest first, paged
  with `page` and `per_page`, each with `date`, `kind` (`transcription`, `dubbing`, `live`, `ai`
  or `credit`), `service`, a signed `tokens`, `media_id`, `media_name` and `languages`. From API
  5.84 every entry also carries `app` and `nature`, `null` on anything but an AI request: one
  entry per request, with the StreamApp that asked and the nature of the request, and no media.
  A request that cost nothing is not listed. Over the
  same window the `tokens` of the entries add up to the figures of `usage`: it is the call that
  says which media, and which StreamApp, the tokens of a month went to. The window is the last twelve months by
  default and holds 600 months; a wider one answers `400 WINDOW_TOO_WIDE`.

## Which pipeline encoded a media

API 5.30 and later. `source.encoding_version` is an integer saying which encoder produced the files
the media publishes: `2` for the current pipeline, `1` for the legacy encoder. It is served
everywhere a media is — single media, listings, media embedded in another response — and costs no
extra call.

**The field is absent when the media publishes nothing.** A media never encoded, a live, a first
encoding still running: the key is simply not there. There is no `0` and no `null` to test, as
everywhere else in this API.

This is the one thing to get right about it, because the obvious test is wrong:

```js
// WRONG — files every media with nothing to play under "legacy"
if (media.source.encoding_version === 2) { /* current */ } else { /* legacy */ }
```

A missing field equals neither `1` nor `2`. Check presence first, and treat "nothing published" as
its own case:

```js
const v = media.source?.encoding_version;
if (v === undefined)   { /* nothing published yet — no pipeline to name */ }
else if (v === 2)      { /* current pipeline */ }
else                   { /* legacy encoder */ }
```

It describes what is published **today**, not what was asked for. A media queued for a re-encode
keeps answering `1` for as long as the legacy files are the ones being served, and switches to `2`
when the new ones take over.

What it buys you: until 5.30 the only way to know was `GET /medias/{media_id}/audio-tracks` and its
`encoding_v2` flag, one call per media. A whole catalog now sorts itself in one listing call:

```bash
curl -G "https://api.streamlike.com/medias" \
     -H 'X-Streamlike-Authorization: streamlikeAuth token="YOUR_KEY"' \
     --data-urlencode "range=0-99" \
     --data-urlencode "fields[]=id" \
     --data-urlencode "fields[]=source.encoding_version"
```

Two things that go with it:

- it is **read only**, and not an accepted input. If you edit a media by reading it and posting the
  whole object back, **strip it first** — like any field the form does not know, sending it answers
  `400 INVALID_FORM` with `UNKNOWN_FIELDS`,
- **it filters too, from API 5.30.** `GET /medias?source.encoding_version=2` keeps the media
  published by the current pipeline, `1` the legacy ones, and leaving it out does not filter. The
  same parameter is on `GET /lives` and `GET /analytics/medias/{from}/{to}`. It reads the columns
  the returned field reads, so the value you ask for is the value that comes back — and a media
  publishing nothing is returned by **neither** value, so the two calls put together give you fewer
  media than the unfiltered listing. Against a server older than 5.30 the listing cannot be
  restricted on it: read the field over a listing and sort client side.

The same value, under the same name, is on the webservice side as
`metadata.global.encoding_version`, in every media payload `media`, `playlist` and `related` return
— `knowledge/webservices.md`.

## Pipelines holding one job type

From 3 November 2026 (the API still reports 5.75). `GET /pipelines?job_type=TYPE` keeps the
pipelines that hold at least one job of that type: `download`, `encoding`, `encodingpassthru`,
`encodingupdate`, `coldstorage`, `frozenstorage`, `live`, `social`, `speechtotext`, `subtitles`,
`ftpexport`. It is ANDed with the other filters (`states`, `media`, `updated_at_*`):

```bash
curl -G "https://api.streamlike.com/pipelines" \
     -H 'X-Streamlike-Authorization: streamlikeAuth token="YOUR_KEY"' \
     --data-urlencode "job_type=speechtotext" \
     --data-urlencode "states[]=error" \
     --data-urlencode "fields[]=id"
```

- it takes one type per call; for two, make two calls,
- **a misspelled type is not an error.** `job_type=subtitle` answers `200` with an empty list,
  exactly like a type no pipeline holds. Take the value from the list above, never from user
  input you have not checked,
- it filters pipelines, not jobs: the pipeline comes back with all its jobs, the matching one and
  the others.

## Waveform and peaks

API 5.30 and later. The player draws an audio media as an interactive waveform
(`knowledge/player.md`); the API holds its controls:

- **`waveform`** on the media (`POST /medias`, `PATCH /medias/{media_id}`, and in media
  responses): a nullable boolean forcing the skin on or off for one media. `null` — the default —
  follows the company preference, with one exception: an audio media carrying a cover **you**
  uploaded shows that cover rather than the skin. Set `waveform` to `true` on that media to get the
  skin anyway. Only meaningful on an audio media,
- **`peaks.files.index`** in media responses: URL of the peaks JSON sidecar, served for encoded
  audio media. Format, per-track variants and what to do with it: `knowledge/player.md`,
- the **`waveform` and `waveform_color` company preferences** (`GET`/`PATCH
  /companies/preferences`): the account-wide default of the skin, and its accent color — six
  hexadecimal digits without `#` (e.g. `44B0A7`). The color also drives the covers the platform
  generates for audio media uploaded without one.

Changing `waveform_color` is not free: the platform redraws, in the background, every generated
audio cover of the account. `GET /companies/preferences` tells you how many that is, in
`waveform_cover_count` (API 5.30) — an integer counting the audio media whose cover was generated
from the waveform. Covers you uploaded yourself are never counted and never touched. Three things
about that field:

- it is **absent when the count is zero**. Read a missing key as "nothing to redraw", not as an
  error,
- it is **read only**. Posting your preferences back with it in the payload answers `400
  INVALID_FORM` / `UNKNOWN_FIELDS`, like any field the form does not know — send only the
  preferences you mean to change,
- it is served on `/companies/preferences` alone, because it costs a count over your media.
  Preferences read from anywhere else do not carry it.

## Custom fields can be typed, and sorted on

API 5.34 and later. Your own metadata rides on a media as `customs[]` (`name`, `value`, `public`)
and on a playlist as `custom_fields[]`, the value being free text in both. The names your company
uses are declared in one catalogue, `GET /medias/customfields`, and that catalogue now carries two
options per field — `type` and `sortable` — which govern the media and the playlists alike.

- **`type` checks what may be written under a name.** `number` takes anything numeric, `boolean`
  takes `true`, `false`, `1` and `0`, `json` takes a valid JSON document, `text` and an empty type
  take any text, as before. A value that does not match answers `400 INVALID_FORM` with
  `INVALID_CUSTOM_VALUE` on a media, `INVALID_CUSTOM_FIELDS_VALUE` on a playlist. The value is
  still stored and returned as a string whatever the type: **do not expect a number to come back
  as a JSON number**,
- **values written before the type was declared are never re-checked.** A field typed today may
  still hold values that a write would now refuse, so a read-modify-write of a whole media can
  fail on a field you never touched. Send what you mean to change,
- **`sortable` opens a field to sorting.** The criterion is the name of the field behind the
  prefix the resource spells its values with: `sorts[]=customs.campaign|desc` on `GET /medias`,
  `sorts[]=custom_fields.rank|asc` on `GET /organization/playlists`. A field typed `number` or
  `boolean` is ordered as a number — 9 before 10, where its text would have put 10 first — and
  anything else as text. What does not carry the field comes last, ascending as descending,
- **a criterion naming a field left unsortable, or never declared, is refused** with
  `400 INVALID_SORTS`, exactly as any unknown sort field is. Read `GET /medias/customfields` and
  check `sortable` on the field before sorting on it.

Whoever administers your account sets both options, in the back office or through
`POST /medias/customfields`, which replaces the whole catalogue on every write. Against a server
older than 5.34 the catalogue answers neither option and no custom field sorts.

## The transcription dictionary

API 5.35 and later. The speech-to-text engine is told about the words it would otherwise get
wrong — product names, people, jargon — and they come from two places:

- **the company dictionary**, the `speechtotext_words` preference: a list of entries applied to
  every transcription of the account. An entry is `{"value": "…"}`, with three optional keys
  described below: `pronunciations`, `intensity` and `variants`. `GET /companies/preferences` reads it
  with the rest of the preferences, and `POST /companies/preferences` rewrites the whole list —
  what you omit is removed,
- **the words of one media**, `speech_to_text[words]` on
  `POST /medias/{media_ids}/actions/speechtotext` and `source[encode][speech_to_text][words]` at
  upload.

Two things to know from 5.35 on:

- **`GET` and `POST /companies/preferences/speechtotext-words` read and grow the dictionary
  alone.** `POST` takes one `value` — a string, two characters at least once trimmed — and appends
  it; a word the dictionary already carries, whatever its case, is not added twice and the call
  still answers `200`, so retrying is safe. Both answer
  `{"speechtotext_words": [{"value": "…"}]}`, the list after the call, `[]` when there is none. A
  blank or single-character value answers `400 INVALID_FORM` with `INVALID_SPEECHTOTEXT_WORDS`.
  They need the `SPEECHTOTEXT_WORDS_ADD` role, which `COMPANY_PREF` includes: a key restricted to
  `SPEECHTOTEXT_WORDS_ADD` alone (`roles[]` on `POST /me/keys`) can feed the dictionary without
  reading or writing anything else of the preferences. Removing a word still goes through
  `POST /companies/preferences`, with the whole list,
- **the words of a media add to the dictionary, they no longer replace it.** The engine receives
  the dictionary first, then the words of the media it does not already carry, matched without
  regard to case. Before 5.35, one media word was enough to silence the whole dictionary for that
  transcription; if your integration relied on that to bypass it, use `company_dictionary` below.

**One transcription can set the dictionary aside** (API 5.83 and later). Beside its `words`,
`speech_to_text` takes two optional keys, on `POST /medias/{media_ids}/actions/speechtotext` and
at upload (`source[encode][speech_to_text]`):

- `company_dictionary`, a boolean, `true` when left out: `false` transcribes with the `words` of
  the request alone, the company dictionary is not sent,
- `company_dictionary_excluded`, a list of strings, 500 at most: words of the company dictionary
  left out of this transcription, with their variants, compared without regard to case. A word
  the dictionary does not carry is ignored; one left out here but given in `words` applies as
  given there.

The dictionary itself never changes. A long dictionary that does not fit a media makes the engine
hear words that were not said: keep only what the media needs. A value of the wrong type answers
`400 INVALID_FORM` with `INVALID_SPEECHTOTEXT_COMPANY_DICTIONARY` or
`INVALID_SPEECHTOTEXT_COMPANY_DICTIONARY_EXCLUDED`.

```bash
curl -X POST "https://api.streamlike.com/medias/MEDIA_ID/actions/speechtotext" \
  -H 'X-Streamlike-Authorization: streamlikeAuth token="YOUR_KEY"' \
  -H "Content-Type: application/json" \
  -d '{"speech_to_text":{"type":"subtitle","company_dictionary_excluded":["Novalys"],"words":[{"value":"Jalios"}]}}'
```

**What an entry carries.** Beside `value`, an entry of either list takes:

- `pronunciations` and `intensity` (API 5.76 and later): the word written as it sounds, as a list,
  and how strongly the engine leans towards the word, from 0 to 1 (0.4 applies when the key is
  left out),
- `variants` (API 5.82 and later): the misspellings the engine produces for the word, each
  rewritten to the word wherever it appears in the transcript — `"Novalice"` and `"Nova lys"` for
  `"Novalys"`. The vocabulary only leans the recognition towards a word; a variant is replaced for
  certain, so use it when the vocabulary alone does not fix the spelling. A variant is compared
  without regard to case and written with the case of the word; one that differs from the word by
  its case alone forces that case. 20 variants at most per word, 2 to 100 characters each; blanks
  and duplicates are dropped.

```json
{"value": "Novalys", "pronunciations": ["nova liss"], "intensity": 0.6, "variants": ["Novalice", "Nova lys"]}
```

The keys an entry does not set are absent from the answers, never empty. Four rules from 5.82 on:

- **a variant serves one word only.** In the company dictionary, a variant that is the spelling of
  another word, or already a variant of another word, refuses the write: `400 INVALID_FORM` with
  `INVALID_SPEECHTOTEXT_WORD_VARIANTS`, the code that also answers a list out of bounds. Among the
  words of a media, such a variant is set aside without an error and the company dictionary wins.
  A media word the dictionary already carries only brings the variants the dictionary did not
  have,
- **`POST /companies/preferences/speechtotext-words` takes `variants` with its `value`.** On a new
  word they are stored with it. On a word the dictionary already carries, the variants it did not
  have are added to its entry, and its pronunciations and intensity are left alone: this is how a
  correction is taught to the next transcriptions without rewriting the list. A variant that
  contradicts the dictionary, or a word that would end up with more than 20 variants, refuses the
  whole call and nothing is written,
- **the company dictionary holds 500 words at most.** A write that takes `speechtotext_words`
  above 500 words answers `400 INVALID_FORM` with `INVALID_SPEECHTOTEXT_WORDS_LIMIT`, on
  `POST /companies/preferences` as on `POST /companies/preferences/speechtotext-words` for a word
  a full dictionary does not carry. Adding variants to a word it already carries still works, and
  removing words through `POST /companies/preferences` makes room. A dictionary that was already
  longer keeps being read and applied whole, and can be saved again unchanged or shortened: only a
  longer list is refused. The words of a media are not counted. A sync job that pushes a glossary
  into the dictionary must handle that answer instead of retrying,
- **an entry is written whole.** On `POST /companies/preferences` and in the words of a media, an
  entry sent without `pronunciations`, `intensity` or `variants` is stored without them. Read the
  list, change it, and send every entry back with the keys you read on it: code that rebuilds the
  list from the values alone erases the rest.

**The subtitles of a live take plain words** (API 5.82 and later). A live subtitled in real time
(`live.gladia_enabled`) is told about words in two ways, both read when the live starts — a change
made while it runs applies to the next start:

- `live.gladia_custom_vocabulary`, a boolean: when set, the values of the company dictionary are
  given to the live transcription. Only the values: pronunciations, intensities and variants do
  not apply to a live,
- `live.gladia_words`, on `POST /lives` and `PATCH /lives/{media_id}`: the words of this live
  alone — speakers, product names, the jargon of the event —, as a list of `{"value": "…"}`
  entries and nothing else. 200 entries at most, each value 2 to 100 characters; blanks and
  duplicates, whatever the case, are dropped, and anything else answers `400 INVALID_FORM` with
  `INVALID_LIVE_GLADIA_WORDS`. Send the whole list on every write: what you omit is removed. They
  are sent whatever `live.gladia_custom_vocabulary` says, on top of the dictionary when it is on.
  `GET /lives/{media_id}` and `GET /lives` answer the key when the live has words; it is absent
  otherwise.

**A media without speech is not a failure** (API 5.38 and later). When the engine finds no speech
in the audio — music, silence, or a video without any audio track — the `speechtotext` job ends
`done` without a track, and `jobs.outcome` on `GET /pipelines` and `GET /pipelines/{pipeline_id}`
says why: `no_speech`. It is `null` while the job runs, when a track came out, and on every other job type. Before 5.38
that media put the pipeline in `error`; if you were reading the pipeline state to spot a media
without speech, read this field on the job instead.

## Media in several languages

API 5.84 and later. `language` is still the main language of a media, the one `name` and
`description` are written in. Two keys come beside it, on `/medias` and `/hibernation`:

```json
{"language": "fr",
 "languages": ["fr", "de", "it"],
 "translations": {"de": {"name": "Mediatech AAA auf Deutsch", "description": "Deutsche Beschreibung"},
                  "it": {"name": "Mediatech AAA in italiano"}}}
```

- `languages` lists the languages the media is offered in, the main one first, then the others
  alphabetically. It is always there and always holds `language`: a media in one language reads
  `["fr"]`,
- `translations` holds the name and description in the other languages; `description` is absent
  from a translation that has none, and the key is absent from a media without translations. Only
  the name and the description translate — not keywords, credits or custom fields,
- `POST /medias`, `POST`/`PATCH /medias/{media_id}` and their `/hibernation` twins take both, each
  **sent whole**: what you leave out is removed, `{}` removes every translation. The server adds
  the main language and the language of every translation to `languages`; a language taken out
  loses its translation, unless `translations` brings it back in the same request. A translation
  needs a `name`, held to the rules of `name` and `description`; a wrong code answers `400
  INVALID_FORM` with `INVALID_LANGUAGES` or `INVALID_TRANSLATIONS`,
- a live read on `/lives` carries neither key, and `POST`/`PATCH /lives` take neither: it keeps
  `language` alone, as before. The language filters still find it,
- changing `language` refuses nothing: the former main language stays in `languages`, the texts
  stay as they are, and a translation in the new main language is dropped. Same on
  `POST /medias/{media_ids}/actions/resource/language`,
- `POST /medias/{media_id}/duplicate` takes `languages` and `translations` under `overrides`; left
  out, the copy keeps those of the original,
- publishing an audio track adds its language to `languages` (the two-letter code, `-ad` / `-cc`
  left aside); removing a track removes nothing, and subtitles add nothing.

**Batch actions.** `POST /medias/{media_ids}/actions/resource/languages/add` and `…/remove`
(`ROLE_MEDIA_EDIT`, VOD media that are not archived), and the same under
`/hibernation/{hibernated_ids}` (`ROLE_HIBERNATION_EDIT`), body `{"language_id": "pl"}`. Adding
changes nothing else; removing drops the translation in that language too. A media is refused in
the `400 INVALID_GLOBAL_ACTION` answer when the language is its main language (`INVALID_LANGUAGE`,
remove only) or when it is a live (`INVALID_MEDIA_MODE`) — and, as on every batch action, the
other media of the batch **have been processed**: reload the list after a 400.

**Filters read "offered in".** `language_id` and the `language` field of `filter` match a media
whose `languages` hold the code, main or not; `language != en` drops it. For a media in one
language nothing changes. `GET /medias/languages` and `GET /hibernation/languages` list every
language of `languages`.

`media_multilingual`, a `/companies/preferences` boolean off by default, only shows the
multilingual tools in the back-office: the API, the webservices and the player behave the same
either way. On the webservices side, `lng` filters and translates (`knowledge/webservices.md`);
in the player, the `lng` embed parameter picks the title shown (`knowledge/player.md`).

## Archived media in the webservices

API 5.41 and later.
`media_archived_in_ws`, a `GET`/`POST`/`PATCH /companies/preferences` boolean off by default,
decides whether an archived media is included in the `media`, `playlist`, `related` and `rss`
webservices instead of reading there as if it did not exist. It changes nothing on the API
itself — an archived media was always reachable by id through `GET /medias/{media_id}`. Details,
and what `status` reads on each side: `knowledge/webservices.md`, "Reading a response — the rules
that hold everywhere".

## Media expiration alert

From 3 November 2026 (the API still reports 5.75). Two `GET`/`POST`/`PATCH
/companies/preferences` fields turn on a daily mail listing the online media whose visibility
ends soon:

- `media_expiration_alert_email`, the address that receives it,
- `media_expiration_alert_days`, how many days ahead, from 1 to 365.

```bash
curl -X PATCH "https://api.streamlike.com/companies/preferences" \
     -H 'X-Streamlike-Authorization: streamlikeAuth token="YOUR_KEY"' \
     -H 'Content-Type: application/json' \
     -d '{"media_expiration_alert_email":"alerts@example.com","media_expiration_alert_days":15}'
```

- **they go in pairs.** Setting one while the other is empty answers `400 INVALID_FORM` with
  `MANDATORY_MEDIA_EXPIRATION_ALERT_EMAIL` or `MANDATORY_MEDIA_EXPIRATION_ALERT_DAYS`. Once both
  are stored, a `PATCH` can move one alone: the stored value completes the pair,
- **to turn the alert off, empty both in the same call**: `""` for the address, `null` for the
  days. Emptying only one is refused, as above,
- **off reads as absent.** When the alert is off, `GET /companies/preferences` leaves both keys
  out; there is no `false` and no `0` to test,
- a value out of range or of the wrong type answers `INVALID_MEDIA_EXPIRATION_ALERT_DAYS`, an
  address that is not one `INVALID_MEDIA_EXPIRATION_ALERT_EMAIL`,
- the mail lists only online media that have a visibility end date, and each one on a single
  day: the day its end falls exactly `media_expiration_alert_days` days later. Nothing
  is sent on a day with nothing to report,
- the same address and delay carry the notices of the media life cycle rules, below: turning
  the alert off stops every rule.

## Media life cycle rules

API 5.78 and later.
`media_lifecycle_rules`, a `GET`/`POST`/`PATCH /companies/preferences` field, takes media
offline, back online, to the archive or to the bin on their own, once they have been in a state
for long enough. It is a list of up to 20 rules, each one `{state, event, delay, unit, action}`:

```bash
curl -X PATCH "https://api.streamlike.com/companies/preferences" \
     -H 'X-Streamlike-Authorization: streamlikeAuth token="YOUR_KEY"' \
     -H 'Content-Type: application/json' \
     -d '{"media_lifecycle_rules":[
           {"state":"online","event":"last_playback_at","delay":1,"unit":"year","action":"offline"},
           {"state":"offline","event":"updated_at","delay":6,"unit":"month","action":"delete"}]}'
```

| Key | Values |
| --- | --- |
| `state` | `online`, `offline`, `archived` (cold storage option), `hibernated` (hibernation option) |
| `event` | `created_at`, `updated_at` (any change, the platform's included), `last_playback_at` (last playback in a player; a media never played counts from its creation) |
| `delay`, `unit` | 1 to 3650 `day`, 1 to 120 `month`, 1 to 10 `year` |
| `action` | `online`, `offline`, `archive` (cold storage option), `delete` |

- **only some combinations exist**: `online` to `offline`, `archive` or `delete`; `offline` to
  `online`, `archive` or `delete`; `archived` or `hibernated` to `delete`,
- **the list is replaced as a whole.** Send every rule on every write: a rule you leave out is
  removed, and `[]` removes them all. A write that does not name the field keeps the rules, so
  the other preferences can still be patched alone,
- **nothing acts without the expiration alert.** Every day, each rule first mails the list of the
  media it is about to act on to `media_expiration_alert_email`,
  `media_expiration_alert_days` days ahead, then acts on the day only on the media the rule
  still selects then: a media played since, under a `last_playback_at` rule, drops out. Removing
  a rule, or turning the alert off, cancels what it had announced. With the alert off, no rule
  acts. A notice that could not be mailed is not recorded and nothing acts on it; it is tried
  again the next day. A media handed over to another company leaves the rule,
- videos and audios only, lives are never touched. `delete` is final, as `DELETE
  /medias/{media_id}` is. Each action shows in the back-office actions log under the name
  Streamlike,
- **the preferences role is enough.** Writing the rules, those that delete included, takes
  `COMPANY_PREF`, as any write to the preferences does: a key that may edit the preferences may
  set a rule that deletes media for good,
- **off reads as absent.** A company without rules gets no `media_lifecycle_rules` key from
  `GET /companies/preferences`,
- a refused list answers `400 INVALID_FORM` with `INVALID_MEDIA_LIFECYCLE_RULES` (unknown
  value), `INVALID_MEDIA_LIFECYCLE_RULE_COMBINATION`, `INVALID_MEDIA_LIFECYCLE_RULE_DELAY`,
  `INVALID_MEDIA_LIFECYCLE_RULE_OPTION` (an option your company does not have),
  `DUPLICATE_MEDIA_LIFECYCLE_RULE` or `TOO_MANY_MEDIA_LIFECYCLE_RULES`.

## Streamouts and secured media

API 5.75 and later.
A streamout is a timetable of media, playlists and lives, played by every viewer who opens
`play?str_id=STREAMOUT_ID`: its schedule is one answer shared by all of them, so it cannot carry
a decision that depends on the viewer. Two rules follow:

- **no media with a security of its own.** An IP or referrer restriction attached to the media,
  a token, a password or token generation refuses the whole configuration on `POST /streamouts`
  and `PATCH /streamouts/{streamout_id}`: `400` with `INVALID_CONFIG_ITEMS_ITEM__MEDIA_SECURED`
  for a `media` or `live` item and for the jingle, `INVALID_CONFIG_ITEMS_ITEMS_ITEM__MEDIA_SECURED`
  for a media inside a `playlist` item. Securing a media after it was scheduled does not edit the
  streamout, it stops its broadcast: the player page and the scheduler answer `404`, as for an
  offline streamout, until the media leaves the schedule or loses its security,
- **the company's global IP or referrer rules do not apply inside a streamout.** A media
  protected only by a global rule is accepted in the schedule, and every viewer of the streamout
  sees it while the streamout is online. Outside the streamout it stays restricted as before.

`GET /streamouts` and `GET /streamouts/{streamout_id}` carry a `broadcast` object, among the
default fields:

```json
"broadcast": {
  "blocked": false,
  "secured_media_ids": [],
  "company_global_security": true
}
```

| Field | Meaning |
| --- | --- |
| `blocked` | At least one media of the schedule has a security of its own: the streamout is not broadcast |
| `secured_media_ids` | The ids of those media |
| `company_global_security` | The company has at least one global IP or referrer rule, which the streamout does not apply |

In the configuration returned, an item whose media has a security of its own also reads
`error: "secured"`. Reading `blocked` before embedding a streamout is the cheap way to avoid a
player that shows nothing.

## Endpoint map

160+ paths, grouped by tag. Explore with `scripts/openapi_lookup.py list --tag <name>`.

| Tag | What lives there |
| --- | --- |
| `Authentication` | Session and single-use tokens, the second factor of a sign-in by login and password |
| `Me` | Current user, API keys and the roles they are restricted to, phone number verification, codes proving a current second factor, notifications, preferences |
| `Medias` | Media and lives: CRUD, attachments, subtitles, chapters, interactions, audio tracks, synthetic-voice dubbing, covers, SCORM, social push, playback tokens |
| `Medias - Actions` | Bulk operations on a list of media ids: delete, duplicate, tag, keyword, playlist, visibility, security, re-encode, speech-to-text, audio versions, main language and languages offered |
| `Medias - Misc` | Creators, languages, custom field and custom action templates |
| `Organization` | Playlists, tags, keywords, views |
| `Integration` | Player settings (`pid`), skins, logos, WebTV profiles, tracking accounts |
| `Security` | IP restrictions, referrer restrictions, webservice referrers |
| `Analytics` | Playbacks, audience, engagement, storage, transfer, encoding, greenhouse gas |
| `Jobs` | Encoding pipelines and jobs |
| `Streamout` | Scheduled broadcast channels |
| `Streamlink` | Short URLs bound to a media |
| `Social` | Linked YouTube / Dailymotion accounts |
| `Identity` | Users, the key created with a user and the reset of their second factor, groups, company preferences, dubbing voices, tokens |
| `Hibernation` | Archived media and their actions |
| `Helpdesk`, `Resources`, `Ftp`, `Tools` | Tickets, reference lists, FTP files, short URLs |

## Endpoints an integration reaches for first

| Goal | Call |
| --- | --- |
| Give an integration a key limited to what it does | `POST /me/keys` with `roles`, then `GET /me` with the new key |
| Sign a user in with their password when their company asks for a second factor | `POST /authent/token/unique`, then on `403 TWO_FACTOR_REQUIRED` `POST /authent/two-factor/code` (for `email` or `sms`) and `POST /authent/two-factor/token` |
| Create a user and get the key to call the API in their name | `POST /users` with `api_key`, and keep `api_key.token` from the `201` |
| Change your own two-factor phone number | `POST /me/phone_number/verification`, then `…/confirm`, then `PATCH /me` with `current_password` |
| Create a media with its file | `POST /medias` (multipart) |
| Publish / unpublish | `PATCH /medias/{media_id}` with `visibility.state` = `online`, `offline`, `archived` |
| Put media in a playlist | `POST /medias/{media_ids}/actions/organization/playlist` |
| Reorder a playlist | `POST /organization/playlists/{playlist_id}/order` |
| Grant a viewer access to a protected media | `POST /medias/{media_id}/token` |
| Add subtitles or chapters | `POST /medias/{media_id}/subtitles/{language_id}`, `…/chapters/{language_id}` |
| Follow an encoding | `GET /pipelines`, and `GET /medias?encoded=1` to know what is playable |
| Add an audio track | `POST /medias/{media_id}/audio-tracks/{language_id}` |
| Translate the name and description of a media | `PATCH /medias/{media_id}` with `translations` (and `languages`) |
| Replace the video, keeping the tracks | `POST /medias/{media_id}/video/replace` |
| Dub a media into another language | `GET /medias/{media_id}/dubbing/context`, then `POST /medias/{media_id}/dubbings` |
| Give a media an audio description from a closed-captions file | `POST /medias/{media_id}/subtitles/{language_id}` with a `-cc` token, then `POST /medias/{media_id}/dubbings` with the `-ad` target |
| Know whether a transcription, a dubbing or the subtitles of a live will be accepted | `GET /companies/tokens/estimate` |
| Say which media the tokens went to | `GET /companies/tokens/acts` |
| Read audience | `GET /analytics/playback/{from}/{to}`, `GET /analytics/engagement/{media_id}/connections/{from}/{to}` |

## SDKs

`https://github.com/Streamlike/php-api-sdk` wraps this API for PHP. It saves the token handling and
the multipart plumbing; the semantics above still apply.
