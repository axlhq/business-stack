# Build the webinar on AXL

The live server decides what exists and how to call it: call `capability_map()` once per session, fetch one recipe per intent with `list_recipes(search="…")`, read `get_operation_schema` before every `invoke_operation`, and read back what you changed. The recipe names below are today's; if one is missing, search for the intent.

## The order

1. **Settle with the person:** live or evergreen; title; date, time and time zone; who the host is; the offer and its price; which messenger they use with customers.
2. **Create the webinar** (`create_webinar`). Give it a human `internalName`. It arrives with its own registration page, waiting room and an **active** automation (see below).
3. **Give the registration page its look** (`edit_webinar_page`), following [registration](registration.md): one goal, the date in the visitor's time zone, who speaks, three to five outcomes, the form.
4. **Rewrite the seeded reminders** with real copy, then add the steps the defaults lack (see below and [reminders](reminders.md)).
5. **Messenger after registration:** a connected chat channel and a webinar chatbot, set as the webinar's registration chatbot, plus the chatbot button on the thank-you step. The person connects the channel in the admin.
6. **The offer:** a product and its checkout (`create_product`, `sell_a_course` or the payment recipes), so the room button has somewhere to go. The person connects the payment provider.
7. **Follow-up by watch time:** branches after "webinar ended", or saved segments by watch time for a broadcast. See [offer-and-follow-up](offer-and-follow-up.md).
8. **Links:** `get_webinar_links` returns the registration link (for ads, posts, mailings) and the host and moderator entrances. Never build a webinar address by hand.
9. **After the run:** `get_webinar_analytics` returns registrations, show-up, the viewers curve, who registered (customers, past attendees, known contacts, new), where they came from, which channel brought them into the room, and sales during and after. Read the five numbers from [SKILL.md](../SKILL.md) and suggest one change.

## What the webinar already has

- **Registration page and waiting room:** form with email and first name, the date in each viewer's time zone, add to calendar. Registering creates the CRM contact and starts the webinar's automation.
- **Seeded automation, active from the start** (live webinar or a new template): registration message with the personal "Join webinar" link; reminder 1 hour before the scheduled start to everyone; reminder 5 minutes before to those not in the room. Each sends email (always) and the same text in the person's chat channel where they have one.
  - Edit those three message steps: point each at a custom email template in the account's style, and write the chat text. Do not edit the shared system templates: that changes every webinar in the account.
  - Create those custom templates with the transactional purpose and no promotion in them, so they also reach registrants who unsubscribed from marketing. Every email and chat text carries the personal link (`#Webinar.SiteLoginTokenLink#`), never the registration URL.
  - To add "at the start" and "15 minutes in" for people not in the room: the "webinar started" trigger filtered to people not in the room, and a timer 15 minutes after the start with the same filter, each linked to a message step. Do not add a second registration step or a second timer at an existing offset: the message would go twice.
  - Read the graph first (the webinar's scenario, then the scenario graph recipe), fetch `get_scenario_node_schema` for each node type, dry-run with `check_scenario_node_payload`, and read the graph back after linking. A link with the wrong output port saves and never fires.
- **An evergreen session has no automation of its own:** the template's runs for every session. Edit the template's.

## Traps

- **A form on the person's own landing does not register anyone.** It only creates a contact. To register from a landing: a page automation "form submitted → register for webinar" (this webinar), linked and active, plus a thank-you page as a child of the landing. Or simply link the landing's button to the registration link.
- **Registration restricted to a contact filter** silently stays open if the filter is malformed (HTTP 200). Read the setting back.
- **`duration` is in ticks**, not minutes (2 hours = 72000000000).
- **Chat text is chatbot markdown**, never HTML. Email HTML lives in the email template.
- **Messenger windows:** WhatsApp, Instagram and Facebook take a free-form message only within about a day of the person's last message; a later reminder needs an approved template or a tag. Say so when the person relies on WhatsApp reminders days ahead.
- **Texts and calls** need a registered number and the person's consent. Buying a number and registering it are the person's steps.
- **`register_webinar_participant`** is the admin "add participant" path, also how a host or moderator is seated. It is not self-registration and it does not replace the registration page.
- **Going on air, ending the broadcast and making a replay** are the host's actions in the room. You can prepare everything around them.
- **A broadcast to a segment sends on creation.** There is no draft. Count the segment, show the text, get a yes.

## Ask before consequences

Publishing the page, activating or changing an automation that messages real people, sending a broadcast, starting a call campaign and anything that spends money need the person's clear yes in chat. Connecting channels, payment providers, phone numbers and domains is the person's own step: give them the admin link from the tool result and wait.
