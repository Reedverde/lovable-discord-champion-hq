# Proposal: Fast answers for Lovable Discord support

**For:** Jon and Bobby, lead champions · **From:** Reed · December 7, 2026

## The problem

The same few support questions keep coming back, and a few of them have no reply. We logged 17 read-only snapshots of the server, every 2 hours from Dec 6 at 9:55 AM ET to Dec 7 at 5:55 PM ET. Six were partial, and a snapshot can show the same thread twice, so treat these counts as a floor, not a thread count.

Labels: **verified** means it's written in our log. **Likely** means the log points that way but doesn't prove it. **Unverified** means we haven't checked it yet.

- **Credits draining faster.** Credit burn and drain complaints came up in 11 of 17 snapshots. **Verified**
- **The free credit cap.** Free credit questions, including the 5 a day and 30 a month cap, came up in 6 snapshots on Dec 7. **Verified**
- **Automated testing.** Feedback that automated testing burns credits (dated Dec 4) was noted again in 5 later snapshots. **Verified**
- **Login lockouts.** "Suspicious activity" lockouts came up in 6 snapshots. Two of those counted 3 lockout posts. **Verified**
- **Student and educator discounts.** These came up in 6 snapshots. The first logged a student discount post with no reply. **Verified** that the topic recurs. **Likely** that these often go unanswered.
- **Build errors.** The TanStack/Nitro build issue came up in 10 snapshots, mostly in community-support. **Verified** that it recurs. **Likely** that it's one long-running thread.

Lovable already has Pluno, a verified app that answers in #questions, and we saw it answering there on Dec 7. **Verified.** Most of the threads above were logged in community-support and #general. **Verified.** This proposal adds coverage there. It doesn't replace Pluno.

## What the bot would do

1. **Detect** the recurring topics in the community-support forum and #general.
2. **Answer** with a short reply from a library of approved FAQ answers and Lovable docs.
3. **Link** to the right doc, help article or forum thread.
4. **Tag** the thread by topic, such as "credits," "login" or "discount."
5. **Hand off** anything tied to a specific account or billing, like a lockout or a misapplied discount, by sharing the general steps and pinging a champion.
6. **Stay out of account actions.** It never touches account or billing settings and never promises refunds or credits.

## Guardrails

- **Champions approve the answer library,** and approve any change to it.
- **No DMs.** The bot only replies in public threads and channels.
- **English only,** to match the server rule.
- **When unsure, hand off.** It tags the thread for a champion instead of guessing.

## A small pilot

- **2 weeks, 3 topics:** credits (drain and the free cap), login lockouts, and student and educator discounts, in the community-support forum and #general.
- **Measure:** time to first answer, and threads on these topics still unanswered after 24 hours. Also track how often the bot hands off and how often a champion edits its answer.
- **Baseline:** not measured yet. **Unverified.** The first days of the pilot would set it.

## The ask

Jon and Bobby, would you:

1. Approve a 2-week pilot on these 3 topics, either as a new bot or as an upgrade to Pluno?
2. Review and approve a short answer library for those topics, drafted from Lovable's docs?
3. Tell us which champion should get the handoff pings?
