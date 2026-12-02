# Email campaigns and follow-ups

## Fits

- Broadcasts to CRM segments or dynamic lists: newsletters, launches, announcements.
- Follow-up sequences as scenarios, for example "opened but did not click", abandoned checkout, webinar reminders.
- One campaign can also reach chat channels; the first successful delivery wins.
- Sending from the built-in profile (no DNS work) or from the person's own domain or SMTP.
- One-click unsubscribe, stop lists, bounce suppression, test sends, a sent log and revenue per broadcast.

Texts (SMS) are a separate channel. An AXL phone number can text in the US and Canada once it is registered with the carriers (a paid 10DLC registration for local numbers, a free verification for toll-free ones); texts are billed per segment from the balance. The person's own Twilio or RingCentral account also works as an SMS channel. Texts need the recipients' consent, and registering the number is the person's step in the admin. See [chat-and-voice](chat-and-voice.md).

## Settle first

- Audience: which segment or list, and roughly how many people.
- Sender: built-in profile, or their domain (DNS records to add first).
- Subject, content and the action you want readers to take.
- When: send now, or a scheduled time with its time zone.

## Best practices

Apply these by default and tell the person in a line which ones you used.

- **Mail the people who are still listening.** In seven large senders on AXL, the share of list addresses with any sign of life in the last 12 months (an open, a click, a login, a visit) ranged from 8% to 99%, and the biggest list had the lowest (September 2026). Send campaigns to recent openers, clickers and buyers; give the rest one re-engagement email, then stop.
- **Run the content check and follow it.** Keep the email under 102 KB (Gmail clips longer emails and hides the unsubscribe link), under 25 links, the subject under 80 characters, with a preheader, real text rather than one big picture, and no link shorteners. These are the rules of AXL's content check.
- **Check it in Gmail on a phone.** Gmail held 64% of recipients of email sent through AXL in a month of autumn 2026.
- **Send a real test** to an address you control and click every link. Opening the editor or choosing a recipient is not a test.
- **Judge by clicks, replies and revenue, not opens.** Apple Mail opens emails on its own, so open rates are inflated. AXL shows revenue per broadcast.
- **No advertising in transactional emails.** They also reach people who unsubscribed from marketing, which is exactly why they must stay transactional.
- **Send regular campaigns from the person's own domain** once its DNS records are verified, so replies and reputation stay with their brand.
- **One email, one action.** One main link or button, said in the subject and in the first lines.

## Build

Discover live. Starting recipes today: `list_email_profiles`, `check_email_content`, `create_email_template`, `create_scheduled_email_broadcast`, `control_broadcast_status`.

- **Creating a broadcast arms a real send. There is no draft state.** Create it only after the person approved audience, content and time.
- Use "send now" only when the person said so. Otherwise schedule it and tell them when it goes out and how to stop it.
- Count the audience with the same filter you will send to, and report the number before the send.
- Run the content check before scheduling.
- On Free, a mass email waits for AXL's review before it goes out, and mailings need a phone verified by SMS first. See [plans and billing](plans-and-billing.md).
- An own sending domain needs its DNS records added by the person, then verification, then a sender profile.
- Sequences and automated follow-ups are scenarios. See [automations](automations.md).

## Do not promise

Inbox placement or deliverability rates.

## Hand back

The broadcast admin link, the audience size, the scheduled time, and how to pause it.
