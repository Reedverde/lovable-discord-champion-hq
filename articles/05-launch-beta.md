# How do you launch a Lovable app and find good beta testers?

**Google Doc:** [DRAFT 5 — How do you launch a Lovable app and find good beta testers?](https://docs.google.com/document/d/1swmfhM1_3aNaw7EFvmDptUH_B1xEuoNHhmrhv6GCCuk/edit)

Mirrored from the [Lovable Discord Articles](https://drive.google.com/drive/folders/1CRQ1UaKQ8lu4puCIttZnUtjkdvUKwdWk) Drive folder. The Google Doc is the working copy. Edit the Doc first, then update this file. Open checks are in [open-flags.md](open-flags.md).

Test your app like a stranger would, run the security checks, and publish. Then soft-launch to a small group who already cares, share a clear beta ask that says what to test and how to report it, and add a simple feedback form inside the app. Announce widely only after real users get through it.

*A member guide for the @Lovable community, written by a Lovable Community Champion. Facts checked against Lovable's official docs on Nov 30, 2026.*

## TL;DR

- Walk your app like a stranger before anyone else sees it: every page, every form, a refresh after every save, a second user, and phone size.
- Run Lovable's security checks before your first publish and fix anything critical.
- A share link shows work in progress and expires. Publishing puts your app on the web.
- Start with one real user, then a small group, then the big announcement.
- A good beta ask says what the app is, who it's for, what to test, how long it takes and where to send feedback.
- Build a "Something wrong?" form into the app so feedback lands in your database, not scattered DMs.

## What should you check before you launch a Lovable app?

Test it the way a stranger would. Lovable's own guide gives a five-part check:

1. **Looks right.** Check every page, including empty states. What does the schedule look like with zero bookings?
2. **Works right.** Click every button and submit every form, including with wrong inputs.
3. **Data survives.** Refresh after every action that should save something.
4. **Access holds.** Sign in as a second user and confirm you can't see or change the first user's data.
5. **Phone-sized.** Switch the preview to Mobile view and repeat the important flows.

You can hand some of this to Lovable. Ask for outcomes, not clicks: "Test that submitting the booking form actually saves a booking that appears on the schedule page."

Then run the security checks and fix anything they flag as critical.

## What's the difference between sharing and publishing?

Sharing shows people your work in progress. Publishing puts your app on the web.

| Option | Who can open it | Good for | Limits on Free and Pro |
| --- | --- | --- | --- |
| Share a preview link | Anyone with the link, no Lovable account needed | Quick feedback on a draft | Links expire after 7 days |
| Publish, Invite only | People you add, after they log in to Lovable | A private beta | Up to 10 people per project |
| Publish, Public | Anyone with the URL | Open beta and launch | Check the Publish dialog for your plan's options |

Preview link guests can't edit anything, and you can choose whether each link allows comments. On Business and Enterprise, preview links can have a password and longer expirations.

One thing trips people up: your live site is a snapshot. After you make changes, click Publish, then Publish changes.

## Who should your first beta testers be?

Start with one real user, then the people who already care. Lovable's guide puts it well: the confusion of one real user is worth ten of your own test runs.

Imagine planning a dinner party. You don't test a new recipe on fifty guests. You cook it for two friends who will tell you the truth. Beta testing works the same way.

A good first circle:

- One person who matches your target user and has never seen the app
- Three to ten people who have the problem your app solves
- People in the @Lovable Discord who build similar things and will give specific feedback

## How do you ask for beta testers in the Lovable Discord?

Make the ask easy to say yes to. Busy people skip vague requests.

Include these six things in your post:

1. **What it is,** in one sentence.
2. **Who it's for.** "Small studio owners who take bookings by text."
3. **What to test.** "Sign up, book a session, cancel it."
4. **How long it takes.** "About ten minutes."
5. **Where to send feedback.** A form link, or the feedback form inside the app.
6. **What you'll do with it.** "I'll post what I changed next week."

Then follow through. Post the changes, and thank the people who helped by name in the thread.

## How do you collect feedback inside your app?

Build it in. Lovable's guide suggests this prompt:

> Add a small "Something wrong?" link in the footer that opens a form with one message field and an optional email field, and store submissions in the database.

Now feedback lands in one place. Pair it with Lovable's built-in Analytics, which shows visits, page views and traffic sources. Then build the one number that matters for your app into the app itself, such as completed signups or bookings.

If you're not ready to launch yet, the Lovable templates gallery at lovable.dev/discover includes a Waitlist Page template for pre-launch signups.

## What does a soft launch look like for a church or ministry app?

Launch to the people with time and buy-in first, then use the big moment to catch everyone else.

I build church websites and apps on @subsplash, and I use @Lovable for the smaller tools around them. Say a church builds a volunteer sign-up tool in Lovable. Here's the rollout I'd suggest:

1. **Staff first.** Have the people who will run it use it for a week. They find the confusing parts fast.
2. **Small groups next.** Small groups have more time than a Sunday service. Ask each leader to walk their group through signing up.
3. **Fix what you hear.** Use the feedback form. Republish.
4. **Then announce it to everyone.** By the time it's on the screen on Sunday, a good share of people already have it. Give everyone else a QR code and a few minutes during the service to scan it.

Ask one simple question at every step. Does this increase desire, decrease labor and decrease confusion for the person signing up? If not, change it before the big announcement.

Keep it connected to the church's main website and app so people can find it again next week.

## What should you do after launch?

Watch what people do, then let that pick your next feature. Lovable's guide says every new feature should trace back to something real: a user got stuck, a number stalled, or the same request came in twice.

Run an SEO review on the live site, set your site title, description and social share image, and consider a custom domain on a paid plan. A branded address reads differently when you share it.

## FAQ

**How do I share my Lovable app with beta testers?** Use a preview link for quick feedback, or publish as Invite only for a private beta. For a public beta, publish publicly and share the URL.

**How many people can I invite to an invite-only Lovable app?** On Free and Pro plans, up to 10 people per project. Business and Enterprise plans have more options.

**Do testers need a Lovable account?** Not for a preview link. Invite-only published apps require visitors to log in to Lovable.

**How long do Lovable preview links last?** On Free and Pro plans, they expire after 7 days.

**Why don't testers see my latest changes?** The live site is a snapshot. Click Publish, then Publish changes.

**What should I test before launch?** Every page and form, data saving after refresh, a second user's access, and the mobile view.

## Sources

- Lovable Docs, How to build a real product with Lovable: [https://docs.lovable.dev/tips-tricks/from-idea-to-app](https://docs.lovable.dev/tips-tricks/from-idea-to-app)
- Lovable Docs, Preview and test your app: [https://docs.lovable.dev/features/projects/preview](https://docs.lovable.dev/features/projects/preview)
- Lovable Docs, Control who can visit your published app: [https://docs.lovable.dev/features/website-access](https://docs.lovable.dev/features/website-access)
- Lovable Docs, Publish your Lovable project: [https://docs.lovable.dev/features/publish](https://docs.lovable.dev/features/publish)
- Lovable Docs, Subscription plans: [https://docs.lovable.dev/introduction/subscription-plans](https://docs.lovable.dev/introduction/subscription-plans)
- Lovable Docs, Analytics: [https://docs.lovable.dev/features/analytics](https://docs.lovable.dev/features/analytics)
- Lovable templates: [https://lovable.dev/discover](https://lovable.dev/discover)

## Notes for Reed (not for posting)

- **Suggested meta title (45 chars):** Launch Your Lovable App and Find Beta Testers
- **Suggested meta description (153 chars):** How to launch a Lovable app and find beta testers: test like a stranger, share vs publish, a beta ask template, in-app feedback and a church soft launch.
- **Target keyword:** launch lovable app beta testers
- **Handles:** @Lovable verified from the X link on docs.lovable.dev (x.com/Lovable). @subsplash verified from the X link on subsplash.com (x.com/subsplash). In Discord, an @Lovable mention may not link to anything; check before posting.
- **Facts to check:**
  - Pricing page vs docs conflict: lovable.dev/pricing lists the Free plan as 'Invite-only publishing', while the docs (website access, FAQ) say Free and Pro can publish Public by default. The table says 'Check the Publish dialog for your plan's options' instead of picking one. Please confirm.
  - The church rollout (staff first, small groups, then the service with a QR code) comes from your own soft-launch story; the 50 to 60% figure was left out on purpose.
  - The Lovable Discord is named as a place to find testers. If this posts inside the Discord itself, you may want to reword that line.

**FAQPage schema (JSON-LD, 6 questions):**

```json
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "How do I share my Lovable app with beta testers?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Use a preview link for quick feedback, or publish as Invite only for a private beta. For a public beta, publish publicly and share the URL."
      }
    },
    {
      "@type": "Question",
      "name": "How many people can I invite to an invite-only Lovable app?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "On Free and Pro plans, up to 10 people per project. Business and Enterprise plans have more options."
      }
    },
    {
      "@type": "Question",
      "name": "Do testers need a Lovable account?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Not for a preview link. Invite-only published apps require visitors to log in to Lovable."
      }
    },
    {
      "@type": "Question",
      "name": "How long do Lovable preview links last?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "On Free and Pro plans, they expire after 7 days."
      }
    },
    {
      "@type": "Question",
      "name": "Why don't testers see my latest changes?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "The live site is a snapshot. Click Publish, then Publish changes."
      }
    },
    {
      "@type": "Question",
      "name": "What should I test before launch?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Every page and form, data saving after refresh, a second user's access, and the mobile view."
      }
    }
  ]
}
```
