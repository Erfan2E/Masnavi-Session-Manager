# Masnavi Reading Session
### From a community's need to a working website, built with AI as a development partner

**Live site:** https://masnavi-session.masnavi.workers.dev · **Language:** Persian (right-to-left) · **Persian version of this report:** [README.fa.md](README.fa.md)

---

## In one paragraph

A community that gathers regularly to read Masnavi needed a simpler way to know who is coming. I noticed the need, defined what the solution had to be, designed it, and then worked with an AI assistant, Claude, to build, test and launch it. The result is a small website where anyone can announce their attendance from a phone in a few seconds, and where organizers can see and manage the list. This report tells the story of how it came about, the decisions I made along the way, and, plainly, which parts were mine and which were built by AI.

> **A note on honesty.** I did not write this software line by line. Claude, an AI assistant made by Anthropic, wrote the code, and I directed the work. What I contributed was the problem, the rules, the design judgment, the decisions, and the testing that decided whether the result was good enough. I have tried to make that division clear throughout, because I think it is the most useful thing a reader can know about how modern projects like this get made.

<!--
  Screenshots make this report much stronger. Add two or three here (the registration page, the confirmation
  page, the organizer's list), for example:
  ![Registration page](screenshots/register.png)
-->

---

## The need

Masnavi reading sessions are recurring gatherings. Like many community events, their attendance was handled by hand: someone collects names, someone counts, someone checks for repeats. It works, but it takes effort from the organizers, mistakes creep in, and the people attending have no easy way to know their place has been noted.

I saw that this was a small, real problem with a clear fix: **a single page that anyone can open on their phone, add their name to, and be counted, and a simple way for organizers to see and tidy the list.**

<!-- Optional: add a sentence or two here about how you personally came to notice this (your role in the community, a moment that made it obvious). A personal detail makes this section far more convincing. -->

## The idea, and the principles I set

Before any design or code, I wrote down what the solution had to respect. These principles guided every later decision:

- **Easy for everyone.** No accounts, no passwords for participants, no phone numbers, no verification. A name is enough.
- **Nobody is turned away.** A session has a capacity, but the website treats it as information, never as a gate. If the room is "full", the count simply keeps going, and the organizer decides what to do.
- **Honest counting.** The same person should not be counted twice just because they typed their name slightly differently, a real issue in Persian, where the same name can be written in several visually identical ways. And two people registering at the same moment should never be given the same place in line.
- **Always available.** The link will be shared in group chats and opened at all hours, so the site must never be "asleep" or cost money to keep running.
- **Proportionate security.** This is a community event, not a bank. Protect what matters, and do not burden people with complexity the occasion does not need.

Writing these down first turned a vague wish ("make registration easier") into something I could judge every proposal against.

## Design before building

I asked for flows and wireframes before anything was built, and reviewed them in several rounds. Looking back, most of my feedback was about **taking things away**: a progress bar that quietly suggested "full" when the whole point was that no one is turned away, an error box, a decorative circle, a loud counter. The direction I held to was *clean, modern, elegant, minimal.*

Two decisions from this stage show the kind of thinking I contributed:

- **The confirmation tells you where you stand.** Rather than a bare "registered", the page shows your position among those present, for example "33 of 40". It reassures people without ever saying "full".
- **Words matter.** I rewrote the interface language more than once. The page now says *announce attendance* (اعلام حضور) rather than *sign up*, and calls the counter *those present* (حاضران). The change was tiny to make and large in how the page feels: it sounds like an invitation, not an administrative form.

## Finding a home for it

I needed somewhere free, reliable and simple. This turned into a small exercise in weighing trade-offs under real constraints:

- One popular platform would not let me complete sign-up because of an account-verification requirement.
- Another had a free tier that goes to sleep after a quarter of an hour of inactivity, meaning the first person to open the link would wait. For a registration link, I decided that *consistent availability matters more than power*, so I rejected it.
- I chose **Cloudflare** to host the site and **Neon** to store the list, both with generous free plans and no sleeping.

I signed in to both and authorized the AI to work with them on my behalf, which meant I could stay in the role of decision-maker while the assistant did the setup.

## Building with AI as a partner

This is the part I find most interesting to describe, because it is a way of working I think will be increasingly common.

My role was something like a product owner working with a very fast engineer. I explained the need and the rules, reacted to proposals, and made the calls. The AI proposed solutions, built them, deployed them and explained its reasoning when I asked. When something was not right, I said so and we changed it, sometimes several times. The AI built two earlier versions that we discarded before settling on the simplest approach that met the principles above.

What I did **not** do is accept anything on trust. I asked pointed questions: how private is this, could someone attack it, is a flood of requests something to worry about? I asked for an honest opinion on whether the activity logs we added would actually be useful, and, based on the answer, chose to *collect less*. Good collaboration with AI, in my experience, is less about getting it to produce things and more about knowing what to ask, what to reject, and what to verify.

## The most valuable moment: finding a flaw by testing

After the site went live I tested it the way a real organizer would. I registered four people, removed two, then registered two more. The last person was told they were "6 out of 40", even though only four people were present.

Nothing was broken in the usual sense. The original rule, that every registration number is permanent and never reused, was perfectly logical, and it was my own specification. But it made the page promise something false: *your position among those present.* I decided the position should always equal the **current number of people present**, so with 20 registered and 10 removed, the next person is number 11, and simultaneous sign-ups must still never share a place. The AI implemented the change and verified it against the real system.

I also made the trade-off explicit: a position shown earlier can become out of date after someone is removed. For this event, that is a better compromise than showing a number that makes no sense.

This episode is why I value testing as a product skill: a rule can be consistent on paper and still be wrong for the person looking at the screen.

## Safety, privacy and knowing when "enough" is enough

For a community event I chose **proportionate** protection: organizers need a password, everything people type is handled safely, and secrets are kept out of the project. The site sits behind the hosting provider's built-in protection against floods of traffic.

I also wanted a record in case someone submitted fake names or treated the list as a joke. I asked exactly what a website like this can and cannot know about a visitor. The honest answer was reassuring: it cannot see a person's device identity or phone number, and an internet address identifies a connection, not an individual. I kept a short-lived log (30 days) of registration attempts and organizer actions only, and then, after a candid review of which details would genuinely help an investigation, I removed five of them. Collecting less data is a decision, and I tried to make it deliberately.

## Where things stand

- The site is **live and working**, fully in Persian and designed for phones.
- Participants announce attendance with a name; the counter updates live; registration never closes because of capacity.
- Organizers can see the list in order or alphabetically, remove entries, and change the capacity.
- The system has been verified with automated tests and by my own testing of the live site.

**What it deliberately does not do:** it does not verify who someone is, and it cannot prevent a determined person from typing fake names. It is designed so that misuse is visible and easy to correct rather than impossible. I also have not yet added a short note on the public page explaining that connection details are kept for 30 days; that is the first thing I would add next, along with a gentler update rate for the live counter.

## Who did what

**My contribution**
- Identified the need and defined the goal and principles
- Set the product rules and made every product decision
- Directed the design through repeated review, and chose the final wording
- Chose the hosting after weighing real constraints, and set up the accounts
- Tested the live site, found the numbering flaw and decided how it should work
- Asked the security and privacy questions and decided how much protection was proportionate
- Decided what information to collect, and what to stop collecting

**What the AI (Claude) did**
- Drew the wireframes and flows and applied my revisions
- Wrote all of the code and the automated tests
- Set up the database and deployed the site
- Analyzed risks and explained what could and could not be known about visitors
- Drafted this report from the project's history, which I reviewed and edited

I did not write the application code, and I would not describe myself as its programmer. I would describe myself as the person who defined the problem, shaped the solution, and was accountable for whether it worked.

## What I learned

<!-- This is a draft based on what actually happened in the project. Edit it so every point is genuinely yours, and delete any that is not. -->

- **A need is not a solution until it has rules.** Writing the principles first saved me from endless debates later.
- **Constraints are useful.** Being blocked on one platform and wary of another pushed me toward a simpler, better choice.
- **Testing is where the real requirements show up.** My own specification contained a mistake I could only see by using the product.
- **Working with AI means owning the decisions.** The skill is not in getting code written but in framing the problem, judging proposals, asking uncomfortable questions and refusing to accept what I had not verified.
- **Restraint is a feature.** Much of what made this site good was what we chose not to include.

## What might come next

These are ideas only, not features of the current version: handling several sessions, keeping a history of past sessions, announcements and scheduling, and further tools for organizers. Each will depend on what the community actually needs.

---

*The code that runs the site is in the [`app`](app) folder for anyone curious. It is not needed to understand the project.*

*Licensed under the [MIT License](LICENSE).*
