---
name: video-performance-review
description: Use after publishing short or long videos to review them: where to read each metric on YouTube and Douyin dashboards, how to separate paid views from organic ones, the order to read metrics in, how to triage comments, and how to write a testable hypothesis for the next video.
---

# Post-publish video review

Goal: for every public video end up with one row of real numbers (paid and organic separated), one sentence of "why" backed by a number, one sentence of "change this next time", and the day's new comments sorted.

## 1. Where to read the numbers (generic dashboard navigation; menus change, so look for the same names)

YouTube Studio:
- Content list: one row per video. Analytics for a video has tabs: Overview, Reach (impressions, click-through rate, traffic sources), Engagement (average view duration, retention curve), Audience.
- Break click-through out by traffic source (browse, suggested, search, subscribers); it differs a lot by source.
- Retention curves appear only once there is enough data; the first two days or very low views show "not enough data".
- Comments live in the Studio comments inbox.

Douyin creator center:
- Content management lists all works (locked ones are private and have no data).
- Data center, content tab, has per-work numbers including 5-second completion rate, profile visits and new followers.
- Work detail pages have traffic analysis (traffic sources, plus a line for paid promotion plays), audience analysis, comment hot words and comment management.
- Retention analysis in the traffic view draws this video's curve against a "similar works" curve and shows the percentage remaining at each second under the cursor; the platform also marks valleys.
- Below that, follower data (gained, lost, net, returning) and a follower profile (gender, age, activity, interests). Pie-chart numbers show on hover.
- The overview page shows a week of plays, interaction rate, completion rate and net followers, each compared to the percentage of similar creators you exceed.
- The notification panel on the web profile lists who liked, commented and followed, across all works at once.
- Account "health" views and limited-reach signals mostly live in the phone app; look for web equivalents on the website first.

Tip: when you read these pages with automation tools, mute any autoplaying video first.

## 2. Separate paid views from organic ones first

On Douyin, each work's traffic analysis page ends with a line like "extra traffic: paid promotion, N plays". If N is about the same as total plays, the views were bought, and its likes, comments and follower gains cannot be read as audience appetite. A typical pattern: fully paid videos gain very few followers, and their comments are low-quality ("check-in", "ad", "don't understand").

Do not over-read audience-interest breakdowns on small numbers. When the percentages are steps such as 11.11%, 12.5%, 33.3%, the backend counted only 3 to 9 people. If a bought batch and unpromoted videos show the same interest breakdown, the figure says nothing about who was bought. Always ask how many people a breakdown is computed from.

For spend detail, the platform's promotion backend lists each order: which video, the goal (views, likes and comments, followers, high-quality interaction, show to followers), what was paid, what was delivered and unit price.

On YouTube: views and subscribers that came from paid ads do not count toward the monetization threshold (see the thresholds in your YouTube Partner Program help page; they change), only organic ones do. The same page also applies to the Promote button in Studio.

Also record: follower share of plays (overview page), traffic-source percentages, audience interest breakdown (with its sample size), and search terms.

## 3. Order to read metrics in

First know: there is no official pass/fail line. Douyin has published none. Lines on the web come from data companies and creators and can differ threefold (for 1-to-3 minute videos one source says 10% completion is good, another says 30%). YouTube officially says only that about half of channels and videos have thumbnail click-through between 2% and 10% (verify on current Help pages). Professionals compare a video to the account's own history.

0. Group first: platform, length band (under 1 min, 1-3, 3-10, over 10), and format (full episode, clip, process recording, product demo). Do not compare across groups. Compare at the same age: Douyin read at 24 hours and finalize at 7 days; YouTube at least 28 days.
1. Is this video paid? (previous section). Paid videos do not enter the baseline.
2. Divide views by the median of your last 10 to 20 same-group videos to get "times normal". Exclude giant outliers from the baseline. Tool vendors commonly call 2x an outlier; one vendor template treats 1.5x or more as "repeat" and 0.5x or less as "stop".
3. Click-through: does the packaging make people click? On YouTube split by traffic source.
4. Opening: Douyin 2-second bounce and 5-second completion; YouTube how many remain after 30 seconds.
5. Middle: average watch time and average play ratio, then find on the retention curve which second lost people and what was on screen at that second. For videos over 3 minutes, completion rate means little; read average seconds watched and the curve.
6. Engagement: like, comment, share and save rates; read likes last.
7. Followers, follower share of plays, recommendation-feed share: who did it bring?
8. Read the comments, then write one hypothesis of the form "because X, therefore Y" that the next video can test; attach a diagnosis and a next step. Change only one thing in the next video.
9. Before publishing, write a prediction (above normal, same, below) and a target number; compare after.

Diagnosis labels to use: distribution, packaging, opening, middle, wrong audience, small topic demand, normal, too early. Keep a table with columns for date, platform, group, paid or organic, views, times normal, click-through, opening metric, retention note, diagnosis, hypothesis, next step.

With fewer than 10 videos in a group, only log and check predictions; draw no conclusions (analytics vendors and YouTube's own guidance use about the last 9 to 10 videos as a baseline).

Platform statements found in official terms or help pages (verify they are still current):
- YouTube: watch hours and subscribers from ads do not count toward monetization; realistic AI content must be disclosed, and disclosure alone does not reduce reach; mass-produced template content is not monetizable; title and thumbnail can be A/B tested free, up to three variants, winner chosen by total watch time.
- TikTok creator rewards (US terms as read in July 2026; verify against TikTok's current terms): 18 or older, 10,000 real followers, 100,000 real views in the past 30 days, videos at least 1 minute; paid-for engagement does not count. TikTok wrote in 2020 that follower count and past virality are not direct factors.
- YouTube on switching content direction: open a new channel only if the new audience differs from the old one; if it is the same people, shift gradually on the existing channel.
- No platform has said "old followers who are not interested hurt new content", and nobody has shown data for it.

## 4. Comment triage

- Likely customer: asks what software was used, how to do it, the price, where to use it.
- Peer or expert: critiques the method, gives suggestions.
- Confused: record the exact words; this is a problem with the video itself.
- Not about the content: people farming coins or tasks, empty comments, emoji floods, self-promotion.
- Collect once a day into a dated file; for likely customers record date, who, which video, exact words. One tactic (a choice, not a general rule): do not answer every question with the next episode's content in the comments; collect the questions as topics for the next video instead.

## 5. Where to write results

One file per platform per day of reading (what was read, when, how). One review table. A short list of open questions. Source notes for each professional practice you verify, dated.

## 6. Report in two or three sentences

Conclusion, one number, and the decision needed. Keep the tables and details in the files.

## 7. Still unverified (move up when verified)

- What average play ratio or click-through is good for Douyin videos over 3 minutes: no source gave a line (one anonymous answer said 3-5% completion over 3 minutes is decent). Use your own baseline.
- How to choose the next video: the practice found is to put above-normal and below-normal videos side by side and look for common factors, turn frequent comment questions into topics, and learn only structure from other accounts' outliers. Nobody has published data proving this raises views.
- How to target paid promotion at the right people.
- Compliant ways of driving traffic off Douyin and the red lines.
- How to read the YouTube retention curve for each type.
