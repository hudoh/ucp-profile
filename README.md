# UCP platform profile

This repository exists to host exactly one file in public:

```
.well-known/ucp
```

It is the [Universal Commerce Protocol](https://ucp.dev) **platform profile**
for a non-production buyer-side procurement prototype, release `2026-08-25`.

## Why it needs a public address

A UCP client identifies itself on every call with a header:

```
UCP-Agent: profile="https://<host>/.well-known/ucp"
```

Supplier stores fetch that URL **server-side** before they answer, and
negotiate capabilities against what it declares — *what the profile leaves out
is not active*. An unreachable profile gets `HTTP 424 profile_unreachable`.

So the profile cannot live on `localhost`, even though the application that
uses it does. It is a static document: the store never calls any other
endpoint, and OAuth redirects go to `127.0.0.1`. Publishing this one file is
enough; there is no need to expose the application itself.

## Notes for anyone copying this pattern

- **`.nojekyll` is required.** GitHub Pages runs Jekyll by default, and Jekyll
  excludes dot-directories — so `.well-known/` is silently not published
  without it.
- **No extension, served as JSON.** The file is named `ucp`, not `ucp.json`.
  GitHub Pages sends it as `application/octet-stream`; stores observed so far
  parse it regardless, but a host where you control content types is tidier.
- **A project subpath is fine.** The path does not have to sit at a domain
  root. A store given `https://user.github.io/ucp-profile/.well-known/ucp`
  fetches that URL as given; it does not require the conventional root path.

## What it declares, and why that is more than the app currently calls

Capability negotiation is strict in one direction only: declaring a capability
you never use costs nothing, while omitting one silently disables calls that
would otherwise work. Since this file sits behind a deploy step,
under-declaring is the expensive mistake.

`dev.ucp.shopping.checkout` is declared and belongs there. The application
creates, reads and cancels checkout sessions in order to read account pricing
and payment terms. It has no code path that completes one.
