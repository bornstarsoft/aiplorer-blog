# Aiplorer AI Reset Tracker

## Work State

ACTIVE_WRITER = NONE

- Last AI / WORK-ID: CODEX / AIP-DEC-RESET-DEPLOY; DONE (release preparation).
- HEAD / WIP: based on main at 3871e41; three Codex usage announcements
  and separate Claude, Gemini, and GitHub Copilot usage notes. Other 28 owner
  WIP files excluded from validation.
- QA: PASS 257 Node tests, repository validators, isolated draft and minified
  production Hugo builds, 76 Codex records, eight draft exclusions, 291 legacy
  post URLs, and Playwright checks for the home clock, return badge, banked
  filter, provider jump link, and layout at three widths. The production build
  and validators were rerun for the four-file release. Live QA pending at commit.
- NEXT_SINGLE_TASK: verify the production home clock and tracker provider notes
  after the Git-triggered Cloudflare Pages deployment.
- BLOCKER / Owner approval: Owner authorized committing and deploying only the
  four reset-tracker files. Web GitHub exception applies.


## Purpose

The Codex Reset Pulse gives visitors a repeat-use historical utility without
asking for an AI account login, browser session, API key, or usage history.

### Return Visit Check (October 23)

- Home keeps the existing reset link and elapsed clock. A small unseen-record
  label appears only after a visitor has explicitly saved a history check on
  the tracker and records have since been added or revised. No new home section.
- The tracker separates usage, credit, combined and unclassified counts. A
  combined event counts once. No account balance or reset prediction is inferred.
- `Mark history checked` saves announcement URL, timestamp and kind fingerprints
  plus a local check timestamp in `aiplorer-reset-seen-v1`. Merely visiting a page
  never marks anything checked. First visits do not label all history as new.
- Added historical records and classification/time corrections are detectable;
  a timestamp-only cutoff would miss those. Older cached pages preserve newer
  saved keys when checked. Removed records are not counted as additions.
- `Forget saved check` removes only this feature's state. No account, server
  storage, background polling, notification or cross-device sync is introduced.
  Storage failures leave public history usable. Other tabs and back navigation
  refresh the indicator. Existing saved-tool/read state is untouched.
- This release includes the already verified October 20 announcement below.
  Its manual source-check date is retained; October 23 is a feature-release date,
  not a new source review or claim that no later resets occurred.

It keeps two concepts separate:

- Public provider incident status.
- A source-linked history of public or exceptional reset announcements.

The page does not forecast reset events or infer a visitor's account schedule.
The earlier manual timestamp form and local countdown were removed because they
served a different task and reduced the visibility of the historical data.

## Public Codex History

`data/codex_reset_history.json` contains a manually checked snapshot of 76
public Codex reset/credit announcements observed between September 17, 2025 and
December 25, 2026 UTC (December 26 KST), rechecked on December 26, 2026 KST. Each row stores the UTC announcement
timestamp, source X post URL, and an explicit `kind`. The seed was checked
against `https://codex-resets.com/`, which states
that it collects posts from `@thsottiaux` and is not affiliated with OpenAI.

When a reset is observed before its public confirmation reply appears, the
timestamp follows the archive's displayed UTC event time and the source URL
points to the confirming public record. This applies to the August 25, 2026
entry and keeps elapsed-time statistics aligned with the observed reset rather
than the later reply time.

The August 28, 2026 source cross-check replaced the August 21 23:40 UTC
follow-up record with the new August 27 reset. The source archive no longer
classifies that banked-reset availability follow-up as a separate event, so the
snapshot remained at 47 records at that check. This is a documented source
correction rather than an unpublished deletion.

The records are labeled as announcement observations rather than official
OpenAI reset telemetry. Announcement scope is not uniform: source posts can
refer to full, partial, banked, or incoming resets. Aiplorer therefore does not
present the event count as a count of identical account resets.

The source can also show a separate reset-watch signal for a possible future
event. Aiplorer excludes those signals until they appear in the confirmed reset
announcement log; they are not added as forecasts or event records.

### December 26 Check: Three Codex Usage Records and Claude Holiday Terms

- Checked at 2026-12-26T12:18:58Z (21:18:58 KST). The
  [Codex Resets API](https://codex-resets.com/api/v1/resets?limit=100)
  returned 79 records at 12:15:09.180 UTC, with no further page. All 73
  previously tracked URLs and timestamps match. Three older pre-completion
  October observations remain excluded.
- Three rollout reports match the UTC publication times and source URLs in the
  [December cross-check](https://retroaitracker.com/codex/resets/2026-12).
  Direct X retrieval did not expose the posts; the linked post IDs independently
  match the archive timestamps to the second.
  - [December 25, 22:49:48 UTC](https://x.com/thsottiaux/status/2136595292728484104)
    (December 26, 07:49:48 KST): first holiday rollout reported as largely
    complete. The same post's second-reset announcement is not a second event.
  - [December 19, 22:21:11 UTC](https://x.com/thsottiaux/status/2134413765903069224)
    (December 20, 07:21:11 KST): usage reset reported.
  - [December 12, 04:09:55 UTC](https://x.com/thsottiaux/status/2131602423676641488)
    (December 12, 13:09:55 KST): usage reset reported.
- Total: 76 records (59 usage, 13 banked, 2 both, 2 unclassified). No additional
  Codex banked announcement or second holiday rollout completion was verified.
- [Anthropic's official holiday terms](https://support.claude.com/en/articles/19096155-holiday-2026-usage-promotion)
  distinguish the manual reset, which expired December 25 at 07:59 UTC,
  from the reduced usage counting for eligible plans through January 4, 2027
  at 00:00 UTC. The latter is not a reset and does not apply to API usage or
  usage credits. Neither goes into Codex history or its return-visit counts.
- [Gemini's limits](https://support.google.com/gemini/answer/16275805?hl=en)
  and [GitHub Copilot's monthly credits](https://docs.github.com/en/copilot/concepts/billing-and-usage/individuals/billing)
  are documented as normal refresh rules only, not as special reset events.

### December 3 Check: Two Usage Completions and Three Banked Records

- Checked at 2026-12-03T08:12:11Z (17:12:11 KST). The
  [Codex Resets API](https://codex-resets.com/api/v1/resets?limit=100)
  returned 76 rows at 08:06:54.700 UTC with no further page. All 68 prior
  Aiplorer source URLs and timestamps match. Three previously excluded
  October `observed` rows still have pre-completion source links.
- Direct X page metadata matched the archive's time and wording for
  all five additions. The timestamps below are public post times, not
  individual account delivery times.
  - December 3, 07:47:17 UTC (16:47:17 KST): [usage reset completion](https://x.com/thsottiaux/status/2128395632465576043).
  - December 2, 04:44:12 UTC (13:44:12 KST): [previous usage reset completion](https://x.com/thsottiaux/status/2127987172976529572).
    Its forward-looking notice is not a separate event.
  - November 26, 07:26:16 UTC (16:26:16 KST): [banked reset activation](https://x.com/thsottiaux/status/2125853628250599730).
  - November 24, 18:43:21 UTC (November 25, 03:43:21 KST): [ChatGPT Business banked reset announcement](https://x.com/thsottiaux/status/2125299248782778588).
  - November 12, 21:59:39 UTC (November 13, 06:59:39 KST): [banked reset activation announcement](https://x.com/thsottiaux/status/2120999993079451919).
- Total: 73 records (56 usage, 13 banked, 2 both, 2 unclassified).
  Only the two completion announcements affect the usage timeline.
  [OpenAI's reset guide](https://help.openai.com/en/articles/20001498-how-resets-work-in-codex)
  distinguishes automatic resets, banked resets, and scheduled refreshes.
  No account eligibility, expiry, personal usage, or prediction is inferred.
- This release also adds a reviewed Loom AI profile to Productivity Tools.
  [Atlassian's chapter and summary guide](https://support.atlassian.com/loom/docs/how-auto-titles-summaries-and-chapters-work/),
  [sharing settings](https://support.atlassian.com/loom/docs/use-looms-privacy-settings/),
  [pricing](https://www.loom.com/pricing), and
  [privacy](https://www.atlassian.com/legal/privacy-policy) were checked.
  The editorial example checks the spoken difference between a tentative
  proposal and an approved decision. No vendor session was run.

### November 10 Check: Two Banked Announcements Added

- Checked at 2026-11-10T05:18:31Z (14:18:31 KST).
- The Codex Resets API (`/api/v1/resets?limit=100`) snapshot generated at
  05:17:05.533Z returned 71 rows with no further page. All 66 previous
  Aiplorer records match their source URLs and timestamps. Of the five
  unmatched rows, three are the previously excluded October 22, 23 and 26
  observations linked to pre-completion notices.
- Added two `banked` records. Direct X metadata confirmed both banked labels
  and their publication timestamps:
  - https://x.com/thsottiaux/status/2116692529970311254 at
    2026-11-01T00:43:20.000Z (November 1, 09:43:20 KST).
  - https://x.com/thsottiaux/status/2117035794678546764 at
    2026-11-01T23:27:20.000Z (November 2, 08:27:20 KST).
- LunarWerx's API snapshot at 05:10:29.530Z reports 70 observations and uses
  other times for the late-October/early-November records. Its latest linked
  post is a request for a banked reset, not a third credit announcement.
  Do not merge those observation times or totals with this history.
- Total: 68 records (54 usage, 10 banked, 2 both, 2 unclassified).
  No new usage reset verified; latest usage stays October 28 at 06:29:38 UTC.
  The banked announcement clock uses the newer post. No account eligibility,
  credit balance, expiry or precise delivery time is inferred.

### October 28 Check: One Completion Announcement Added

- Checked at 2026-10-28T06:40:15Z (15:40:15 KST).
- `https://codex-resets.com/api/v1/resets?limit=100`, generated at
  2026-10-28T06:36:56.408Z, returned 69 entries with no further page. Compared
  with Aiplorer's 65 records: four unmatched source URLs, no removed records
  and no timestamp changes. Three unmatched rows are the previously excluded
  `observed` entries for October 22, 23 and 26; do not import them as completed
  announcements or copy the source total.
- Added only https://x.com/thsottiaux/status/2115330127886463244, published at
  2026-10-28T06:29:38.000Z (15:29:38 KST), classified `usage`. The archive
  labels it `regular` / `x_post`. Direct X fetch returned 200, with completion
  wording in its title/description and matching `article:published_time`.
  Its embedded source is https://x.com/thsottiaux/status/2115273253711409208,
  an earlier arrival-deadline notice at 02:43:38 UTC. Count the completion once,
  not the deadline as another event. Web retrieval returned 403; direct fetch
  supplied the source metadata.
- Rechecked the three earlier unmatched X links: the October 22/23 links still
  describe future deadlines, and October 26 is an announcement rather than
  completion confirmation. No precise account delivery time is inferred.
- The archive homepage retrieved by web search still showed 68 records and a
  scheduled notice. Prefer the newer API response plus direct completion-post
  verification, not the stale aggregate homepage, for this addition.
- LunarWerx API, generated at 2026-10-28T06:30:29.151Z, remains at 64 records,
  latest observation October 23 at 17:42:26 UTC without a source link. Do not
  merge its observation timestamps or totals with Aiplorer's announcement series.
- No new banked-credit grant verified. Latest remains October 8 at 03:44:55
  UTC. Counts: 54 usage, 8 banked, 2 both, 2 unclassified; total 66.
  Usage-inclusive 56, credit-inclusive 10. All previous 65 records unchanged.
- History, completion notice and this document only. Home uses the same history
  for elapsed time and event fingerprints; no home layout or visitor-storage
  changes. No forecast, account eligibility or credit quantity/expiry claim.

### October 26 Check: New Announcement, Completion Not Yet Verified

- Checked at 2026-10-26T06:14:30Z (15:14:30 KST).
- `https://codex-resets.com/api/v1/resets?limit=100`, generated at
  2026-10-26T06:11:06.719Z, still returns 67 entries with no further page.
  All 65 Aiplorer records remain present with unchanged timestamps. The only
  two unmatched URLs are the scheduled links excluded in the October 25 check;
  neither is a newly confirmed completion.
- The archive homepage displays a new scheduled reset, linked to
  https://x.com/thsottiaux/status/2114588174249071102. Direct X fetch returned
  200 and a new reset announcement in the title/description, published at
  2026-10-26T05:21:22.000Z (14:21:22 KST). It does not confirm completed
  propagation. Web retrieval returned 403; direct response metadata was read.
- The archive displayed a 07:00 UTC target. This is a scheduled target, not
  an observed completion, countdown to publish, or guaranteed account delivery.
  Do not create an event when the target passes without further confirmation.
- Rechecked the previous completion post, October 25 at 06:06:16 UTC, and the
  two excluded scheduled posts directly: metadata still supports the same
  classifications. No new banked-credit grant verified.
- LunarWerx API, generated at 2026-10-26T06:10:36.512Z, still reports 64
  observations and latest October 23 at 17:42:26 UTC without a source link.
  Do not merge its observations or totals into the announcement history.
- All 65 event records retained unchanged: 53 usage, 8 banked, 2 both,
  2 unclassified. Usage-inclusive 55, credit-inclusive 10. Latest usage remains
  October 25, 06:06:16 UTC; latest banked grant October 8, 03:44:55 UTC.
- Updated source-check timestamp, pending public notice and this document
  only. Home elapsed time and saved event fingerprints must not reset or show
  a false new-record badge. No forecast or entitlement claim.

#### Post-Target Recheck

- Rechecked at 2026-10-26T08:46:45Z (17:46:45 KST), after the initial scoped
  update deployed successfully as ab2b3ff. The latest archive response was
  generated at 08:42:02.234Z and has 68 rows: a new `observed` row uses
  07:00:00 UTC and the same announcement URL, 2114588174249071102.
- Direct X metadata still contains the original announcement, published at
  05:21:22 UTC, not a new propagation-complete statement. The observation's
  round-hour timestamp is not verified as a completion time. Keep it out of
  the event series rather than implying a second completed reset.
- LunarWerx response generated at 08:40:33.118Z remains at 64 observations,
  latest October 23 at 17:42:26 UTC. No independent completion or new credit
  grant was verified. All 65 events remain unchanged.
- Refreshed the public notice to distinguish the archive observation from a
  confirmed completion and advanced the checked timestamp only.
- Final isolated QA PASS: minified production build, 156 tests, history
  validator/self-test, identical 65 events, both rendered check timestamps,
  eight draft exclusions, 291 legacy post URLs and sitemap XML. Initial
  live verification passed; verify the rechecked notice after this follow-up
  commit deploys. No owner WIP included.

### October 25 Check: One Verified Completion, Two Scheduled Links Excluded

- Checked at 2026-10-25T10:18:20Z (19:18:20 KST).
- `https://codex-resets.com/api/v1/resets?limit=100`, generated at
  2026-10-25T10:17:12.785Z, returned 67 entries with no further page. Compared
  with the previous 64 records: three new source URLs, no removals or timestamp
  changes. Do not copy the source total directly into Aiplorer.
- Added only https://x.com/thsottiaux/status/2114237083652882932, at
  2026-10-25T06:06:16.000Z (15:06:16 KST), classified `usage`. The archive
  labels it `regular` / `x_post`. Direct X fetch returned 200 with completion
  wording in the title and description, and matching `article:published_time`.
  The web search retrieval path returned 403; direct fetch supplied the source
  metadata. This verifies an announcement, not private account delivery.
- Excluded the archive's two new `observed` rows at October 22 and 23, 17:00
  UTC. Their linked posts are
  https://x.com/thsottiaux/status/2113162413008884099 and
  https://x.com/thsottiaux/status/2113492502355562875. Direct X descriptions
  still describe a future arrival deadline, not completion. Do not promote
  those scheduled times to completed events or count them again with the
  completion notice. They remain unverified as separate resets.
- LunarWerx's public API, generated at 2026-10-25T10:15:30.510Z, reports
  64 records and its latest observation at October 23, 17:42:26 UTC without an
  announcement link. It has not caught up with this completion announcement;
  keep its observation timestamps and totals separate from our series.
- No new banked-credit grant verified. Latest remains October 8 at 03:44:55
  UTC. Counts: 53 usage, 8 banked, 2 both, 2 unclassified; total 65.
  Usage-inclusive 55, credit-inclusive 10. The previous 64 event records are
  unchanged. No prediction, account eligibility, grant quantity or expiry claim.
- Updated history, tracker notice and this document only. Home uses the shared
  history, so its elapsed clock and unseen-record state receive the same update
  without new home sections or manual changes to visitor storage.

### October 23 Check: Pending Notice, No New Completed Record

- Checked at 2026-10-22T23:12:25Z (October 23, 08:12:25 KST).
- `https://codex-resets.com/api/v1/resets?limit=100`, generated at
  2026-10-22T23:08:40.426Z, returns 64 records and no further page.
  Compared with the existing history: zero additions, zero removed source URLs,
  zero timestamp changes. Existing classifications and all event bytes retained.
- The archive homepage separately displays a scheduled-reset notice awaiting
  confirmation, linking to https://x.com/thsottiaux/status/2113162413008884099.
  Direct X access returned 403. Do not treat the scheduled deadline as an
  observed completion time or infer that delivery has occurred because it passed.
- `https://codex.lunarwerx.com/api/v1/resets?limit=5&offset=0`, generated at
  2026-10-22T23:05:33.644Z, still lists October 20 at 06:33:56 UTC as its latest
  observation, with no announcement link, and 63 total records. Its times and
  totals remain separate from our announcement-based series.
- Official context checked at
  https://help.openai.com/en/articles/20001498-how-resets-work-in-codex:
  a banked grant is not a usage refresh; scheduled allowance refreshes and
  promotional resets differ. A changed allowance alone cannot identify which
  global reset applied. This guidance does not confirm a new public event.
- Keep latest recorded usage at October 20 06:33:48 UTC and latest banked grant
  at October 8 03:44:55 UTC. Counts unchanged: 52 usage, 8 banked, 2 both,
  2 unclassified (64 total). No prediction or universal eligibility claim.
- Updated snapshot check time and public pending notice only; no event was
  created. Home elapsed time and return-visit event fingerprints must not reset.
  Tracker lastmod follows the UTC check date, consistent with the existing
  updater; the public notice includes both UTC and KST.

### October 20 Check: Usage Reset Announcement

- Checked `https://codex-resets.com/` and its public API
  `https://codex-resets.com/api/v1/resets?limit=100`, generated at
  2026-10-20T07:59:46.312Z: 64 rows, no further page. One addition, no removed
  source URLs and no timestamp changes to the existing 63 records.
- Added October 20 at 06:33:48 UTC (15:33:48 KST), linked to
  https://x.com/thsottiaux/status/2112432076767289678. The archive classifies
  it as `regular`, mapped to `usage`; its mirrored post reports a reset.
- LunarWerx's public endpoint
  `https://codex.lunarwerx.com/api/v1/resets?limit=5&offset=0`, generated at
  2026-10-20T07:55:50.036Z, shows a nearby observation at 06:33:56 UTC with
  no announcement link and 63 total records. Kept this site's existing
  announcement-based series; did not merge totals or add a duplicate.
- Direct X access returned 403. This is an archive-backed announcement,
  not independently verified X content or account-level telemetry.
- No new banked-credit record. Latest recorded grant remains October 8 at
  03:44:55 UTC. Counts: 52 usage, 8 banked, 2 both, 2 unclassified;
  usage-inclusive 54, credit-inclusive 10, total 64.
- Updated the history, public notice and source-check time only. No forecast,
  entitlement guarantee, draft publication, commit or deployment is part of
  this update request. Other owner WIP is excluded.

### October 18 Check: Two Usage Reset Announcements

- Checked `https://codex-resets.com/` and its public API
  `https://codex-resets.com/api/v1/resets?limit=100`, generated at
  2026-10-17T22:52:40.319Z: 63 rows, no further page. Two additions; no removed
  source URLs or timestamp changes to the existing 61 records.
- Added October 17 at 21:12:21 UTC (October 18 at 06:12:21 KST), linked to
  https://x.com/thsottiaux/status/2111566005684289735, and October 15 at
  06:28:13 UTC (15:28:13 KST), linked to
  https://x.com/thsottiaux/status/2110618732666257557.
  Both are classified `regular` by the archive, mapped to `usage` here.
- LunarWerx public API, generated at 2026-10-17T22:46:00.369Z, has earlier
  observations at October 17 20:40:55 and October 15 06:13:54 UTC with no
  announcement links in those rows, and 62 total records. Do not merge its
  total or substitute its observation times for this announcement series.
- Direct access to both X posts returned 403. The archived completion replies
  are brief; classification relies on the archive, not independent X access
  or private account telemetry. No claim of universal account eligibility.
- No new banked-credit record in this snapshot. Latest recorded banked grant
  remains October 8 at 03:44:55 UTC. Counts: 51 usage, 8 banked, 2 both,
  2 unclassified; usage-inclusive 53, credit-inclusive 10, total 63.
- Source-check timestamp is UTC; the notice also gives KST to avoid confusing
  October 17 UTC with the user's October 18 local date. No forecast added.
- Keep front matter lastmod on the UTC check date (October 17), consistent with
  the refresh script. Using October 18 while the build clock is still October
  17 UTC excluded this page as future content in validation; corrected without
  enabling future content or changing site configuration.

### October 13 Check: Three Usage Resets And One Credit Grant

- Compared the public archive and
  `https://codex-resets.com/api/v1/resets?limit=100` (generated at
  2026-10-13T05:32:34.529Z). It returned 61 records: four additions, no removed
  source URLs and no timestamp changes to the existing 57 records.
- Added the following announcement timestamps and classifications:

| UTC announcement | KST | Kind | Source post |
| --- | --- | --- | --- |
| Oct 7, 03:35:09 | Oct 7, 12:35:09 | usage | https://x.com/thsottiaux/status/2107676072871600470 |
| Oct 8, 03:44:55 | Oct 8, 12:44:55 | banked | https://x.com/thsottiaux/status/2108040921044639779 |
| Oct 11, 04:01:09 | Oct 11, 13:01:09 | usage | https://x.com/thsottiaux/status/2109132167112782291 |
| Oct 13, 05:06:06 | Oct 13, 14:06:06 | usage | https://x.com/thsottiaux/status/2109873287853707513 |

- The October 7 announcement resolves the previous pending observation. The
  earlier observer timestamp is not added as a second event. The October 8
  completion is classified as banked by the archive; LunarWerx's history API
  also links the preceding credit-grant announcement at
  `https://x.com/thsottiaux/status/2107913674593644711`. The grant and its
  completion are counted once.
- Cross-checked `https://codex.lunarwerx.com/api/v1/resets?limit=5&offset=0`
  (generated at 2026-10-13T05:30:32.991Z). It uses earlier observation times
  and has a different total of 60. Kept Aiplorer's announcement-based series;
  did not combine its totals or substitute observation times.
- Direct X fetches for the four new records and the credit-grant context
  returned 403. These additions rely on archived announcements and API
  classifications, not independent direct-X verification or account telemetry.
- Counts: 49 usage, 8 banked, 2 both, 2 unclassified; 61 total. Usage statistics
  include 51 records and credit statistics 10. Refreshed the public notice and
  check time; no account eligibility, quantity, expiry or prediction claims.

### October 7 Check: New Observation, Confirmation Pending

- Reviewed `https://codex-resets.com/` and its public API at
  `https://codex-resets.com/api/v1/resets?limit=100`. The API response was
  generated October 7 at 03:30:46.896 UTC and still returned 57 records.
  No new source URLs were found; the latest completion announcement remains
  October 2 at 21:18:48 UTC (October 3 at 06:18:48 KST).
- The archive's separate reset-watch panel links to recent replies at
  `https://x.com/thsottiaux/status/2107578625419866469` and
  `https://x.com/thsottiaux/status/2107592473048715573`. The mirrored wording
  discusses a possible reset, not completion or a confirmed banked-credit
  grant. Neither is added to the event history or interval statistics.
- The independent history endpoint
  `https://codex.lunarwerx.com/api/v1/resets?limit=5&offset=0` returned a newer
  observation at October 7, 03:30:06 UTC (12:30:06 KST), with `announcement:
  null`, in a snapshot generated at 03:32:11.929 UTC. It exposes no announcement
  URL or event type for that observation. This is secondary evidence of a
  possible new event, not enough to distinguish usage from banked credits.
- A fresh Codex Resets API response generated at 03:34:00.515 UTC still had
  57 records and the October 2 latest announcement. Direct X access returned
  403; independent official completion confirmation remains unavailable.
- Displayed the newer observation as confirmation pending in the public notice,
  with a link to its API evidence. It is deliberately excluded from history,
  clocks and statistics until its source and classification can be checked.
- Refreshed the snapshot check time and public notice only. All 57 event rows,
  event types and latest-reset timestamps are unchanged. Visitors should check
  their own Usage page; no predictions, account access or credit redemption
  were performed. Unrelated in-progress content and protected drafts were left
  untouched.

### October 3 KST Check: Usage Reset Completion

- Added the October 2, 2026 21:18:48 UTC usage-reset completion announcement
  (October 3 at 06:18:48 KST), linked to
  `https://x.com/thsottiaux/status/2106131810921136451`.
- The archive and `https://codex-resets.com/api/v1/resets?limit=100` agree on
  the timestamp and completion wording. The API returns 57 records with no
  further page, one new record, no removed records and no timestamp changes
  to the previous 56 entries. It identifies the new record as `regular`;
  Aiplorer maps it to `usage`, not a banked-credit grant.
- Counts are 46 usage, 7 banked, 2 both and 2 unclassified. The usage view
  includes 48 entries; the credit view stays at 9. The latest credit observation
  remains September 29 at 19:00 UTC, with its archive-based evidence caveat.
- Updated the public notice and latest history clocks for the usage reset.
  This timestamp records a completion announcement, not verified delivery time
  for each account. No eligibility, quantity or expiration claims were added.
- Direct X access was unavailable; the event was checked through the secondary
  archive and API. The official weekly product update did not independently
  confirm this reset. No account access or credit redemption was performed.

### September 30 Check: Completion And Observed Reset Credit

- The archive and `https://codex-resets.com/api/v1/resets?limit=100` now contain
  56 records and no further page. The existing 54 source URLs and timestamps
  are unchanged. Added two records, retaining their distinct event types.
- `usage`: September 26 at 18:17:54 UTC (September 27 at 03:17:54 KST), linked
  to `https://x.com/thsottiaux/status/2103911959544610829`. The archived text
  states that reset propagation completed. This closes the September 26
  pending notice; the earlier promise is not counted as a second event.
- `banked`: September 29 at 19:00:00 UTC (September 30 at 04:00 KST), linked
  to `https://x.com/thsottiaux/status/2105120226027450685`. The API identifies
  this as `observed-20260929T190000Z`, source type `observed`, reset type
  `banked`; the public page also labels it a banked reset. This is the archive's
  observation time, not the short reply's publication time or a verified
  universal delivery time. The reply text alone does not establish the grant.
- Direct X pages could not be fetched. The official changelog did not provide
  event confirmation. Classification of the newest observation relies on the
  secondary archive, not independent official verification. A visible notice
  discloses this limitation; no quantity, eligibility or expiration is inferred.
- Counts are 45 usage, 7 banked, 2 both and 2 unclassified, 56 total. The usage
  view includes 47 records and the credit view 9, with `both` in each view.
  Homepage and tracker clocks follow the latest observed credit; the latest
  usage-only record remains separately dated September 26 UTC.
- Replaced the obsolete completion-pending notice with the observation caveat.
  Existing records, protected drafts and unrelated content remain unchanged.

### September 26 Check: Usage Reset Announced, Completion Unconfirmed

- The public archive lists a scheduled usage reset, with timing still to be
  announced, linked to `https://x.com/thsottiaux/status/2103637477760311522`.
  The text mirrored at `https://ai-resets.com/` and
  `https://zamantika.com/en/profile/thsottiaux` describes an upcoming usage
  reset for paid Codex and ChatGPT Work users after a service disruption.
  It does not announce a new banked reset grant.
- Direct X access returned 403. The official changelog did not establish a
  completed reset. Mirrors corroborate the announcement wording, not account
  delivery or a completion timestamp. Relative mirror times were not converted
  into an invented event time.
- The public API returned 54 records, no further page, no new entries and no
  timestamp changes. All existing events and classifications remain unchanged;
  only the checked timestamp and page lastmod were refreshed.
- An optional `resetNotice` in the tracker front matter displays the dated
  announcement status above the historical clock. It is separate from the
  dataset, counts, graphs and elapsed clocks. No prediction was added.
- On the next check, remove or revise this notice. Add a history event only
  after a source-backed record is available, and avoid counting the pending
  announcement and its later confirmation as two resets. This check does not
  rule out a reset already reaching an individual account.

### September 24 Check: September 23 KST Reset Credit

- Added one `banked` announcement at September 22, 2026 18:23:37 UTC:
  September 23 at 03:23:37 KST, or September 22 at 11:23:37 PDT.
  Original post: `https://x.com/thsottiaux/status/2102463847714247142`.
- The public archive and `https://codex-resets.com/api/v1/resets?limit=100`
  agree on the timestamp and explicitly describe a saved reset grant for Plus,
  Pro and Business alongside the Sol/Luna release. The API contains 54 records
  with no further page; all previous 53 source URLs and timestamps match.
- This is a credit-grant announcement, not an automatic usage refill. Counts
  are now 44 usage, 6 banked, 2 both and 2 unclassified. The credit view contains
  8 announcements including `both`; the usage view remains at 46. Latest usage
  reset remains September 12 at 08:09:17 UTC. Counts describe announcements,
  not the number of credits available in any account.
- Direct X access returned 403. Event evidence is the secondary archive/API,
  with the original source link retained. The official banked-reset Help
  Center page was checked for the distinction between saved and automatic
  resets, but did not independently confirm this September 22 grant. No exact
  account delivery time, expiration or individual eligibility is asserted.
- The recorded time is the announcement time, not confirmation that every
  account received the credit then. Users should check Settings > Usage for
  their own available reset and expiration. No forecast or automatic
  redemption was added.

### September 12 Update

- Added the September 12, 2026 08:09:17 UTC usage reset announcement
  (17:09:17 in Korea), linked to
  `https://x.com/thsottiaux/status/2098685367058612394`.
- The public archive and `https://codex-resets.com/api/v1/resets?limit=100`
  agree on the new record. All previous 52 source URLs and timestamps are
  unchanged; the API reports no further pages.
- The archived confirmation says the reset propagated. This is classified as
  `usage`, not a saved reset-credit grant. Current counts are 44 usage, 5 banked,
  2 both, and 2 unclassified announcements. No new credit grant was found.
- Direct X access returned 403 during this check. This update relies on the
  secondary archive/API and retains the original source link; it does not
  independently verify delivery to any individual account.

### September 9 Classification Review

Reviewed all 52 entries in `https://codex-resets.com/api/v1/resets?limit=100`
(pagination reports no further pages) against the public announcement archive.
Direct X pages can restrict automated review; record text and timestamps were
also checked in the archive and its public API. This is a secondary-source
snapshot, not independently verified account delivery.

The mutually exclusive categories are:

| kind | Meaning | Announcements |
| --- | --- | ---: |
| usage | Usage refill announcement, including an announced rollout | 43 |
| banked | Saved reset credit announcement only | 5 |
| both | Usage refill and saved credit in the same announcement | 2 |
| unclassified | Existing record retained, but text insufficient to identify type | 2 |

Credit-bearing records (UTC announcement dates):

| Date | kind | Original post |
| --- | --- | --- |
| 2026-09-05 | banked | https://x.com/thsottiaux/status/2096035437299237298 |
| 2026-09-03 | banked | https://x.com/thsottiaux/status/2095651088502591861 |
| 2026-08-21 | banked | https://x.com/thsottiaux/status/2090766694897619318 |
| 2026-07-13 | banked | https://x.com/thsottiaux/status/2076735790567338203 |
| 2026-07-12 | banked | https://x.com/thsottiaux/status/2076418567143408112 |
| 2026-06-29 | both | https://x.com/thsottiaux/status/2071740419030053227 |
| 2026-06-18 | both | https://x.com/thsottiaux/status/2067399435009622521 |

The July 12/13 API entries say `regular`, but their text explicitly grants
banked credits. June 18/29 describe both actions. June 28 mentions existing
banked balances but announces only a usage refill; it is not a new credit grant.
The short August 11 and August 25 replies remain `unclassified` pending fuller
context. No existing timestamp or source link was removed or changed.

September 3/5 UTC describe upcoming credit delivery; timestamps record the
posts, not completed account crediting. Their Pacific offer dates are September
3/4. A recurring eligibility promise is one announcement, not a generated event
for every subsequent day. Credit counts are not per-account quantities or
universally available grants.

The page shows disjoint category totals, latest elapsed times, and medians of
consecutive announcements within each category. A separate credit table includes
`banked` and `both` once each (7 announcements); its gaps use that combined credit
series. Homepage wording follows the latest
event type, so a banked grant is not presented as an automatic refill.

### Type Views For Charts And Timeline

The All / Usage resets / Reset credits controls apply to the activity strip,
window statistics, hourly and weekday charts, recent intervals, and detailed
timeline. Usage includes `usage` and `both` (45 records); credits include `banked`
and `both` (7). All includes every record once (52), including unclassified
records. The two specific views overlap at `both` and must not be added together
as an overall event total. The four overview cards remain disjoint categories.

The latest announcement clock, overview cards and dedicated credit table remain
global. All rolling windows end at the same latest overall announcement timestamp,
so changing views does not silently change the comparison period. The activity
strip applies the same rolling cutoff as its event count, including the partial
UTC date at the start. Calendar colors and text tooltips identify event types.

The hourly chart keeps 24 fixed UTC buckets; switching time zones changes labels
only, while switching type views recalculates counts. The axis reference date
remains the latest overall announcement. The selected time zone survives type
changes. Missing intervals display Unavailable rather than a misleading zero.
Timeline expansion resets on type changes and exposes only matching records.
Controls are hidden without JavaScript; the complete static timeline remains.

Source rechecked on September 9 at 12:09 UTC: 52 public API entries and no
further page. One source-backed event was added: the reset observed on September
8 at 01:56 UTC, linked to the later public confirmation that usage had been reset
for everyone. OpenAI's current help guidance independently identifies this as
the September 7 Pacific-time automatic global reset. It is classified as
`usage`, not `banked`, and no prediction was added.

### Scheduled, Automatic And Banked Resets

The page now distinguishes three experiences that can all look like a reset in
an account usage meter:

- A scheduled weekly account window can reset at the time shown for that
  account. It is account-specific and is not a public announcement record.
- An automatic public reset is applied directly to the eligible limits covered
  by its announcement and is recorded as `usage` when confirmed.
- A banked reset is stored on an eligible account for later redemption and is
  recorded as `banked`; an announcement that also refreshes limits is `both`.

This distinction follows OpenAI Help Center guidance in
`https://help.openai.com/en/articles/20001498-how-banked-codex-resets-work`.
That official page also confirms banked resets for eligible existing accounts
on September 3 and September 4, 2026. Those Pacific dates correspond to the two
newest UTC public announcement records already present in this snapshot:
September 3 at 23:12 UTC and September 5 at 00:39 UTC. The help page confirms
the event type and offer dates; the retained X links remain the sources for the
announcement timestamps.

The same official guidance confirms that the September 7 Pacific-time event was
an automatic global reset for eligible Plus, Pro and Business usage. The dataset
uses the archive's September 8 01:56 UTC observed-event time and links to the
later confirming post. It did not create another saved reset, so the event
appears only in the usage-reset history.

Banked resets are separate from purchased usage credits. Eligibility,
delivery, affected limits and expiration can vary. The public page directs
visitors to their own Settings > Usage view for account-specific state and does
not ingest or display private account usage. A personal scheduled reset seen
after the latest public announcement is therefore not added to the global
history without a source-backed public reset announcement.

### Date Inspection And Check Timestamp

The 30-day activity strip now opens a date-specific record list on click or tap.
Rows show the announcement type, UTC clock time, full browser-local date/time,
and the original record link. The list uses exactly the same filtered events
and rolling cutoff as the calendar count. The first, partial UTC date carries
its cutoff time; a zero means no recorded announcements in that view, not proof
that no account reset happened.

The latest date is selected initially and kept visible in the horizontally
scrollable strip, including on mobile and after resizing. Dates have a single
keyboard tab stop with Left/Right and Home/End navigation. Mobile date targets
are at least 44px wide. Changing announcement type preserves the selected date
and recalculates its records. Distinct types on the same day are marked Multiple
types rather than misrepresented as a single Reset + credit announcement.

The elapsed-clock label no longer says only Live. Beside it, Records checked
shows the saved `snapshotAt` in browser-local time and its elapsed age. This
does not fetch new history or advance the snapshot timestamp. A device clock
earlier than the snapshot gets an explicit clock warning instead of a false
just-checked message. Without JavaScript, the UTC check timestamp and complete
static timeline remain available, and date-inspection controls stay hidden.

This interface update does not add or reclassify events, refresh source
verification, access accounts, or enable automatic history updates.

The public page presents the snapshot as the Aiplorer Reset Pulse. The default
view favors fast comparison over a wall of metric cards:

- Live elapsed time since the latest observed announcement.
- A 30-day UTC activity strip with one cell per calendar day.
- Latest interval, 30-day median, and full-history median on a shared visual
  scale.
- A compact 30-day, 90-day, and full-history comparison table.
- A fixed 24-hour UTC distribution whose axis labels can shift to the visitor's
  browser time, Los Angeles time, or UTC without changing bar heights. The Los
  Angeles axis uses the PST or PDT offset active on the latest record date.
- A live vertical marker showing the current moment on the selected time axis.
- A compact homepage pulse showing elapsed time, the latest observed timestamp,
  record count, and a direct path to the full tracker.
- A source-linked event timeline.

The latest 14 intervals, UTC weekday distribution, six-hour time-band
distribution, event timeline, and provenance notes remain available in one
collapsed detail section. This keeps the first read concise while preserving
deeper inspection for visitors who need it. Original record links use compact
icon controls rather than a repeated visible Source label.

The median is emphasized because the history contains long gaps and a recent
higher-frequency period. The recent-versus-full comparison is descriptive and
no metric is labeled as a next-reset estimate.

The hourly view also remains descriptive. It identifies the same strongest
observed six-hour UTC band and relabels that fixed band for the selected time
axis; it does not infer a future reset hour.

## Official Status Data

The page requests the public JSON summaries from:

- `https://status.openai.com/api/v2/status.json`
- `https://status.claude.com/api/v2/status.json`

These APIs describe public service status. They do not provide account quota or
reset data. If either request fails, the page keeps working and directs the
visitor to the official status website.

## Public Entry Points

The tracker is available at `/ai-tools/reset-tracker/`. Lightweight entry links
are included on the homepage, the AI Tools overview, and the reviewed directory
shortcut row. It is a historical utility page rather than a reviewed vendor
page and is not included in reviewed-tool counts or rankings.

## Refresh And Deferred Automation

The history snapshot is not refreshed automatically in this release. The
homepage and tracker display the date represented by `snapshotAt`, so visitors
can distinguish a recently checked snapshot from live account telemetry.

### Daily Manual Refresh

First validate the existing file:

```bash
node scripts/validate-reset-history.mjs
```

Check the source once. If there is no new reset record, preview and then record
the completed check:

```bash
node scripts/update-reset-history.mjs --mark-checked --dry-run
node scripts/update-reset-history.mjs --mark-checked
```

If there is a new record, copy the archive's UTC observed-event time and direct
confirmation or announcement status URL. Preview the change before writing it:

```bash
node scripts/update-reset-history.mjs \
  --at "2026-08-12T00:00:00.000Z" \
  --source "https://x.com/example/status/1234567890" \
  --kind "usage" \
  --dry-run
```

Remove `--dry-run` only after reviewing the preview. The command rejects
missing or invalid kinds, duplicate timestamps, duplicate source URLs, non-status URLs, future event
times relative to the check, and a check time older than the published
snapshot. It also sorts events newest-first, updates `snapshotAt`, keeps
`coverageStartsAt` aligned with the oldest record, and updates the tracker
`lastmod` date.

After either kind of update, run:

```bash
node scripts/validate-reset-history.mjs
hugo --cleanDestinationDir --gc --minify
git diff --check
```

Review the generated tracker and sitemap before committing. Existing records
should remain immutable unless a source correction is documented.

A future public reset-event monitor should use a separate Cloudflare Worker,
scheduled polling, and a small normalized event store. It should distinguish
official events, corroborated public announcements, community reports, and
forecasts. Account pages, private endpoints, credentials, and login-protected
usage views must not be scraped.

Any future forecast should publish its source period, sample size, uncertainty,
generation time, and historical evaluation. It must not claim to predict an
individual visitor's reset window.
