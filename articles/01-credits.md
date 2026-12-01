# How do Lovable credits work, and how do you stop burning them?

**Google Doc:** [DRAFT 1 — How do Lovable credits work, and how do you stop burning them?](https://docs.google.com/document/d/177JBRcRgxTpV94MNdrhRGQedkw2NNYA2ZJexy50VU5c/edit)

Mirrored from the [Lovable Discord Articles](https://drive.google.com/drive/folders/1CRQ1UaKQ8lu4puCIttZnUtjkdvUKwdWk) Drive folder. The Google Doc is the working copy. Edit the Doc first, then update this file. Open checks are in [open-flags.md](open-flags.md).

Lovable credits are one balance that pays for building, chatting, running your app's backend, AI features inside your app, and some connectors. Plan mode costs 1 credit per message plus any subagent research. Build mode costs depend on the size of the job. You stop burning credits by planning first, prompting small, and checking your usage.

*A member guide for the @Lovable community, written by a Lovable Community Champion. Facts checked against Lovable's official docs and pricing page on Nov 30, 2026.*

## TL;DR

- One credit balance covers build, chat, Cloud (your backend), AI features in your app, and connectors billed through Lovable.
- Plan mode is 1 credit per message, plus any subagent research. Build mode is priced on the work done.
- Free, Pro and Business include 5 daily build credits. On Free they stop after 30 in a calendar month.
- Monthly plan credits roll over while your subscription is active, but they expire 2 months after they were issued on monthly plans.
- Reverting a version does not refund the credits you spent.
- The biggest savings come from planning before you build, prompting one component at a time, and not looping on blind fixes.

## What is a Lovable credit?

A credit is the unit Lovable uses to measure and pay for usage across your workspace. Everyone in the workspace draws from the same pool.

Lovable's docs split that usage into five types:

| Usage type | What it pays for |
| --- | --- |
| Build | Plan mode and Build mode messages, work a chat sends to a project, generated images and video |
| Chat | Chat mode, Chats, and Lovable in Slack or Telegram |
| Cloud | Your app's built-in backend: database, network, storage, compute, realtime |
| AI gateway | AI features your published app calls |
| Connectors | Connectors set to Managed by Lovable, such as Perplexity or Firecrawl |

In Usage details, build and chat show up as Build credits. Cloud, AI gateway and connectors show up as Run credits. Those are reports, not separate wallets.

## Where do your credits come from?

You get credits from two places: usage-specific grants and general credits. Lovable always spends the grants first, then the general credits closest to expiry.

| Grant | Free | Pro and Business |
| --- | --- | --- |
| Daily build credits | 5 per day, up to 30 per month | 5 per day, no monthly cap |
| Daily chat allowance | Included | Included, larger than Free |
| Monthly Cloud grant | 20 credits | 20 credits |
| Monthly AI grant | 4 credits | 4 credits |
| Monthly connector grant | 1 credit | 1 credit |

Daily grants reset at 00:00 UTC and do not roll over. Lovable notes the monthly Cloud, AI and connector grants are a temporary offering and subject to change.

Paid plans also add monthly plan credits. Pro and Business start at 100 credits a month. For current prices, check the [pricing page](https://lovable.dev/pricing) instead of trusting a screenshot in a thread.

## What does each message cost?

Plan mode costs 1 credit per message, plus the cost of any subagent research. Build mode is usage-based, so a small edit costs less than a big multi-step change.

Lovable's docs give these illustrative Build mode examples:

| Prompt | Credits used |
| --- | --- |
| Make the button gray | 0.50 |
| Remove the footer | 0.90 |
| Add authentication | 1.20 |

Those numbers are examples, not a price list. To see what any message really cost, open the More options menu under Lovable's reply and read Credits used. You can watch it while Lovable is still working.

Chat mode follows its own pricing. It draws from the daily chat allowance first, then your daily build credits, then general credits.

## Why do credits disappear faster than you expect?

Most of the burn comes from a few habits, not from Lovable being expensive. Here's what I see most often in the help threads.

1. **Fix loops.** Clicking fix, then typing "still broken," then "fix it" again. Each Build message is billed on the work done, and repeated blind fixes tend to pile up code that hides the real problem.
2. **Whole-page prompts.** "Build my whole site" asks for a lot of work at once. Lovable's own prompting guide says to build one component at a time.
3. **Reverting and redoing.** Reverting restores your code, but the credits spent on the messages you rolled back still count.
4. **Goal runs.** A message set with the /goal command keeps working until the goal is met, and the docs say it costs noticeably more for the same work.
5. **Run credits you forgot about.** A bigger database instance, frequent scheduled jobs, stored files you no longer need, and AI features in your app all draw Run credits, even when you're not building.

## How do you stop burning Lovable credits?

You stop burning credits by deciding what you want before you ask Lovable to build it. Planning is cheap. Rebuilding is not.

1. **Plan outside the build.** Get clear on the idea first. Talk it through in ChatGPT or Claude before you touch the project, then bring a clear brief in. That's how I work, and it keeps the thinking off my build credits. Lovable's MCP server can even let those tools send the work to Lovable for you.
2. **Use Plan mode for anything big.** It never changes your code, and it lets you approve the approach before Build mode spends anything.
3. **Prompt one component at a time.** Hero, then features, then the form. Review each one before moving on.
4. **Say what must stay untouched.** "Only change the orders page. Leave login alone." Boundaries stop a small request from rippling.
5. **Use Try to fix before you type.** Your account includes 10 free fixes shared across Try to fix and security fixes. Each one comes back 24 hours after you use it.
6. **Switch to Plan mode after one or two failed fixes.** Ask for the root cause before you try again.
7. **Save rules in Instructions.** Put your style and standards in project or workspace Instructions so you stop paying to repeat them.
8. **Keep long-run check-ins on.** By default Lovable pauses a Build message when it crosses 20 credits and asks whether to continue.
9. **Check Usage details weekly.** Workspace settings, then Plans & credit usage, then Usage details. Look at Build credits and Run credits separately.
10. **Ask Lovable what drives your Run credits.** Then pause unused backends, right-size the instance, clean up storage and review Jobs.

## Do Lovable credits expire or roll over?

Yes, both. Unused monthly plan credits roll over while your subscription stays active, but they keep their original expiry date.

| Credit type | Expires |
| --- | --- |
| Monthly plan credits (monthly plan) | 2 months after they're issued |
| Monthly plan credits (annual plan) | 1 month after the annual period ends |
| Top-up credits (Pro and Business) | 12 months after purchase |
| Daily build credits and daily chat allowance | End of the day |

## What happens when you run out of credits?

Your published site stays live. AI features in your deployed app stop working, and apps that rely on the built-in backend can pause until you add credits. If you're mid-message, Lovable pauses and lets you add credits or wrap up.

## FAQ

**How many free credits does Lovable give you?** The Free plan gives 5 daily build credits, capped at 30 per calendar month, plus a daily chat allowance and monthly grants of 20 Cloud credits, 4 AI credits and 1 connector credit.

**Does Plan mode cost credits?** Yes. Each Plan mode message costs 1 credit, plus any subagent research Lovable runs while planning.

**Do I get credits back if I revert?** No. Credits pay for the work Lovable did, so reverted messages still count.

**Does Try to fix cost credits?** Your first fixes are free. You get 10 free fixes across Try to fix and security findings, and each returns 24 hours after use. After that, fixes are billed as normal build usage.

**Where do I see what a single prompt cost?** Open the More options menu under Lovable's reply and read Credits used.

**Is hosting my published app free?** Lovable's docs say hosting your published app is free. Backend usage, AI features and managed connectors are billed separately as Run credits.

**Are credits refundable?** No. Lovable's pricing page says credits aren't refundable or redeemable for cash.

**Can I cap how much my team spends?** Yes. On paid plans, owners and admins can set limits and alerts in Workspace settings under Usage limits & alerts, including per-member limits.

## Sources

- Lovable Docs, Credits and usage: [https://docs.lovable.dev/introduction/credits-and-usage](https://docs.lovable.dev/introduction/credits-and-usage)
- Lovable Docs, Subscription plans: [https://docs.lovable.dev/introduction/subscription-plans](https://docs.lovable.dev/introduction/subscription-plans)
- Lovable Pricing: [https://lovable.dev/pricing](https://lovable.dev/pricing)
- Lovable Docs, Plan mode: [https://docs.lovable.dev/features/plan-mode](https://docs.lovable.dev/features/plan-mode)
- Lovable Docs, Project chat (Try to fix): [https://docs.lovable.dev/features/projects/chat](https://docs.lovable.dev/features/projects/chat)
- Lovable Docs, Version history: [https://docs.lovable.dev/features/projects/history](https://docs.lovable.dev/features/projects/history)
- Lovable Docs, Project usage and costs: [https://docs.lovable.dev/features/project-usage](https://docs.lovable.dev/features/project-usage)
- Lovable Docs, Prompting best practices: [https://docs.lovable.dev/prompting/prompting-one](https://docs.lovable.dev/prompting/prompting-one)
- Lovable Docs, Lovable MCP server: [https://docs.lovable.dev/integrations/lovable-mcp-server](https://docs.lovable.dev/integrations/lovable-mcp-server)

## Notes for Reed (not for posting)

- **Suggested meta title (47 chars):** Lovable Credits Explained: Stop Burning Credits
- **Suggested meta description (136 chars):** How Lovable credits work: daily and monthly grants, Plan vs Build mode costs, rollover and expiry, plus 10 ways to stop burning credits.
- **Target keyword:** lovable credits
- **Handles:** @Lovable verified from the X link on docs.lovable.dev (x.com/Lovable). @subsplash verified from the X link on subsplash.com (x.com/subsplash). In Discord, an @Lovable mention may not link to anything; check before posting.
- **Facts to check:**
  - Pricing page vs docs: lovable.dev/pricing lists the 'Build me a landing page, use images' example at 1.70 credits; the Credits and usage doc lists a similar example at 2.00. I left that row out and used only the three examples both pages agree on (0.50, 0.90, 1.20).
  - Plan prices (dollar amounts) are left out on purpose per your no-prices rule; the article links the pricing page instead. Add them if you want them.
  - Lovable says the monthly Cloud, AI and connector grants are 'a temporary offering and subject to change.' Recheck those numbers before publishing.

**FAQPage schema (JSON-LD, 8 questions):**

```json
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "How many free credits does Lovable give you?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "The Free plan gives 5 daily build credits, capped at 30 per calendar month, plus a daily chat allowance and monthly grants of 20 Cloud credits, 4 AI credits and 1 connector credit."
      }
    },
    {
      "@type": "Question",
      "name": "Does Plan mode cost credits?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Yes. Each Plan mode message costs 1 credit, plus any subagent research Lovable runs while planning."
      }
    },
    {
      "@type": "Question",
      "name": "Do I get credits back if I revert?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "No. Credits pay for the work Lovable did, so reverted messages still count."
      }
    },
    {
      "@type": "Question",
      "name": "Does Try to fix cost credits?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Your first fixes are free. You get 10 free fixes across Try to fix and security findings, and each returns 24 hours after use. After that, fixes are billed as normal build usage."
      }
    },
    {
      "@type": "Question",
      "name": "Where do I see what a single prompt cost?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Open the More options menu under Lovable's reply and read Credits used."
      }
    },
    {
      "@type": "Question",
      "name": "Is hosting my published app free?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Lovable's docs say hosting your published app is free. Backend usage, AI features and managed connectors are billed separately as Run credits."
      }
    },
    {
      "@type": "Question",
      "name": "Are credits refundable?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "No. Lovable's pricing page says credits aren't refundable or redeemable for cash."
      }
    },
    {
      "@type": "Question",
      "name": "Can I cap how much my team spends?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Yes. On paid plans, owners and admins can set limits and alerts in Workspace settings under Usage limits & alerts, including per-member limits."
      }
    }
  ]
}
```
