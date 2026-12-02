# Reminders: getting registrants into the room

About three registrants in four never come. Reminders are the cheapest lever on that number, and the room link is the reminder.

## What the data says

- **Arrival is late and spread out.** In 304 live rooms on AXL, counted from the scheduled start: 7% were in before the start, 30% came in the first 5 minutes, 18% in minutes 5 to 15, and 45% after minute 15 (16% after the first hour). A reminder at the start catches the first group. A reminder 15 minutes in catches the next.
- **People who are there early stay.** Of those in the room in the first five minutes, 86% were still there at minute 30 and 76% at minute 60.
- **The personal link brings people back.** On live webinars, 41% of attendees came into the room through their own link, 27% from a link in an email. Among those who signed up a day or more ahead, 53% came in by their own link, 36% from an email. That is a floor: only the last opening by link is recorded.
- **A messenger beats an inbox.** Registrants with a connected messenger showed up more often, most of all on evergreen webinars (see [registration](registration.md)).
- **A phone number alone does nothing.** It matters only if a text or call actually goes out.

## The default sequence

Every message carries the person's **own** room link, which signs them in without a password. Send each through email and, where the person has one, their messenger.

| When | Who | Message |
|---|---|---|
| Right after registering | Everyone | Confirmation: date and time in their time zone, add to calendar, the room link, "the room opens 10 minutes early" |
| The day before (if registered earlier) | Everyone | One line on what they will get, and the link |
| 1 hour before | Everyone | "Starting in an hour", the link |
| At the start | Not in the room | "We are live", the link |
| 15 minutes in | Not in the room | "You have not missed the main part", the link |

- **Send the start and +15 messages only to people not in the room yet.** People already watching should not get "we are live".
- **Short, with the link at the top.** These are read on a phone, in a hurry.
- **Same-day sign-ups** skip the reminders that are already past. Make sure the confirmation itself says when to come and carries the link.
- **Timing is a default, not a measured optimum.** Nobody has tested 1 hour against 2 hours on AXL data. Keep it simple and measure the effect on your own webinars.

## Email

Email carries most of the personal links on live webinars, so treat every reminder as a delivery vehicle for one link.

| Email | Subject, for example | Carries |
|---|---|---|
| Confirmation, right after registering | "You're in: <title>, <day> at <time>" | Date and time in their time zone, add to calendar, the personal link. The most important email: it arrives while they still care. |
| The day before | "Tomorrow at <time>: <title>" | One line on what they will get, the link |
| 1 hour before | "Starts in 1 hour: <title>" | The link, nothing else |
| At the start, not in the room | "We are live: <title>" | The link |
| 15 minutes in, not in the room | "Still time to join: <title>" | The link, what is coming next in the session |
| After, did not come | "The recording: <title>" | The replay or the next session |
| After, watched 60+ minutes | Your offer | See [offer-and-follow-up](offer-and-follow-up.md) |

- **The personal link, in every email, as the main button.** It opens the room already signed in. The registration page link asks them to register again and loses people at the door.
- **Never send one person's link to many.** Whoever opens a personal link enters as that person. In a mass email use the merge field, so each recipient gets their own; in posts and ads use the registration link.
- **The time goes in the subject**, in words people read at a glance: "in 1 hour", "now", "tomorrow at 6 pm".
- **The host's name as the sender**, the same for every email of the webinar.
- **No promotions in the reminders.** A reminder that only says when and where is a transactional email: it also reaches registrants who unsubscribed from your marketing. The sales emails after the webinar are marketing and respect unsubscribes.
- **Keep them light.** Short text, one button, the link also as plain text under it. Gmail clips an email over 102 KB and hides the rest, including the button.
- **Test it:** send each email to yourself and click the button. It must open the room already signed in.
- **Do not judge reminders by opens.** Apple Mail and some providers open emails automatically. What counts is whether people came into the room, and from which link.

## SMS

- Texts reach people who do not open email, but only when they are allowed to. In the US and Canada a number must be registered with the carriers first (10DLC for local numbers, a free verification for toll-free ones). Unregistered texts are rejected or silently filtered.
- **A registration with a phone field is not consent to text.** Collect it explicitly on the form.
- **Store numbers with the country code.** Ten digits after a "+" dial another country.
- One account sending through its own SMS provider saw 23% of a week's texts fail: regions not enabled for sending, invalid numbers, and people who had replied STOP. Check the provider's delivery log before trusting texts with the room link.
- Keep a text to one line and the link. Past 160 characters (70 with emoji or non-Latin letters) it is billed as two or more segments.

## Calls

A short reminder call reaches people who ignore everything else, but it costs money and needs prior consent. Use it for high-value webinars, only for registrants who agreed to calls, and inside local daytime hours. On AXL, a voice agent can make these calls; a person confirms each campaign.

## Messengers

- The messenger must be connected by the registrant (they opened the chatbot from the thank-you page). A phone number does not connect WhatsApp.
- WhatsApp, Instagram and Facebook allow free-form messages for about a day after the person's last message. A reminder sent later needs an approved template (WhatsApp) or a message tag. A reminder sent two days after registration with neither will fail.
- WhatsApp marketing templates are not delivered to US numbers. Use a utility template for webinar reminders.

## On AXL

- The personal link is the merge field `#Webinar.SiteLoginTokenLink#`. The standard webinar emails are transactional; a custom reminder template must be marked transactional too, and carry no promotion.
- Every new live webinar (and each evergreen template) arrives with its automation **already active**: a registration email with the personal "Join webinar" link, a reminder 1 hour before the scheduled start to everyone, and a reminder 5 minutes before to those not yet in the room. Each step sends email and, where the person has a chat conversation, the same message in that channel.
- Read that automation before adding reminders. To match the sequence above, add a step at the start and one 15 minutes after the start, both for people not in the room.
- Replace the system text with real copy. The defaults are placeholders.
- A "before" timer counts from the scheduled start. An "after" timer counts from the actual start and never fires if the webinar does not start.
- A timer fires within a 5-minute window. People who registered while the automation was off get no registration message.
- The webinar statistics show which channel each person's room link came through (email, SMS, WhatsApp and others). After a run, look at which reminders actually brought people in.

Build path and traps: [build-on-axl](build-on-axl.md).
