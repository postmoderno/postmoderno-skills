# How X's For You ranking works (evidence)

Sources, in order of trust:

1. **Code**: the open-sourced For You algorithm, [xai-org/x-algorithm](https://github.com/xai-org/x-algorithm/tree/30647a85a20cbdd114169beb9973680c4dc4f401), commit `30647a85a20cbdd114169beb9973680c4dc4f401` (2026-11-14). Paths below are relative to that snapshot. The published defaults can differ from experiments or later production settings.
2. **Statements**: what X staff said publicly, with dates.
3. **Data studies**: large third-party samples (Buffer, Sprout, Metricool). These show correlation, not cause.

Anything not listed here is unknown. Say so rather than fill the gap with folklore.

## Contents

- Scoring
- Time and attention
- Adjustments after scoring
- Threads and replies
- Filters and spam labels
- Links
- Media, hashtags, mentions
- Premium and reputation
- Timing and frequency
- Scheduling tools and the API
- Diagnosing a reach drop
- Do not claim

## Scoring

Phoenix, a transformer, reads the viewer's recent engagement history and predicts, for each candidate post, the probability of each action (`xai-value-model/phoenix_scores.rs`). `RankingScorer` computes `score = Σ weight × P(action)` (`xai-value-model/scoring.rs`). Code published 2026-11-17 adds a second, multiplicative mode, where the chance of a scroll past and the expected time spent multiply the rest; its switch `ValueModelMode` still reads `"weighted"`, so the sum is what runs.

X changes these numbers about four times a week, so the table below is a snapshot. Before you quote a weight or say what changed lately, get today's values:

- If postmoderno tools are available, call `get_x_algorithm`.
- Otherwise fetch `https://postmoderno.io/tools/x-algorithm-changelog.md` (the same data as JSON: `https://postmoderno.io/tools/x-algorithm-changelog.json`). It is read from X's repository every hour and lists each weight with the date it last changed, and the changes since 2026-08-13. The Markdown leaves out experiment plumbing and ad placement; the JSON has every switch.

If neither works, use the table and tell the user its date. Where a fetched value differs from this file, the fetched one is right for the weights; the rest of this file (filters, labels, links, Premium) is still the 2026-11-14 reading.

Weights (`home-mixer/params/param.rs:447-576` in the 2026-11-14 snapshot; values as X published them on 2026-12-15 in commit `613091db2800fe843e3a3957eb3edf44e71215aa`, synced 2026-12-14, where the same block sits at lines 497-632; unchanged in `716b683178296a7b109de7c3b16273d7d2ebb040`, published 2026-12-16, and in `309040d8cd96f381f322f477d33d231975821a98`, published 2026-12-17; `706805eb64838b32149655d53aad106794f71122`, published 2026-12-18 and synced 2026-12-17, moved only `post_unexplored`; `7e15606a396122627075f34345461fa9090c8ac2`, published 2026-12-23 and synced 2026-12-22, and `303c941ad2758d42e51c1224782d25782e9dcdb6`, published 2026-12-24 and synced 2026-12-23, moved none). Since code published 2026-12-05 (`e19d150d054046b0df526ebd21ac50d818167626`) X also syncs `vm-ranker/params.rs`, the file its README says the ranking service scores with; `home-mixer` is its local fallback. Both files hold the same values for these weights, and the ranker's file adds three of its own above 0, marked below (`UserVideoContinuationWeight` is 0):

| Action | Weight |
|---|---|
| post_video | 25.0 since the 2026-12-14 sync, 0 before (in the file since 2026-10-30). Unexplained: the prediction is named after an action `ServerTweetPostVideo` (`phoenix/xrex/data/recsys/constants.py:86-88` at `613091d`), and the published code doesn't say what the action is or how its label is made. The score counts it for every post (`xai-value-model/scoring.rs:261-264`) |
| share_via_copy_link | 20.0 (0 from the 2026-11-12 sync until the 2026-11-17 sync) |
| quote | 7.0 (5.0 until the 2026-12-14 sync) |
| reply | 5.0 (20.0 on original posts between mutual follows) |
| share_via_dm | 5.0 |
| follow_author | 4.0 |
| share | 2.118 |
| retweet | 1.0 |
| favorite (like) | 0.708 |
| cont_click_dwell_time | 0.385 |
| click | 0.274 |
| open_link | 0.2 |
| dwell (probability) | 0.05 |
| photo_expand | 0.05 |
| quoted_click | 0.05 |
| post_unexplored | 0.02 since the 2026-12-17 sync, 0.015 from the 2026-10-06 sync until then, 0.02 before (`home-mixer/params/param.rs:570-575`, `vm-ranker/params.rs:102-107` at `706805e`; for posts the ranker scores itself also out-of-network, `PostUnexploredIncludeOutOfNetwork` true at `vm-ranker/params.rs:108-113` at `706805e`; a stored score from the `home-mixer` fallback counts in-network posts only): P(original, under 24 h old, views below a target that climbs to 3% of the author's followers; `phoenix/xrex/data/recsys/recsys_batch.py:107-135` in the 2026-11-14 snapshot, `:127-157` at `e19d150`) |
| profile_visit_secs (ranker file only) | 0.01: P(profile click) × predicted seconds on the profile (`xai-value-model/scoring.rs:229-235`) |
| cont_dwell_time | 0.0075 |
| video_continuation (ranker file only) | 0.005: P(video open) × predicted seconds of watching (`xai-value-model/scoring.rs:212-218`) |
| future_time_5m (ranker file only) | 0.000225 since the 2026-12-16 sync (`vm-ranker/params.rs:90-95` at `309040d`), 0 before (in the repo since 2026-12-16, synced 2026-12-15): × (the post's predicted seconds − the mean over the scored posts that have one), so it can subtract (`xai-value-model/scoring.rs:67-73, 300-313`). Named future time, 5 minutes (`home_future_time_5m_secs`; the proto slot is `BRIDGE_PROBABILITY`); the published code doesn't say whose time or what it counts. Only the training setup `home_direct_packed_ft5m` learns it, not `home_direct_packed` (`phoenix/xrex/configs/xrecsys.py:757-766`); home-mixer's local fallback, used when the ranker call fails or leaves a post out, scores it at 0 |
| video_open, video quality view, profile click | 0 |
| not_dwelled | −0.02 |
| block_author | −31.2 |
| mute_author | −58.8 |
| not_interested | −61.8 |
| report | −234 |

How to read them (the repo's own warning, `README.md`): weights multiply the *predicted probability for this viewer*, not raw counts. "One report cancels 468 likes" is wrong; reports are weighted high because they are more than 1000× rarer than likes. Engagement only trains ranking when it happens on a post served in the Home timeline, so coordinated "go like this" raids from a group chat have no ranking effect (`param.rs:442-446`).

`cont_dwell_time`, `profile_visit_secs`, `video_continuation` and `future_time_5m` multiply a predicted amount of time instead of a probability, so don't compare them with the other rows. `cont_click_dwell_time` is a probability despite its name: Phoenix predicts it as a yes or no, a click followed by more than 10 seconds (`phoenix/xrex/configs/xrecsys.py`, `click-dwell-binary`).

X retunes these values. The main changes between the first published weights (2026-08-13) and the 2026-12-14 sync: share_via_copy_link 20 → 0 → 20 (cut in the 2026-11-12 sync, in the repo 2026-11-13; restored in the 2026-11-17 sync, in the repo 2026-11-18), like 0.5 → 0.708, not interested −43.2 → −61.8 (the last step, from −55.72, in the repo 2026-12-15), quote 5 → 7 (in the repo 2026-12-15), click 0.4 → 0.274, share 2.0 → 2.118, dwell 0 → 0.05, cont_click_dwell_time 0 → 0.385, cont_dwell_time 0.004 → 0.0075, video open 0.05 → 0 (it was 0.02 before the 2026-11-05 change). Reply, DM, follow, repost and report held still. post_video is not in the first weights: X added it at 0 (in the repo 2026-10-30) and set it to 25 in the 2026-12-14 sync. Check the file before quoting a number.

Bookmarks are a training label but carry **no weight** in the score.

## Time and attention

- Dwell time is predicted with thresholds from 2 s to 120 s on Home (`phoenix/xrex/models/loss_recsys.py`, update 2026-10-08). Click-dwell counts when it exceeds 10 s.
- Since 2026-10-13, retrieval (which out-of-network posts are even considered) is also trained on posts people "read all the way through".
- In the published code, a post enters the index the retrieval model reads for Home when someone likes it (`phoenix-rankall-strato/columns/phoenix_rank_all/phoenixRankAllCandidateProcessor.strato:576-580`, `phoenix/xrex/data/retrieval_dataset.py:294`, read at f8902ae). The index holds posts up to a day old. Replies, reposts, community posts, adult posts and posts the visibility rules hide stay out of that index; a video also enters a video index when it is posted. New posts, with the same kinds left out, also enter a `post_creation` index for 24 h without a like (`:301-309` at `7e15606`), and nothing published reads it. At 32 likes a post enters a second index; the published code does not show what For You reads from it.
- Post length, line breaks, links and media count are passed to the model as features, but nothing in the repo shows a fixed rule like "longer is better". Length helps only when it holds attention.

## Adjustments after scoring

The author diversity and out-of-network values below are in `vm-ranker/params.rs`, which X's sync job has kept in step with production since code published 2026-12-05 (`e19d150d054046b0df526ebd21ac50d818167626`). Before that the file lagged; at that commit its values are the ones given here.

- **Author diversity** (`vm-ranker/params.rs:217-234` at `e19d150`): the k-th extra post from the same author in one response is multiplied by `0.75·0.5^k + 0.25`, giving ×1, ×0.625, ×0.44, ×0.34 and never below ×0.25.
- **Out-of-network discount** (`vm-ranker/params.rs:235-240`, `:259-264`): ×0.75 for posts from accounts the viewer doesn't follow, and also for replies and reposts from accounts they do follow.
- **New-author boost** (`author_cold_start.rs`, `param.rs:663-742`): an original post, from an author with ≤50,000 followers, ≤2 h old, with fewer than 200 home impressions, can take on the score of the post in position 16. Since code published 2026-12-03 the post must also be in a language the viewer understands, when X has the viewer's languages; a post with no language code still qualifies (`author_cold_start.rs:122-131`, `:359-362` at `f8902ae4`). One per feed request: X samples a reward from each eligible post's likes per Home view, keeps the top two samples, and lifts whichever of those has the higher ranking score. The post must already rank within the top 97% of scored candidates (`LowImpressionsMaxPositionRatio`), and experiment arms can limit which authors qualify for some viewers; by default every viewer is in the open holdout. In the published defaults the out-of-network and author multipliers apply after the lift (`xai-value-model/scoring.rs`), so a lifted out-of-network post can land lower.
- **Diversity rerank** (`DppEnabled` true, `vm-ranker/params.rs:307-332`): the top 150 are reordered so posts with similar embeddings aren't stacked together. `DppWindow` is 0, so the history of earlier feed loads the home mixer sends isn't used.
- **One copy per feed** (`vm-ranker/scoring/content_dedup.rs:14-125` at `26cc4357`): `ContentDedupEnabled` and `ContentDedupUseMd5` (`vm-ranker/params.rs:351-362`) and the feed's `VMRankerSendContentDedupInputs` (`home-mixer/params/param.rs:736-741`) read true in code published 2026-12-10; the first and the last read false before. The ranker walks a feed's posts from the best score down and clears a post's score, which it then returns as 0 (`scoring/mod.rs:120-122`), when a better-scored post that kept its own is the same post, reposts or quotes it, quotes the same post, or carries the same image or video. Media match by X's media id or by MD5 hash (`media_md5_hashes`), and a quoted post's media count too. Reposts of one post match on `ContentDedupEnabled` alone; media matching needs the feed's switch. A post whose media lists another post as its source (`media_source_status_ids`) counts as a copy of that post.
- **Debias**: `VMRankerSendDebiasInputs` has been true since 2026-10-27, and `UserDebiasEnabled` reads true in the synced `vm-ranker/params.rs` (`:363-386` at `e19d150`). On a freshly built feed the ranker subtracts, from the log-odds of each of those heads (fav, reply, retweet, quote, click, share, share_copylink, share_dm), the gap between the viewer's own logit and the global one, clipped to ±1 (`UserDebiasAlpha` 1.0). A viewer who likes far more than most gets lower predicted likes. The code is published but its trained weights aren't, so how far it moves anyone is unknown.

## Threads and replies

- By default, out-of-network replies and reposts are filtered out of this For You pipeline (`home-mixer/filters/oon_retweet_reply_filter.rs`). `EnablePhoenixOonReplies` can allow Phoenix-retrieved replies through; its published default is false. This does not constrain discovery through conversations, profiles, search, quotes or other paths.
- For followers, Thunder returns a self-reply only when it answers the root, or answers a reply to the root (`thunder/posts/post_store.rs:341-364`). For a linear self-thread with available ancestors and a nonempty following list, this path normally retrieves only the first two self-replies. Do not generalise that to all candidate sources or branched conversations.
- `DedupConversationFilter` keeps only the highest-scoring post per conversation. A shown reply appears as a module: root, one middle post, and the reply.

## Filters and spam labels

- **Age**: the Phoenix candidate pipeline drops posts older than 48 h (`home-mixer/params/config.rs:39`, `home-mixer/candidate_pipeline/phoenix_candidate_pipeline.rs`). This is a feed filter, not post expiration.
- Already seen, already served, muted keywords, blocked or muted authors, and subscriber-only posts the viewer can't access are all filtered out.
- **Scoring cap**: X scores at most 2,800 posts per request (`PhoenixScoresResultSize`). Since 2026-10-22 `EnableFairShareRanking` trims every source by the same share when candidates exceed the cap.
- **Visibility labels**: for out-of-network recommendations, posts labelled SpamHighRecall, MaliciousUrl or DoNotAmplify are dropped, as are posts by authors with those labels (`visibility-filtering/rules/levels.rs`). Followers still see them. Posts labelled SPAM are dropped for everyone but the author.

What triggers labels:

| Trigger | Label | Source |
|---|---|---|
| Engagement baiting / farming (Grok classifier) | post SpamHighRecall, **even for high-reputation accounts** | `grox/flows/ptos/task_write_safety_post_annotations_result_sink.py:233-279` |
| Promoting shares (Grok classifier, in the repo since 2026-11-13; what counts isn't published) | post SpamHighRecall and PromotesShares, **even for high-reputation accounts** | same file |
| Promoting clicks or replies (Grok classifier, in the repo since 2026-11-13) | post PromotesClicks or PromotesReplies; since code published 2026-12-02 a post judged a push for replies gets both. Since code published 2026-11-21 the ranker can leave the predicted click or reply out of such a post's score (since 2026-12-02 also the stay after a click), and the share for PromotesShares. Two switches gate it. `VMRankerSendEngagementIneligible` in `home-mixer/params/param.rs` (added 2026-11-19) reads on in the published file from the 2026-12-01 sync on, so the feed looks the labels up for its 200 best-scored posts when it builds a fresh feed rather than reusing stored posts. `ExcludeIneligibleEngagementHeads` in `vm-ranker/params.rs` has read on since code published 2026-12-04 (`vm-ranker/params.rs:339-343` at commit `e7afa63da5c74739873b29ba8eda293a731f5d78`), and on 2026-12-05 X's sync job began keeping that file in step with production, where it still reads on (`:345-350` at `e19d150`). Both switches read on. X's Under the Hood label list says of PROMOTES_REPLIES: "Predicted replies are not counted when ranking this post in the Home timeline." | same file; `vm-ranker/scoring/value_model.rs:189-239` and `under-the-hood/strato/lib/underTheHoodLabels.strato:105-120` at commit `f8902ae4badffed982cf2fabc7fbbf27123c8a96` |
| Soft sexual content (Grok safety check, policy `AdultContentSexualSoft`) | post SoftNsfw. The feed's filter for it, `EnableNonNsfwConsumerSoftNsfwFilter`, read true only in code published 2026-12-08 (`home-mixer/params/param.rs:1114-1119` at `c0101e4d732a6dd950a7eddcb428405a01565365`) and reads false again in code published 2026-12-09 (same lines at `b69f594d9f89fbf80c45f57fc27737135c07f450`; it read false when added on 2026-12-04). When on, For You, not topic feeds, drops such a post for viewers who don't follow the author, unless X has labelled the viewer as viewing some or a lot of adult content (`home-mixer/filters/non_nsfw_consumer_soft_nsfw_filter.rs:9-37`). A viewer with no such label is filtered too. This filter doesn't remove the post for followers | `grox/flows/ptos/task_write_safety_post_annotations_result_sink.py:230-234` at `c0101e4` |
| Other spam categories from the same classifier, such as scam links, hashtag abuse, mention abuse, engagement trading and bot-produced posts | post SpamHighRecall, not for high-reputation accounts | same file, `:233-279` |
| An insult aimed at someone, in an English post (Grok safety check, policy `HateOrAbuseInsultsWithTarget`) | post FosnrAbuseInsults, not for high-reputation accounts: hidden from recommendations to non-followers, and since code published 2026-12-23 from everyone but the author in the search rules below | same file, `:296-306`, and `visibility-filtering/rules/levels.rs:361-405` at `7e15606` |
| ≥2 distinct accounts mentioned in the text or tagged in media | sends it to a real-time LLM spam check | `grox/flows/ptos/task_filter.py:37-67` |
| `llm_slop_post` | post RiskyHighVizReply, 30 days | `abuse-enforcement-service/service-lib/rules/enforcement_post.yaml:39-44` |
| A reply X's spam check scores 0 (see "The reply spam check") | post RiskyHighVizReply, not for authors with reputation ≥66 or a gray government check | `grox/flows/reply_spam/task_write.py:48-80, 140-141` at `7e15606` |
| A Grok health score of 0.97 or more for spam | post RiskyHighVizReply, 14 days, not for the conversation's author or high-reputation accounts | `botmaker-rules/scarecrow/bot/GroxTweetProcessor.bot` |
| X's staff, through the enforcement service's `HideReply` action | post RiskyHighVizReply | `abuse-enforcement-service/service-lib/src/action_control.rs:175-179` at `7e15606` |
| `llm_slop_user` | account SpamHighRecall, 7 days | `enforcement_user.yaml:118-123` |
| Gibberish, fast reply spam | post SpamHighRecall, 30 days | `enforcement_post.yaml` |
| Spam-model flags `SpamEmbeddingPtosDistilled` and `anchor_campaign_post` on a post, `anchor_campaign_user` on an account | SpamHighRecall, no end date | `enforcement_post.yaml`, `enforcement_user.yaml` |
| Near-duplicate text clusters, posts and replies | COPYPASTA_SPAM, which acts only in the search rules below. DUPLICATE_CONTENT, which would block reply notifications, is set by nothing published | `botmaker-rules/…/BBQDuplicateTextProd.bot`, `BBQDuplicateTextRepliesProd.bot` |
| Bad URL / low-quality URL | SPAM / SpamHighRecall | `botmaker-rules/…Bad_URL_Sources.bot`, `LQ_…_v2.bot` |
| Low-quality URL + @mention of a non-follower | SpamHighRecall | `LQ_…NonFollower.bot` |
| Pinning a post with a bad link | account SpamHighRecall, 1 week | `PinnedLowQualityOrBadUrl.bot` |
| High spam-reports-per-like history | every new post AGATHA_SPAM, 1 week | `agatha/` rules |
| Mechanical posting cadence | modelled by the `bdsm` bot detector; thresholds redacted | `bdsm/README.md` |

High-reputation accounts (user-cred ≥54, roughly PageRank over follows and recent likes and reposts) are exempt from most rule-based spam labels, but not from the engagement-bait or share-promotion ones.

Later changes to the enforcement service that sets the `enforcement_*.yaml` labels above (slop, gibberish, fast reply spam), read at commit `f8902ae4badffed982cf2fabc7fbbf27123c8a96`:

- Since code published 2026-11-24, it skips every automatic action on a reply to a post that typed the reply author's @handle in its own text, and when it can't read that post (`abuse-enforcement-service/service-lib/src/invited_reply.rs`). The handles X puts in front of every reply don't count.
- Since code published 2026-12-03, it skips them too on a reply to someone else's reply to the reply author (`invited_reply.rs:46-54`), so answering people who reply to you is covered. A reply to your own reply isn't.
- Since code published 2026-12-05 (`abuse-enforcement-service/invited-core/src/lib.rs:116-155` at `e19d150`), it also skips them on a reply to a post that quotes the reply author, and on a reply in a conversation the reply author started with limited replies. A reply to the author's own post never counts, even with a self-typed @handle. @handles in a long post's full text count; handles X marks as removed don't. A reply that names the user it answers but not the post, where X's code can't work out the post, is now skipped too, as one whose parent can't be read already was. Account-level decisions a reply set off are skipped when one of the replies behind them was invited, when the triggering one can't be checked, or when too few of the replies' parent posts could be verified as not inviting (`invited_reply.rs:394-474`).
- Since code published 2026-12-16 (`invited_reply.rs:252-425` at `716b683`), the same check goes up the thread: to as many as seven posts above the one the reply answers, then the thread's first post. It skips the actions when any of them typed the reply author's @handle, answered them or quoted them, when the reply author started the thread (limited replies no longer needed), and when reading the thread fails or takes over 2 seconds. A reply to the author's own post still never counts.
- Since code published 2026-11-07, it runs those rules only for the classifiers X's operators have named in a console X doesn't publish, unless it is set to ignore the console (`abuse-enforcement-service/service-lib/src/action_control.rs`). So the code can't confirm which of those rules act today.
- None of these exemptions exist in the reply spam check below: it skips replies to oneself and replies in a thread one started, not a reply to a post that named the author.

The reply spam check (`grox/flows/reply_spam`, read at `303c941`; in the code since 2026-08-13):

- It scores replies under accounts of any size. What counts is the larger follower count of the first post's author and the answered post's author: up to 75,000 a general model scores the reply, above that a model named for reply spam (`constants.py:5-9`; the line was 125,000 until code published 2026-12-23 and 100,000 until 2026-12-24), and above 250,000, or when the reply quotes a post, a separate scorer.
- The model can be told, among other things, how many replies the author sent in the last 24 hours, whether this reply was pasted, how many blocks the author received in that time and whether the account has a risky label (`grox/core/lm/thread.py:36-66`). It isn't given the time between post and reply. The instructions that say how any of this counts aren't published, so never give a safe number of replies per day, and never say that pasting alone gets a reply flagged.
- Two more checks set the same score of 0: one on a chain of the author's own replies under someone else's post (first author with 1,000 or more followers), one on coordinated replies (180,000 or more).
- A score of 0 sets RiskyHighVizReply. The reply then sends no notification to people who don't follow the author. Under the Hood doesn't list this label.

Reply rules, published 2026-12-23 (`visibility-filtering/rules/levels.rs:692-734` at `7e15606`). Nothing published outside the filtering service asks for them, so the code can't confirm that they act:

- Every reply from an account labelled SpamHighRecall, ReadOnly, Compromised or ImpersonationHighPrecision is hidden from everyone but its author, followers included.
- A reply labelled SPAM, SPAM_HIGH_RECALL or DUPLICATE_CONTENT is replaced by a notice for everyone but its author.

Search rules, published 2026-12-16 (`visibility-filtering/rules/levels.rs:330-428` at `716b683`). Nothing else published asks for them yet, so the code can't confirm that X's search uses them:

- Hidden from everyone but the author in Top, Latest, Photo and Video: posts labelled SPAM_HIGH_RECALL, SPAM, DUPLICATE_CONTENT, RISKY_HIGH_VIZ_REPLY or SEARCH_BLACKLIST, and accounts labelled SpamHighRecall, ReadOnly, Compromised or ImpersonationHighPrecision.
- Since code published 2026-12-23 (`levels.rs:361-405` at `7e15606`), so are posts labelled FOSNR_ABUSE_INSULTS. Posts labelled HIGH_PROACTIVE_TOS_SCORE are hidden from non-followers.
- With safe search on (the default, and always for logged-out viewers), also adult content, gore, ABUSIVE, DOWNRANK_SPAM_REPLY and UNTRUSTED_URL posts, and accounts labelled for adult content or spam replies.
- In Top, Photo and Video, people who don't follow the author also lose Do not amplify, MALICIOUS_URL and NotGraduated.
- COPYPASTA_SPAM hides a post from everyone in Top, the author included, and from non-followers in Latest.
- A search scoped to one author (`FromAuthor` in the code, by its name a from: search) skips COPYPASTA_SPAM, SEARCH_BLACKLIST and HIGH_PROACTIVE_TOS_SCORE, and until code published 2026-12-23 skipped the safe-search rules too, so finding a post that way doesn't show that a plain search finds it.

Video labels: since the same release the feed tells the ranker when one of its 200 best-scored posts has a video labelled as carrying a third party's watermark, static or nearly static, or not high resolution (`home-mixer/scorers/vm_ranker_engagement_labels.rs:31-38`). The published ranker doesn't read them, so the cost is unknown. Uploading the original file without another app's watermark avoids the question. Since code published 2026-12-18 (`706805e`), a post whose media came from another post also carries that post's three video labels to the ranker (`home-mixer/scorers/vm_ranker.rs:193-211`; the source posts come from `home-mixer/candidate_hydrators/media_info_hydrator.rs:48`), so reusing someone else's video brings its labels along. Since code published 2026-12-24, X's check for a hidden layer in a video takes every post with a video and 128 or more likes (`grox/flows/ptos/constants.py:25, 33` at `303c941`); in code published 2026-12-23 it started at 64, and before that it took 1 post in 100.

Negative posts: since code published 2026-12-02 X labels a post its model reads as negative, NegativeSentiment (`grox/flows/upa/task_apply_negative_sentiment_label.py`), and the feed passes the label to the ranker. Nothing in the published ranker reads it, so don't claim that it costs reach.

Statements:

- Since 2026-07-16 X uses Grok to detect accounts that solicit engagement; three strikes means removal from revenue sharing and possible suspension (Social Media Today, 2026-07-16).
- ~2026-07-24: X removed ~42,000 chatbot reply accounts "spamming thought-leadership slop about artificial intelligence" (Nikita Bier).
- X's automation rules forbid "duplicative or substantially similar" posts on one account or across accounts (help.x.com, X automation rules, updated April 2026).

## Links

- **Code**: no explicit link penalty found in the reviewed scoring code; this does not establish every production effect. `open_link` is +0.2. Links are judged by URL reputation labels (above). A published step, off (`NegativityDemotionEnabled` false in `vm-ranker/params.rs`), would leave an out-of-network post 30% of its score when its predicted link opens are over 1.5× the median of the best-scored posts, or when it has at least 50 likes and more than 7 reposts per 100 likes (`vm-ranker/scoring/negativity_demotion.rs`).
- **Statements**: Musk, ~2025-04-25: no explicit rule limits links, but links that cut time on X naturally get less exposure; summarise the content in the post. Bier, 2026-07-28: "you do not need to put the links in replies anymore." Musk, 2026-07-29: "We haven't [penalised links] for over a year."
- **Data**: Buffer 2026 median engagement rate: text 3.56%, image 3.40%, video 2.96%, link 2.25% (published 2026-03-19). No controlled test after July 2026, and no data showing link-in-reply beats link-in-post.
- **Practical**: X turns bare domains (`example.com`) into links too. In the current postmoderno product configuration, a link post uses about 13 plain posts' worth of X allowance. That is a product estimate, not an immutable X tariff; the actual preview is authoritative.

## Media, hashtags, mentions

- Media weights are small (photo expand 0.05; video open and video quality view 0, with video open dropping from 0.02 on 2026-11-05). A post's shortest video must be over 10 s to count as a quality view, and the weight is skipped for viewers with 10,000+ followers (`home-mixer/util/candidates_util.rs`).
- Since code published 2026-11-25, the ranking model can learn a "finished the video" prediction, plus two history inputs (which videos a viewer finished, and time on each against its length). All three are off by default (`phoenix/xrex/models/page_rl.py`, `recsys_model.py`, `recsys_feature_prep.py` at `52d45989`). Since code published 2026-12-02 the For You score has a weight for it, `CompletionWeight`, set to 0, which counts only for a post whose shortest video is longer than 30 s (`CompletionMinVideoDurationMs`); the page reranker (off) has one hard-coded to 0 (`home-mixer/scorers/page_decode_rerank_scorer.rs:65` at `f8902ae4`). A finish is time on the post ≥ p × length of the first video, with p = 0.35 + 1.05 / (1 + (length / 50 s)²): about 14 s for a 10 s clip, 47 s for 1 min, 61 s for 2 min. Under about 39 s that means staying on the post longer than the video runs. Until 2026-12-02 the prediction head skipped views under 3 s; since then it learns from them as not finished, apart from views carrying the placeholder dwell of 2 s. Time past 3 × max(length, 10 s) isn't a finish. Don't promise reach from it until X turns it on.
- Bier (2026-04-13) encouraged original talking-to-camera video and said reposted or aggregated content can lose up to 90% of impressions.
- Hashtags: no ranking weight; hashtag abuse is a spam category. Musk (2024-12): "please stop using hashtags."
- Polls, GIFs, emoji: no evidence either way.

## Premium and reputation

- No Premium ranking multiplier in the code. Premium accounts get a share of the PageRank "teleport" mass in user-cred (`user-cred-v2/`), which raises reputation and exempts more spam rules. That can protect reach to non-followers indirectly, though Premium doesn't guarantee the reputation. A separate reply-ranking model reads verified status as an input (`phoenix/xrex/models/recsys_reply_two_tower_v2_model.py`).
- X's help page lists reply prioritisation by tier.
- Buffer (2025-10, 18.8M posts) saw about 10× median impressions for Premium accounts. This is observational: committed creators buy Premium. Don't present it as a guaranteed boost.

## Timing and frequency

- Buffer (8.7M posts, 2026-03): best slot Tuesday 9 am, then 10–11 am. Sprout (2026-03): Tue–Thu, 12–6 pm local time. They disagree on the hour and agree that Saturday is weakest. The account's own analytics beat both.
- Frequency: no X study. Bier (2026-01): "every post consumes part of your daily audience reach." The author-diversity decay above is within one feed response; it does not prove a daily reach budget or a minimum posting interval.

## Scheduling tools and the API

- No field in the ranking code holds the app that created a post. `client_app_id` in `home-mixer` is the viewer's app, and Phoenix uses it for iOS and Android metrics.
- The posting app does reach two abuse systems. The `bdsm` bot detector takes it as an input feature (`bdsm/rust/abuse-v3-features/src/lib.rs:188-194`), and BotMaker receives it as `applicationId` (`botmaker/scarecrow_features/src/main/java/com/twitter/scarecrow/features/FeaturesOfTweet.java:66-67`). No published BotMaker rule uses that field, but X withholds some rules and redacted the `bdsm` thresholds. One `bdsm` rule reads the dominant posting app in schedulers' favour: the spam challenge (off by default) and the reply-spam suspension act only when the user's posts or replies came mostly through a single one of X's own apps, ≥90% by default (`bdsm/runtime/sink_policy.yaml:38`, `bdsm/runtime/score_results_sink_focal.py:579-581,927-934,1133-1146`); the note at `:541-548` says "Legit API services post via third-party OAuth apps and never pass this gate."
- There is no evidence that scheduled or API posts get less reach, and none that they are guaranteed safe.
- Cadence features are not evidence that minute-level timing jitter avoids detection or improves reach. Honour the user's chosen schedule.
- [X's Manage Posts documentation](https://docs.x.com/x-api/posts/manage-tweets/introduction), checked 2026-10-31, says self-serve replies require the original author to have mentioned or quoted the replying account. It does not clarify self-thread exemptions. postmoderno has since verified that its scheduled self-threads publish (reported 2026-11-02); other API clients may differ.

## Diagnosing a reach drop

X's [**Under the Hood**](https://x.com/i/jf/under_the_hood) report shows the labels limiting an account or its posts, and since 2026-09 any government-required limits. It is a pilot for a small group, and needs an account at least a year old with 10 or more posts in the prior month.

## Do not claim

- Specific penalty or boost percentages: "links lose 30–50%", "94% fewer views", "Premium gives 4×/10×", "hashtags add 21%".
- Old weights: "a reply is worth 27 likes", "an author reply-back is worth 150 likes" (2023-era code).
- "Put the link in the first reply to avoid the penalty."
- One best posting time.
- "The first 30 or 60 minutes decide everything."
- "Grok rewards positive tone" or "penalises negativity" (vendor claims, no official source).
- Threads beat long posts, or the reverse (no credible 2026 data).
- Scheduled or API posts lose reach, or are proven safe.
- AI-assisted text is down-ranked as such. The labels target slop *patterns* and spam behaviour, not tool use.

## Source links

The code paths above refer to the pinned snapshot, rather than floating `main`. Key entry points:

- [Scoring defaults and probability caveat](https://github.com/xai-org/x-algorithm/blob/30647a85a20cbdd114169beb9973680c4dc4f401/home-mixer/params/param.rs#L418).
- [Reply filtering and configurable exception](https://github.com/xai-org/x-algorithm/blob/30647a85a20cbdd114169beb9973680c4dc4f401/home-mixer/filters/oon_retweet_reply_filter.rs).
- [Thunder reply retrieval](https://github.com/xai-org/x-algorithm/blob/30647a85a20cbdd114169beb9973680c4dc4f401/thunder/posts/post_store.rs#L330).
- [Author diversity parameters](https://github.com/xai-org/x-algorithm/blob/30647a85a20cbdd114169beb9973680c4dc4f401/vm-ranker/params.rs#L175).
- [Posting app passed to BotMaker](https://github.com/xai-org/x-algorithm/blob/30647a85a20cbdd114169beb9973680c4dc4f401/botmaker/scarecrow_features/src/main/java/com/twitter/scarecrow/features/FeaturesOfTweet.java#L66).

Web sources (statements are attributed claims, studies are observational):

- [X automation rules](https://help.x.com/en/rules-and-policies/x-automation), updated April 2026; duplicate and automated-content rules.
- [X character counting](https://docs.x.com/fundamentals/counting-characters) and [twitter-text](https://github.com/twitter/twitter-text); NFC, weighting, emoji and URLs.
- [July link-handling statements, reported by PPC Land](https://ppc.land/x-drops-year-old-link-penalty-musk-tells-zuckerberg-on-platform/), 2026-07-30.
- [Musk's earlier link statement](https://x.com/elonmusk/status/1915806794393457034), April 2025.
- [Buffer content-format study](https://buffer.com/resources/data-best-content-format-social-media/), 2026-03-19; the X section reports 3.56% text and 2.25% link median engagement.
- [Engagement-bait enforcement, reported by Social Media Today](https://www.socialmediatoday.com/news/x-updates-its-engagement-bait-detection/825495/), 2026-07-16.
- [Bier's account-removal statements](https://x.com/nikitabier/status/2080747924380856519) and [follow-up](https://x.com/nikitabier/status/2081111047340167485), July 2026.
- [Original video comments, reported by PiunikaWeb](https://piunikaweb.com/2026/04/13/x-twitter-original-talking-videos-nikita-bier/), 2026-04-13.
- [Hashtag comments, reported by Social Media Today](https://www.socialmediatoday.com/news/do-you-still-need-to-use-hashtags/735983/), 2024-12-17; dated opinion, not an experiment.
- [X Premium features](https://help.x.com/en/using-x/x-premium) and [Buffer Premium study](https://buffer.com/resources/x-premium-review/), 2025-10-02.
- Timing: [Buffer](https://buffer.com/resources/best-time-to-post-on-twitter/), 2026-03-13, and [Sprout](https://sproutsocial.com/insights/best-times-to-post-on-twitter/), March 2026.
- [Bier's daily-reach remark, reported by ForkLog](https://forklog.com/en/?p=93020), 2026-01-12; secondhand, since deleted.

Recheck dated claims before presenting them as current rules. Code defaults, staff statements and observational results do not by themselves prove a causal writing tactic.
