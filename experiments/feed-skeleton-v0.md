# Feed Skeleton v0

> **Status:** experiment; non-normative and expected to change
> **Date:** 2026-12-09
> **Scope:** the smallest request and response a client needs to show a provider-ranked feed, for
> Seedit `best` on `/s/all` ([integrations/seedit.md](../integrations/seedit.md)). Follows
> [DECISION.md](../DECISION.md); step 2 of the [roadmap](../README.md#13-roadmap).

This document describes what the reference provider implements and what its first client, Seedit, is
being built to read, so that a second implementation can be compared against something concrete. It
is not a standard. A BSIP is drafted only after a working reference provider, a real client
integration, and at least one credible alternative or local implementation exist (DECISION.md, "BSIP
boundary").

## Where v0 fits

v0 is deliberately small: one public scope, one deterministic algorithm, no viewer context. It is
the foundation for stronger feeds, not a ranker meant to compete with them. What it fixes is the
boundary those feeds will sit on. The provider returns ordered references; the client loads and
checks every post through its own RPC or P2P path and applies the user's blocks after the provider's
order. Because of that boundary, a user can switch providers or turn the provider off without
changing node or account, and a provider can offer personalized or deliberately engaging ranking,
including in exchange for usage data the user agrees to share, without being able to insert posts a
community never accepted. Personal context is not part of v0; how it is added is planned in
[plans/personalized-feeds.md](../plans/personalized-feeds.md).

## Transport

Plain HTTP(S) `GET` returning JSON, which is DECISION.md's working assumption. The endpoint is a
service of its own and not a method of the node RPC. A client stores the provider as a base URL,
for example `https://feeds.example`, and every path below is relative to it. The `v0` path segment
is the version: an incompatible change gets a new path rather than a negotiated flag.

A provider that serves browser clients answers with `Access-Control-Allow-Origin: *` on every
response, including 4xx and 5xx errors, so that a browser client can read the error code. v0 has no
authentication and no credentials, so requests are CORS simple requests and need no preflight.

## Request

```text
GET /v0/skeleton?scope=all&algorithm=best&limit=25&cursor=<opaque>
```

`scope` names the candidate set. v0 defines only `all`, the provider's whole candidate set. It sends
no viewer context, so no personalization input reaches the provider beyond the request itself. Home
`best` will later need a scope that carries the subscription list as ephemeral context (mode 3);
that is deliberately left out of v0.

`algorithm` is the algorithm ID the client asks for. Algorithm IDs are named by providers and are
separate from the page sort names of
[BSIP-3](https://github.com/bitsocialnet/BSIPs/blob/master/BSIPS/bsip-3.md), so the `best`
algorithm here, which ranks posts across communities, is unrelated to BSIP-3's `best` reply sort.
`limit` is the page size, from 1 to 100, 25 by default; a provider may return fewer items. `cursor`
is omitted on the first page and otherwise copied from the previous response.

## Response

```json
{
  "provider": { "name": "Bitsocial reference feed provider", "version": "0.1.0" },
  "algorithm": { "id": "best", "version": "1" },
  "generatedAt": 1796800000,
  "items": [
    {
      "communityAddress": "funny-posting.bso",
      "commentCid": "QmTAkcghnPZbkrzqwnpg494dTdmk9MjvtkDXkfGkMAA12C",
      "score": 1.42,
      "reasons": [{ "code": "rising", "text": "+3 net votes in the last 6 hours" }]
    }
  ],
  "cursor": "eyJzIjoiMTc5NjgwMDAwMCIsIm8iOjI1fQ",
  "coverage": { "communities": 10, "candidates": 84, "sampledAt": 1796799990 }
}
```

`provider` and `algorithm` are required. A client shows them with the feed, because the reader has
to be able to tell which service ordered it (DECISION.md, "Transparency requirements").
`generatedAt` is the unix time, in seconds, at which the ranking behind this page was computed.

Each item references one top-level post by `communityAddress` and `commentCid`. v0 carries no
hydrated content. The client loads the signed comment and its community-signed update through
its own RPC or P2P path. It drops the item if either fails to load or verify, if the CID or
community differs from the reference, or if the verified comment is a reply (it has a `parentCid`
or `depth > 0`).

The client checks the latest verified moderation and edit state before display and on subsequent
updates. It excludes removed (`removed: true`), author-deleted (`edit.deleted: true`), pending
(`pendingApproval: true`) and rejected (`approved: false`) posts. Ordinary posts can omit
`approved`. Local blocks, mutes and content filters apply after the provider's order, and a client
may drop items whose verified community is outside its own view of the scope.

`score` is optional and comparable only within one ranking. `reasons` is optional; each reason has a
stable machine-readable `code` and may have a human-readable `text`, which a client can show as is
or replace with its own translation of the code.

An item may carry `"sponsored": true` and an optional `"sponsor"` display name. A client that does
not render a visible sponsorship label must drop sponsored items rather than show them unlabeled.
Sponsorship stays in the response and is never written into posts or community records
(DECISION.md, "Ads and blending").

`cursor` is opaque and `null` on the last page. It pins the ranking that produced the first page,
so later pages continue the same order while scores move and an infinite feed neither repeats nor
skips posts. A provider may expire old rankings. The recovery rules below cover `expired_cursor`.

`coverage` is optional provenance: how many communities and candidate posts the ranking drew from,
and when the provider last observed their vote counts. It lets a client or reader judge freshness;
it is not a completeness claim about the network.

## Errors

A non-2xx status carries a body of the form `{ "error": { "code": "...", "message": "..." } }`. v0
uses `invalid_request` (400), `unknown_algorithm` (400), `unsupported_scope` (400), `invalid_cursor`
(400), `expired_cursor` (410) and `not_ready` (503, the provider has not sampled its candidates
yet).

Seedit considers the initial load complete only when it displays a verified post. It drops items
outside its own `/s/all` list and gives each page a bounded time to load and verify its posts. If
none survive verification and local filters, Seedit follows the cursor automatically for up to
three more pages. If it runs out of pages, reaches that limit without a displayable post or a
page request fails during the initial load, it shows `hot` from the same list with a visible notice.
Late results from the abandoned load cannot replace the fallback.

Once the feed has loaded, Seedit keeps the posts already shown. The same paging rules apply to
page one during a restart, so a 503 on that request triggers a retry.

- If a page adds no new displayable posts, follow the cursor for up to three more pages, then
  stop if there is still nothing new.
- On `expired_cursor` for a request with a cursor, restart without the cursor and skip posts
  already shown. Allow one extra page per page already shown to get past duplicates. Stop paging
  if another cursor expires before the restart adds any new posts.
- On a network failure, timeout, 408, 429 or any 5xx status, retry the same request a limited
  number of times. This includes `not_ready` and proxy errors without a JSON body.
- On any other failure or once retries run out, stop paging and keep the feed in place.

## Not in v0

Provider manifests and discovery, authentication and payment, personalization context, hydrated
content, labels, per-item provenance and replies as items. Each is listed in DECISION.md as a later
concern, and each can be added under a new field or path without changing what v0 clients read.
