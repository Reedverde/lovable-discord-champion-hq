# How do you prompt Lovable to get better results on the first try?

**Google Doc:** [DRAFT 3 — How do you prompt Lovable to get better results on the first try?](https://docs.google.com/document/d/1ceqkaQr-ladi_grwxx1Wb6eps93vlJfThwOilMbMBo8/edit)

Mirrored from the [Lovable Discord Articles](https://drive.google.com/drive/folders/1CRQ1UaKQ8lu4puCIttZnUtjkdvUKwdWk) Drive folder. The Google Doc is the working copy. Edit the Doc first, then update this file. Open checks are in [open-flags.md](open-flags.md).

Decide what you're building before you type. Tell Lovable who it's for, the one action users should take, and the look you want, using real copy instead of placeholders. Build one component at a time, say what must stay untouched, and end big requests by asking Lovable to ask you clarifying questions.

*A member guide for the @Lovable community, written by a Lovable Community Champion. Techniques checked against Lovable's official prompting docs on Nov 30, 2026.*

## TL;DR

- Answer four questions before your first prompt: what is it, who is it for, why will they use it, and what is the one key action.
- Add one line to big requests: ask Lovable to ask you questions first.
- Prompt by component, not by page.
- Use real words. Placeholder text hides layout problems.
- Name the style with clear words like minimal, premium, playful or calm.
- Every change prompt needs three parts: what to build, where it goes, and what to leave alone.
- Save your rules in Instructions so you stop repeating them.

## Why do first prompts in Lovable go wrong?

Most first prompts are vague, and vague ideas produce vague results. Lovable's own guide says it plainly: clear thinking leads to clear results.

Imagine walking into a restaurant and telling the server "bring me food." You'll get something. It probably won't be what you wanted. A first prompt like "build me a church app" or "make a SaaS dashboard" works the same way.

No magic prompt fixes that. Doing your thinking before you spend a credit does.

## What should you decide before your first prompt?

Answer four questions. Lovable's prompting guide lists them, and you can answer them with pen and paper, a voice note, or ChatGPT.

1. What is this product or feature?
2. Who is it for?
3. Why will they use it?
4. What is the one key action the user should take?

Then add one more filter for every page: does it increase desire, decrease labor and decrease confusion for the person using it? If a section doesn't do one of those three, cut it.

Plan the idea in ChatGPT or Claude before you open the project. It's how I work. That conversation holds the context, so by the time you bring it into Lovable you're asking for a clear build, not thinking out loud on credits. Lovable's MCP server lets tools like ChatGPT, Claude or Cursor create and change Lovable projects directly, so the plan can travel with its context.

## How do you write a strong first prompt?

Lead with the who, the what and the one action, then the look. Here's the pattern from Lovable's docs:

> Build a one-page site for a budgeting app targeted at Gen Z freelancers. The main CTA should be "Start Saving Smarter." Focus on a bold, expressive aesthetic with large text and punchy colors.

Then add this line to the end of any big request:

> Ask me any questions you need in order to fully understand what I want from this feature and how I envision it.

Lovable's guide says this one line often brings back questions you wouldn't have thought to answer. Plan mode works especially well for it, since it never changes code and costs 1 credit per message plus any subagent research.

## Should you prompt a whole page or one section at a time?

One section at a time. Lovable's docs compare it to Lego bricks: build a hero, review it, refine it, then move to the feature grid.

When something looks wrong, you fix one block instead of re-prompting the whole page. You also get reusable pieces.

| Approach | What you get | When to use it |
| --- | --- | --- |
| Whole-page prompt | Fast first draft, harder to fix one piece | A throwaway mockup |
| Component prompt | More control, easier fixes, reusable parts | Almost everything else |
| Plan mode first | A reviewed plan before any code changes | Big features, data changes, risky edits |
| Preview toolbar edit | A precise change to one selected element | Copy tweaks, spacing, one button |

## Why does real content beat lorem ipsum?

Real words show Lovable your intent and reveal layout problems early. A real headline might need two lines. A button might work better as a verb.

So write what your visitor would actually read:

> Hero section with headline: "Design Calmly." Subtext: "Turn stress into structure." CTA: "Start Building Free." Use a copy-centered layout with generous vertical spacing.

For church and ministry sites, this matters even more. "Plan your visit" and "Sunday at 9 and 11" tell Lovable far more than "Section 1."

## How do you control the look and feel?

Name the style with buzzwords early, and keep using them. Lovable's docs say terms like minimal, expressive, cinematic, playful, premium and developer-focused shape typography, spacing, shadows, corners and color.

Pick one direction, such as calm and elegant, bold and disruptive, or premium and sleek. Then pair it with details:

> Use a calm, wellness-inspired design. Soft gradients, muted earth tones, round corners, and generous padding. Font is "Inter". Overall tone should feel gentle and reassuring.

Once you settle on a style, save its keywords in your project Instructions. Lovable applies Instructions on every message, so new sections stay consistent.

## How do you change something without breaking what works?

Give every change prompt three parts: what to build, where it goes, and what must stay untouched. Lovable moves fast, and without boundaries a small request can spread into parts of the app that already work.

> Add a filter dropdown to the orders table so users can filter by status. Only change the orders page. Keep the table's existing styling and leave the rest of the app unchanged.

Speak in small UI words. Say "a form with an email field and a rounded button," not "a signup section." Say "a modal with a success toast," not "a user interface."

For one exact element, use the preview toolbar to select it and describe the change. Use words like replace, update or adjust instead of "make this better."

## Where should your rules live so you stop repeating them?

Put them in Instructions. Lovable has workspace, project and personal Instructions, and they're available on all plans.

- **Workspace Instructions** hold shared rules across projects, up to 10,000 characters.
- **Project Instructions** hold this app's purpose, terms and decisions.
- **Personal Instructions** hold your own preferences, visible only to you.

Good things to save: your brand colors and fonts, your style keywords, your audience, and lessons from bugs you've already fixed.

## FAQ

**What's the best first prompt for Lovable?** State what it is, who it's for and the one key action, describe the style, and end with a request for clarifying questions.

**Should I use Plan mode or Build mode first?** Use Plan mode for bigger or riskier changes. It writes a plan you review and approve, and it never modifies your code.

**How long should a Lovable prompt be?** Long enough to cover what to build, where it goes and what to leave alone. Clarity matters more than length.

**Can I write prompts in ChatGPT or Claude and use them in Lovable?** Yes. You can paste them in, or connect those tools through Lovable's MCP server so they can create and change projects directly.

**Why does Lovable change parts I didn't ask about?** Usually the prompt had no boundary. Add a line like "Only change this page. Leave the rest of the app unchanged."

**How do I keep the design consistent across pages?** Save your style keywords and brand rules in project Instructions.

## Sources

- Lovable Docs, Prompting best practices: [https://docs.lovable.dev/prompting/prompting-one](https://docs.lovable.dev/prompting/prompting-one)
- Lovable Docs, Plan mode: [https://docs.lovable.dev/features/plan-mode](https://docs.lovable.dev/features/plan-mode)
- Lovable Docs, Instructions: [https://docs.lovable.dev/features/knowledge](https://docs.lovable.dev/features/knowledge)
- Lovable Docs, Lovable MCP server: [https://docs.lovable.dev/integrations/lovable-mcp-server](https://docs.lovable.dev/integrations/lovable-mcp-server)
- Lovable Docs, How to build a real product with Lovable: [https://docs.lovable.dev/tips-tricks/from-idea-to-app](https://docs.lovable.dev/tips-tricks/from-idea-to-app)
- Lovable Docs, Credits and usage: [https://docs.lovable.dev/introduction/credits-and-usage](https://docs.lovable.dev/introduction/credits-and-usage)

## Notes for Reed (not for posting)

- **Suggested meta title (46 chars):** How to Prompt Lovable for Better First Results
- **Suggested meta description (149 chars):** Prompt Lovable for better first results: plan four answers, prompt by component, use real copy, name the style, set boundaries and save Instructions.
- **Target keyword:** how to prompt lovable
- **Handles:** @Lovable verified from the X link on docs.lovable.dev (x.com/Lovable). @subsplash verified from the X link on subsplash.com (x.com/subsplash). In Discord, an @Lovable mention may not link to anything; check before posting.
- **Facts to check:**
  - Example prompts in blockquotes are copied from Lovable's Prompting best practices doc (one hero example has 'with Lovable' trimmed from the subtext). They are not your quotes.

**FAQPage schema (JSON-LD, 6 questions):**

```json
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "What's the best first prompt for Lovable?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "State what it is, who it's for and the one key action, describe the style, and end with a request for clarifying questions."
      }
    },
    {
      "@type": "Question",
      "name": "Should I use Plan mode or Build mode first?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Use Plan mode for bigger or riskier changes. It writes a plan you review and approve, and it never modifies your code."
      }
    },
    {
      "@type": "Question",
      "name": "How long should a Lovable prompt be?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Long enough to cover what to build, where it goes and what to leave alone. Clarity matters more than length."
      }
    },
    {
      "@type": "Question",
      "name": "Can I write prompts in ChatGPT or Claude and use them in Lovable?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Yes. You can paste them in, or connect those tools through Lovable's MCP server so they can create and change projects directly."
      }
    },
    {
      "@type": "Question",
      "name": "Why does Lovable change parts I didn't ask about?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Usually the prompt had no boundary. Add a line like \"Only change this page. Leave the rest of the app unchanged.\""
      }
    },
    {
      "@type": "Question",
      "name": "How do I keep the design consistent across pages?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Save your style keywords and brand rules in project Instructions."
      }
    }
  ]
}
```
