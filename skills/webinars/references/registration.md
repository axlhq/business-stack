# Registration: the page, the form, who to invite

The registration page has one job: turn a visitor into a registrant who knows when to come back. Everything else on it is in the way.

## The page

- **One goal, one button.** No menu to other pages, no second offer. The button says what happens: "Save my seat", not "Submit".
- **The first screen answers three questions:** what will I get out of this, when is it, how long does it take. A headline of two lines at most, a sentence under it, the date, the form or the button. Most visitors decide there.
- **Show the time in the visitor's time zone.** A webinar that starts "at 7 pm" starts at the wrong hour for half an international audience.
- **Say who is speaking and why them,** in two lines with a real photo.
- **Three to five things they will learn,** written as outcomes. Not an agenda.
- **Give a reason to come live, and keep the promise.** Something people get only in the room: a template, a checklist, a discount or a bonus at the end. Say it on the page and in every reminder, then hand it over on air. This comes from AXL's work with hosts, not from a measurement; it backfires when the promise is not kept.
- **Only true numbers.** No invented testimonials, attendee counts or countdowns that reset. If seats are not limited, do not say they are.
- **Check it on a phone first.** 88% of visits to sites on AXL come from phones.

## The form

- **Email and first name.** That is the default on AXL and enough to send every reminder.
- **A phone field only if it will be used.** On AXL, registrations with a phone number showed up no more often than those without one (live: 26% with a phone only, 32% with neither). The number helps only if a text or a call actually follows, with consent. If you add it, validate it and store it with the country code.
- **A consent line** for the messages you will send. Texts and calls need their own explicit consent.
- Every extra field costs registrations. Ask the qualifying questions in the room or in the follow-up.

## Right after the form

The page they land on after registering does three things, in this order:

1. **Confirms the date and time** in their time zone, with an **add to calendar** button.
2. **Invites them into a messenger** (WhatsApp, Telegram, Instagram, Facebook Messenger): one button, "Get the link and a reminder in WhatsApp". On AXL, registrants with a connected messenger showed up more often than those without: 51% against 13% on evergreen webinars with a phone number on file, and in 7 of 8 accounts where both groups were large enough to compare (medians 32% and 19%). On live webinars the gap is smaller (medians 37% and 27%, 4 of 7 accounts). Part of this is that keener people connect it. The other part is that a messenger reminder gets read.
3. **Says what happens next:** "We will email you the link. The room opens 10 minutes early."

## When to open registration, and when to push

On live webinars on AXL, show-up by how long before the start a person signed up:

| Signed up | Show-up |
|---|---|
| After the start | 81% |
| In the last 15 minutes | 61% |
| 15 to 60 minutes before | 31% |
| 1 to 24 hours before | 23–25% |
| 1 to 14 days before | 20–27% |
| More than 14 days before | 12% |

- **Do not close registration at the start.** A person who signs up while you are live walks straight into the room.
- **Put a large share of the promotion on the last day and the last hours:** the final email to your list, the story, the post, the ad budget. In 7 of 8 accounts, last-hour sign-ups showed up more often than those from 1 to 7 days before (medians 61% and 30%).
- **Two weeks is the outer limit** for opening registration. Past that, show-up halves.
- A long lead time is not a reason to skip promotion: it is the reason for the reminder sequence in [reminders](reminders.md).

## Who to invite

Show-up by who the registrant was at the moment of signing up (live webinars on AXL):

| Registrant | Show-up |
|---|---|
| Customer (bought before) | 34% |
| Came to one of your earlier webinars | 34% |
| Brand new contact | 31% |
| Already in your base, never came to a webinar | 16% |

- **A brand new lead from an ad is not "cold".** New contacts showed up almost as often as customers, and more often than existing contacts in 13 of 18 accounts.
- **The weak group is the old list.** People who have been in the base a while and never came show up half as often. Invite them, but do not plan the room from their registrations.
- **Serial no-shows:** people who registered before and never came show up about 12% of the time, against 28% for first-time registrants (medians; first-timers were higher in 14 of 14 accounts). After two missed webinars, send the replay or a shorter format instead of another registration.
- **Never mass-register a list** that did not ask. It makes the registration count look good, drags show-up down and sends reminders to people who did not sign up.

## Tag the traffic

- UTM tags on every ad and post link, so registrations and show-up can be read per source.
- On AXL, room links sent through messengers and SMS carry their channel automatically. Add `a_ch=<name>` to a room link you send somewhere else, and the statistics show which channel brought people into the room.

## On AXL

- Every webinar arrives with its own registration page and waiting room (form, date in each viewer's time zone, add to calendar). Registering there creates the CRM contact and starts the webinar's automation. Give that page its look; do not build a second one unless the person asks for a landing on their site.
- A form on the person's own landing does not register anyone by itself. It needs an automation step that registers the contact for the webinar. Wire it and test it with a real submission.
- The messenger step is "Registration via Chatbots" in the webinar's registration settings, plus a chatbot button on the thank-you page. The person connects the channel themselves.
- Registration can be limited to a contact filter, for a customers-only session.

Build path and traps: [build-on-axl](build-on-axl.md).
