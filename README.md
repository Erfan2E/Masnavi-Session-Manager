# Masnavi Reading Session
### From a community's need to a working website, built with AI as a development partner

**Live site:** https://masnavi-session.masnavi.workers.dev<br>
**Language:** Persian (right-to-left)<br>
**Persian version of this report:** [README.fa.md](README.fa.md)

---

## In one paragraph

A community that gathers regularly to read Masnavi outgrew its room and needed a way to keep order. I noticed the need, defined what the solution had to be, designed it, and then worked with an AI assistant, Claude, to build, test and launch it. The result is a small website where anyone can announce their attendance from a phone in a few seconds, and where organizers can see and manage the list. This report tells the story of how it came about, the decisions I made along the way, and, plainly, which parts were mine and which were built by AI.

> **A note on honesty.** I did not write this software line by line. Claude, an AI assistant made by Anthropic, wrote the code, and I directed the work. What I contributed was the problem, the rules, the design judgment, the decisions, and the testing that decided whether the result was good enough. I have tried to make that division clear throughout, because I think it is the most useful thing a reader can know about how modern projects like this get made.

<!--
  Screenshots make this report much stronger. Add two or three here (the registration page, the confirmation
  page, the organizer's list), for example:
  ![Registration page](screenshots/register.png)
-->


---

## The need

Attendance at the Masnavi reading sessions grew well beyond what the room could hold, and order started to break down. Until then there had been no registration or attendance check of any kind, and nobody was tracking the numbers. We needed a system that could help keep order.

So I, Erfan, decided to build one, where each person who announces their attendance can see the room's capacity and which number they are.

The main point of the design was to let each person's own conscience (the superego) guide them in keeping order: if the session is already full and they have no pressing reason to be there, they can choose to stay away, without anyone having to say a word to them.

It brings two other benefits:

- **Catering and logistics:** the headcount is known, so it is much easier to work out what is needed for refreshments.
- **A record of sign-ins:** it shows who announced their attendance.

The fix was simple: **a single page that anyone can open on their phone, add their name to, and be counted, and a simple way for organizers to see and tidy the list.** A very simple, minimal system for monitoring and managing the session better.

## The idea, and the principles I set

Before any design or code, I wrote down what the solution had to respect. These principles guided every later decision:

- **Easy for everyone.** No accounts, no passwords for participants, no phone numbers, no verification. A name is enough.
- **Nobody is turned away.** A session has a capacity, but the website treats it as information, never as a gate. If the room is "full", the count simply keeps going, and the organizer decides what to do.
- **Honest counting.** The same person should not be counted twice just because they typed their name slightly differently, a real issue in Persian, where the same name can be written in several visually identical ways. And two people registering at the same moment should never be given the same place in line.
- **Always available.** The link will be shared in group chats and opened at all hours, so the site must never be "asleep" or cost money to keep running.
- **Proportionate security.** This is a community event, not a bank. Protect what matters, and do not burden people with complexity the occasion does not need.

Writing these down first turned a vague wish ("make registration easier") into something I could judge every proposal against.

## Finding a host

We needed somewhere reliable, free and simple, so we had to weigh the options:

- **[Vercel](https://vercel.com)**, a website hosting platform, did not work out: an account-verification requirement stopped us from opening an account.
- **[Render](https://render.com)** did not suit us either: its free tier goes to sleep after a quarter of an hour of inactivity, meaning the first person to open the link would wait. We could have kept it awake by sending it a request at regular intervals, but Cloudflare was a much better option and needed no such workaround.
- In the end we chose **Cloudflare** to host the site and **Neon** to store the list. Both have generous free plans, and the site does not go to sleep.

After signing in to both, I authorized the AI assistant to work with them and do the setup, while the decisions stayed with me.

## Safety, privacy and knowing when "enough" is enough

**Challenge: protection in proportion to a community event.** Solution: organizers need a password, everything people type is handled safely, secrets are kept out of the project, and the site sits behind the hosting provider's built-in protection against floods of traffic.

**Challenge: fake names or people treating the list as a joke.** Following these up requires some trace, without collecting more about people than necessary. A website cannot see a person's device identity or phone number, and an internet address identifies a connection, not an individual. Solution: a short-lived log (30 days) covering only registration attempts and organizer actions. After reviewing which details would genuinely help an investigation, five of them were removed.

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
- Designed the product and the system, which is to say the software design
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

## What might come next

These are ideas only, not features of the current version: handling several sessions, keeping a history of past sessions, announcements and scheduling, further tools for organizers, storing reading materials, discussions and handouts, and making the system smarter so that it works as an intelligent assistant. Each will depend on what the community actually needs.


---

*Licensed under the [MIT License](LICENSE).*
