# Plan: Personalized Feeds, Provider Choice, and Forge Hosting

> **Status:** plan; nothing described here is built
> **Date:** 2026-12-09
> **Scope:** the phase after the first slice, which was the
> [feed skeleton v0](../experiments/feed-skeleton-v0.md), a deterministic reference provider, and
> Seedit `best` on `/s/all`. Non-normative; follows [DECISION.md](../DECISION.md) and the README
> section "Where this is going".

## Summary

The next phase makes `best` personal without moving the trust boundary that v0 set. In Seedit, an
opt-in Home `best` ranks the posts of the communities the user subscribes to, using signals the user
agrees to share with the one provider they chose. Getting there takes five things that v0 left out:
consent levels that say what the client sends and what a provider may keep; a contract that carries
personal context to the chosen provider and nowhere else; a provider pipeline that starts with
heuristics and can take a learned model later; a measurement that shows the result beats `hot`
before it becomes anyone's default; and a way to choose providers and RPCs inside the app. Forge
then hosts a default provider next to Forge RPC, as one choice among several.

The order matters more than the parts. Each step below works on its own and leaves the user able to
turn the provider off and read `hot` or `new`.

## 1. Home `best`

Seedit's Home shows posts from the communities the account subscribes to. Today it loads each
community's own pages and merges them in the client ([integrations/seedit.md](../integrations/seedit.md)).
Home `best` ranks the same posts with the provider's algorithm, and, if the user allows it, with the
user's own signals.

Home differs from `/s/all` in one way that drives the rest of this plan: the provider has to know
what to rank, and the subscription list is personal context. Home `best` is therefore opt-in twice.
The user first chooses a provider, as for `/s/all`. The first time they open Home `best`, the client
asks whether to share their subscriptions with that provider, and nothing is sent until they agree.
Without that agreement, or if the initial load fails, Home `best` shows the `hot` feed for all
subscriptions with a notice. It follows v0's rules for empty pages and later failures.

The request keeps the algorithm name `best` and adds a `home` scope. Personal terms in the score make
it a new version of `best`, and the version is shown with the feed, as in v0.

A provider ranks only what it has indexed, and a user's subscriptions may include communities
outside its coverage. The provider lists them in the response (section 4), and Seedit should
say how many of the user's communities the ranking left out rather than leave them silently missing.
A later option is for the client to send references it already loaded from those communities' pages
so the provider can score them too.

## 2. Signals

A ranker can use public signals, which anyone can read from signed state, and personal signals,
which describe what this user did. v0 used only public ones: net votes, recent vote gain, and age.
Home `best` adds reply counts and their recent gain to the public set, and the personal signals
below.

| Signal | Kind | What Seedit records today | Direction |
| --- | --- | --- | --- |
| Votes | Personal | The account's votes, stored locally | Positive for upvotes, negative for downvotes |
| Replies | Personal | The account's own comments, stored locally | Positive |
| Hides | Personal | Hidden posts, stored as blocked CIDs in the account | Negative |
| Impressions and dwell time | Personal | Not recorded | Positive for long dwell; seen and passed over is a weak negative |
| Subscriptions | Personal | The account's subscription list | Defines Home's candidates |
| Follows of authors | Personal | No such feature | Positive, once it exists |

Votes, replies, hides, and subscriptions already sit in the account, in the browser's IndexedDB.
Impressions and dwell time are new. The client would record which posts were on screen and for how
long, counting time only while the post is visible and the app is in the foreground, and capping a
single impression so an idle tab does not read as interest. They matter less for the first, heuristic
scorer than for a learned one: a model trained without them cannot learn what a user saw and passed
over (see the [research note](../research/x-algorithm-2026.md)).

Author follows need profiles, which [BSIP-14](https://github.com/bitsocialnet/BSIPs/blob/master/BSIPS/bsip-14.md)
introduces as author communities, and a public follow format, which no BSIP defines yet. Until then,
interest in an author comes from the user's votes and replies on that author's posts.

The client does not send raw events at the first levels below. It computes a short summary on the
device: an affinity score for each subscribed community and for authors the user has engaged with,
decayed over time, plus the communities and authors the user hides from. A summary of this kind is
small, a few dozen numbers, but it still describes the user's interests, and the consent screen
must say so.

## 3. Consent and where the data lives

Consent is a setting in the client, recorded for one provider at a time. Choosing a different
provider starts that provider at **Off**, and a choice never carries over from one provider to
another. Consent is not written into the account's signed state.

| Level | What the client sends | What the provider may keep | [DECISION.md](../DECISION.md) mode |
| --- | --- | --- | --- |
| Off | Nothing personal. `/s/all` `best` works; Home `best` falls back to `hot` | Nothing | No personal upload |
| Subscriptions | The subscription list, with each Home request | Nothing beyond the request | 3 |
| Signals | The subscription list and the on-device summary, with each request | Nothing beyond the request | 3 |
| Hosted history | The above, plus raw impressions and actions in batches | A history under a provider-specific ID, with export, reset, and deletion | 4 |

Each ranking test requires a separate opt-in. Users at any level above Off can take part in
interleaving. Only users with Hosted history can join the later split test (section 6).

Hosted history is the trade described in the README: the user gives a provider usage data, and the
provider can use it to personalize the feed and to train its ranking. It is the only level at which
a provider builds up data about the user, and the only one that makes a learned model possible
(section 5).

Before the user moves up a level, the client shows the provider's declared data practices from its
manifest (section 4): what it keeps, for how long, whether it trains on it, and how deletion works.
The client controls what it sends. It cannot verify what a provider keeps, so the screen presents the
manifest as the provider's statement, not as a guarantee. Whether data already used to train a model
is removed when the user deletes their history is part of that statement, and a provider that does
not retrain after deletion has to say so before the user opts in.

Moving down a level immediately stops sharing data the new level excludes. Leaving Hosted history
ends participation in its tests and discards unsent batches. A downgrade requests deletion
automatically. When switching providers, the user can delete the old history or keep it. Keeping
it still withdraws the user from any active split test as described in section 6.

The settings screen lists each retained history by provider and enrollment date. The client
keeps its ID and secret on the device so the user can export or delete it later, even while
another provider is selected. After test withdrawal, only those user-requested operations use
the retained credentials. The client never resumes uploads under an old enrollment.
Once deletion starts, the client marks that history pending and uses its credentials only to
retry deletion at the original provider. It forgets them when that provider confirms deletion.

The client generates a fresh random ID and secret for each hosted enrollment, even if the same
provider still holds an earlier history. Rejoining leaves pending deletions intact and starts a
new history with events collected since the new opt-in. The ID is independent of the signing key and
address. Providers cannot match histories by ID, but an IP address and a subscription list can
still identify a user. The consent screen should explain that limit.

Raw impressions and actions stay on the device, in the client's local storage, kept for a rolling
window (90 days to start) with a control to clear them. They leave the device only at the hosted
level, and only for the provider the user chose. They are per device; syncing them between devices
is out of scope.

## 4. Contract additions

v0 stays as it is. The additions get a new path, `v1`, because personal context changes what a
request means.

A provider publishes a manifest at `GET /v1/manifest`. It names the provider and operator, the
algorithms and the scopes each serves, the context fields it accepts, its data practices for each
consent level, its export and deletion endpoints, and a coverage summary. A client offers
personalization only for a provider whose manifest it has read, and the in-app list in section 7 is
built from manifests.

Personal requests use `POST /v1/skeleton` with a JSON body:

```json
{
  "scope": "home",
  "algorithm": "best",
  "limit": 25,
  "cursor": null,
  "context": {
    "level": "signals",
    "subscriptions": ["funny-posting.bso", "example.bso"],
    "summary": { "communities": { "funny-posting.bso": 0.8 }, "authors": {}, "hidden": [] }
  }
}
```

Personal context never goes in the URL, where proxies and logs keep it. A JSON `POST` needs a CORS
preflight, which v0's `GET` avoided; that is the cost of keeping context out of URLs. `scope=all`
can stay on v0's `GET`.

Every `v1` request goes over HTTPS, including the manifest, test reports and hosted endpoints. A
client sends no context, hosted ID, or secret to a provider whose address is plain `http://`, except
a loopback address used for development, and offers only v0 for such a provider.

The client attaches context only to requests for the provider that the consent record names. It
never sends context to the node RPC, to an indexer, or to any other provider, and it does not send it
at all at level Off. A request whose scope needs context it does not carry gets a new error,
`consent_required` (403), and the client falls back to `hot`.

Every Home feed page includes `coverage.uncovered`, a list of the requested communities outside the
provider's index. An empty list means the provider covers every requested community.

At `subscriptions` and `signals` the provider keeps no personal data beyond the request. The client
resends the same context with each page. The cursor pins the algorithm version and a public
snapshot of the candidates, counts and time used to compute ages and the ranking window. The
provider rebuilds the order by descending score, breaking ties by ascending CID. The cursor holds
the score and CID of the page's last post before the diversity step (section 5). The next page starts
strictly after that pair, even if the post has since disappeared. Only the client keeps this
personalized position between requests.

At the hosted level the provider stores the ordered references computed for the first request
and binds the cursor to that ranking and hosted ID. Each page continues through the stored order.
New events and model updates affect only a fresh ranking. Deleting hosted history also deletes
its rankings.

At every level, newly removed, deleted or hidden posts can drop out without shifting the cursor.
If the provider can no longer reproduce the pinned order, it returns `expired_cursor` as in v0.
Changing provider or consent level discards the cursor and its saved context on the client.

For interleaving the manifest lists `POST /v1/reports` and gives each test a public ID bound to
one algorithm, version and consent level. The provider keeps separate totals per test, declares
their retention period and never reuses a test ID. The endpoint accepts an active test ID and
the session result from section 6 as JSON without authentication. The ID reveals which level
was tested. Even at the hosted level the client omits cookies, the hosted ID, the secret and all
feed context.

The hosted level adds three endpoints, all keyed by the provider-specific ID and authenticated with
a secret the client holds for that ID. `POST /v1/events` takes batches of impressions and actions,
`GET /v1/me/export` returns what the provider holds, and `DELETE /v1/me` deletes it. At this level
`POST /v1/skeleton` also carries the ID, as `context.id`, with the secret in the `Authorization`
header, so the provider can rank with the history it holds for that ID. Repeating a deletion
after a lost response succeeds even if the history is already gone. Late event batches for a
deleted ID cannot recreate its history.

## 5. Pipeline

The provider's internals follow the stages of X's home-mixer, described in the
[research note](../research/x-algorithm-2026.md): candidates, hydration, filters, scoring, diversity,
selection. Keeping the stages separate is what lets a learned scorer replace a heuristic one later
without changing the contract or the other stages.

The candidates for Home `best` are recent top-level posts from the requested subscriptions that the
provider has indexed. Discovery of posts from communities the user does not subscribe to is a
separate scope, added later, and is not mixed into Home at first. Hydration attaches public counts
and their recent change, age, community, and author, and joins the request's summary. Filters before
scoring exclude replies and posts that are removed, deleted, pending, rejected or older than the
window. They also exclude communities and authors the summary hides. At the hosted level they drop
posts the hosted history records as hidden or seen. Below that level neither per-post hides nor
a seen list leave the device.

The first scorer starts with `best` v1's score. When the request includes a summary, it adds
community and author affinity for posts that passed the filters. Without a summary both terms are
zero. Its weights are versioned and published with the algorithm. A diversity step then limits how
many posts from one community or author can appear close together, the role X gives to a separate
reranker. It reorders posts only within a page, so across pages the order stays sorted by score and
a cursor can mark its place by score (section 4); a post pushed down by diversity can move to the
end of its page but not to a later one. The client independently checks each post and its latest
moderation and edit state as in v0. It excludes posts outside the user's subscriptions and
applies the user's blocks and content filters. At every level, hidden posts disappear immediately
and stay excluded until the user unhides them. The client skips CIDs already displayed in the
current feed, including across cursor restarts.

At Subscriptions and Signals a fresh load can show posts seen in earlier feeds. Past impressions
alone cannot empty the first pages and trigger a fallback to `hot`. With Hosted history the client
also skips posts seen locally while the provider catches up with event batches. Recording an
impression leaves the current row in place. A split test uses the filtering rules of the level
being tested.

The learned scorer comes once there is enough consented data, and only from the hosted level. It
predicts several actions for each candidate (upvote, reply, open, long dwell, hide) and combines them
with weights the provider publishes. Publishing them makes the objective visible: a feed tuned for
replies is a different product from one tuned for dwell time. Each candidate is scored on its own, as
in Phoenix, so a score does not depend on what else is in the batch. "Enough" is decided by
measurement rather than a fixed number. The learned scorer replaces the heuristic only when it beats
it on held-out consented data and then in a hosted split test (section 6). The research note's
judgement that a Phoenix-scale model is not a 2027 target stands until the hosted level has
produced that data.

## 6. Measuring against `hot`

The question is whether Home `best` serves the people who use it better than `hot`, and it has to be
answered on a small network, with few users, before `best` becomes a default.

The first test uses interleaving. For each page the client checks that the chosen provider, the
returned algorithm and version, and the user's current consent level match the test they joined.
If any of these change, the test ends or the user withdraws consent before the report goes out,
the client discards the comparison. A new test requires its own opt-in.

The client takes the subscriptions in the session's first Home `best` request and removes the
communities in `coverage.uncovered`. It limits both `hot` and `best` to that set before drafting
posts, attributing wins or measuring guardrails. If coverage is missing, changes during the session
or leaves no shared communities, the client discards the comparison and sends no report. It does
the same if the feed falls back to `hot`. Ordinary `hot` and the fallback still use all subscriptions.

The client merges the two feeds with team-draft interleaving and records which ranker supplied
the posts the user voted on, replied to, opened or read at length. At the end of a completed
comparison the client sends one report to `POST /v1/reports` with the test ID, the winning ranker
or a tie, and each ranker's guardrail measures. It omits user IDs, post IDs, timestamps and dwell
times. Computing the result on the device lets users participate without Hosted history.

The provider could still link a report to a feed request by IP address. It keeps only running
totals for the test and discards the sender's address and individual report. The manifest states
this policy and how long the provider keeps the totals. The client cannot verify either claim.

Interleaving detects a preference between two rankers with far fewer users
than a split test (Chapelle, Joachims, Radlinski and Yue, "Large-scale validation and analysis of
interleaved search evaluation", ACM TOIS, 2012), which is useful on a small network. Anyone can
submit extra reports to the public endpoint, so those totals are advisory. They can help choose
which changes to test next.

A split test between consenting users comes second, for effects that interleaving cannot see, such
as how often people come back each week and how many posts they open per session. Those effects need
results linked to one user across weeks, so a split test runs only with users at the hosted level.
The manifest names the test, the algorithm version and the consent level being evaluated. Only
hosted IDs active before the announcement are eligible, since clients can create new IDs freely.
After a separate opt-in the client enrolls through authenticated `POST /v1/events`. At the close
of enrollment the provider randomly assigns each enrolled ID to one feed. The client retrieves
its assignment through the same endpoint before showing the test feed.

The `best` group uses only the ranking inputs allowed at the level under test. Both groups send
outcomes and guardrail measures through the same hosted endpoint while enrolled. The provider
excludes all public reports and counts fallbacks to `hot` in the group originally assigned. This
tests the feeds as users receive them, including any gaps in provider coverage.

The provider records each group's size at assignment. This count contains no IDs and stays fixed.
The manifest and opt-in screen disclose how long it is kept.
Withdrawal stops test reporting immediately. The client sends a withdrawal through `POST /v1/events`
if the user leaves just the test, or uses `DELETE /v1/me` when deleting hosted history. Either
removes the individual's test records without reducing the group's original size.

The analysis uses each group's original size as its denominator. Before enrollment the provider
sets bounds for each per-ID metric. For missing results, including withdrawals, it
checks whether `best` still wins if every missing `best` result takes the worst allowed value and
every missing `hot` result the best. If the win or any guardrail depends on a more favorable
assumption, the test is inconclusive.

Both tests track distinct communities per page, the share of recent posts, hides and blocks per
impression, and median time from request to display. For interleaving the client measures diversity
and recency on each filtered ranking before the draft. It pairs full pages of the same size at the
same positions in both rankings, using the same cutoff for recent posts. It omits unpaired pages
and marks these measures unavailable if there is no full pair. The client measures hides, blocks
and load times on displayed posts, attributing each to the ranker that supplied the post.

The metrics, decision rule and duration are fixed before each test starts. Home `best` can become
the default only for the version and consent level where the hosted split test shows it beats
`hot` on the main metric without worsening a guardrail. If there are too few participants for a
conclusive result, `hot` stays the default. The provider publishes both results, including the
limits of testing only with users who opted into Hosted history.

## 7. Choosing providers and RPCs in the app

The in-app marketplace is a list in settings from which the user picks a feed provider and,
separately, a node RPC, plus presets that pick both at once. A preset is a convenience and never
links the two choices.

The first list is curated, in the same way as Seedit's default communities in
[lists](https://github.com/bitsocialnet/lists); a signed registry can replace it later. A user can
always enter an address that is not on the list. Being listed is not an endorsement.

Each provider entry shows what its manifest declares: operator, algorithms, the highest consent
level it uses, whether it trains on user data, whether its code is published, its coverage, and a
price if it charges. RPC entries show operator, logging policy, and price. The list is ordered
neutrally, for example alphabetically or shuffled, and marks the default as the default; it does not
rank entries by commercial arrangement.

Switching is one action. It starts the new provider at Off, offers deletion at the old provider, and
changes nothing in the account, its subscriptions, or the node. Payment is out of scope for this
phase. A paid provider authenticates at the service layer, as DECISION.md requires, without touching
the user's protocol identity.

The list lives in Seedit's settings first. Whether it, the consent record, and the interaction log
move into bitsocial-react-hooks depends on a second client needing them.

## 8. Forge hosting

Forge runs the provider as its own service with its own endpoint, on the same infrastructure as
Forge RPC. Its candidates come from an indexer covering Forge's default communities, and later from
the profiles Forge hosts, subject to the open question in DECISION.md about publishing that set.

Seedit's first-run preset then becomes Forge RPC with the Forge provider. Either choice can change
without the other:

| Node RPC | Feed provider | Example |
| --- | --- | --- |
| Forge RPC | Forge provider | The default |
| Forge RPC | Another provider | A user who prefers a different algorithm |
| Own node | Forge provider | A user who self-hosts but likes Forge's ranking |
| Own node | Own or another provider | A user who runs both |

Forge keeps feed data and RPC logs in separate stores and does not join them; joining them would
undo the separation the table describes. The provider holds no keys. Its main liability is hosted
history: retention, deletion, and exposure in a breach. Forge's provider therefore uses no personal
data for `/s/all`, asks for consent when a user first opens Home `best`, and offers the hosted level
only as an explicit opt-in described in its manifest.

Forge hosting is sequenced after Forge RPC's launch.

## 9. Order of work

1. Add `GET /v1/manifest` to the reference provider, ahead of the rest of `v1`. After Forge RPC's
   launch, have Forge host `/s/all` `best`, which involves no personal data.
2. Record impressions and dwell time in Seedit, on the device only, with a control to clear them, and
   compute the summary.
3. Add `POST /v1/skeleton` with context, the consent levels, `coverage.uncovered` and
   `consent_required` to the contract and reference provider. Add `POST /v1/reports` and its
   manifest entry for interleaving.
4. Ship Home `best` at the Subscriptions and Signals levels, with the heuristic scorer and the
   diversity step.
5. Run the interleaving comparison against `hot`.
6. Add the provider and RPC list to Seedit's settings.
7. Add the hosted level at one provider (events, export, deletion) and run the split test against
   `hot`. Train and evaluate a learned scorer once enough users have consented to share data.

Steps 2 and 3 can proceed in parallel. Home `best` stays optional until the split test in step 7
meets the decision rule in section 6.

## Open questions

- Does the summary in section 2 reveal more than users expect when they choose the Signals level?
- Should a provider that receives context at the Subscriptions or Signals level be required to sign a
  statement in its manifest, so a breach of it is attributable?
- Should the Signals level send a seen list, so the provider can fill pages with unseen posts, and
  if so as CIDs, or in a compact form such as a Bloom filter that hides the exact list?
- Should the consent record, the interaction log, and the provider list live in
  bitsocial-react-hooks from the start, so the flagship app does not repeat them?
- Should Forge's first run ask about personalization up front, or only when the user first opens Home
  `best`? This plan assumes the latter.
- What deletion deadline should Forge commit to for hosted history, and does deletion include
  retraining models that used it?
- How can a user delete a hosted history after losing its ID and secret, for example after clearing
  storage or losing the device?
