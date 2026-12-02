# Chat inbox, AI chat agents, phone and voice AI

## Chat: fits

- One operator inbox for messengers and social DMs (WhatsApp, Instagram, Telegram and others), tied to the contact record.
- An AI chat agent that answers from the person's instructions and files on chosen channels, helps customers book through attached booking pages, and hands off to the team.
- Instagram comment-to-DM automation.

## Chat: settle first

- Which channels, and whether they are already connected.
- What the agent should and should not answer, its sources, its tone, and when to hand off.

## Chat: best practices

Apply these by default and tell the person in a line which ones you used.

- **Test the agent on real questions before it goes live:** ten questions taken from past conversations, including ones it should refuse. Then enable it on one channel first.
- **Give it short, distinct knowledge.** In one account, hundreds of near-identical marketing pages filled every search slot and the agent answered "not in the knowledge base". One clear page per topic beats many similar ones.
- **Write when to hand off, and keep a person on the inbox.** An instruction alone does not guarantee a transfer, so someone on the team still watches the queue in working hours.
- **Keep the website chat's offline email on.** By default it goes 10 minutes after the visitor leaves, if they left an email, with the conversation in it; their reply by email lands back in the chat.
- **Keep the conversation rating on** and read it in chat analytics. It is asked when an operator closes the chat, or 2 minutes after an AI-only reply.
- **Plan messenger follow-ups inside the reply window.** WhatsApp, Instagram and Facebook allow free messages for about a day after the customer's last message. Later, WhatsApp needs an approved template and the others a message tag, or the message fails.
- **Use utility templates for reminders on WhatsApp.** Meta does not deliver marketing templates to US numbers.
- **Three buttons at most, short labels.** Messengers cut labels at 20 characters. Instagram button cards do not show on desktop, so check them on a phone.

## Chat: build

Discover live. Starting recipes today: `list_chat_channels`, `connect_chat_channel`, `list_ai_agents`, `create_chat_agent`, `configure_ai_agent`, `test_ai_agent`.

- The person connects channels in the admin. Never collect bot tokens, page tokens or passwords.
- A new AI agent is created disabled. It answers only when it is enabled and its channel list includes a connected channel. An empty list means it answers nowhere.
- Test the agent before enabling it on a live channel, and ask before enabling.
- Meta and WhatsApp rules apply: message templates and messaging windows. Facebook comment automation depends on Meta permissions.
- AI replies use AI credits: first the ones included in the plan, then the account balance. On Free, once the month's included credits are used, that means a topped-up balance; see [plans and billing](plans-and-billing.md).

## Phone and voice AI: fits

- Business numbers in the US and Canada, a browser softphone, recordings, transcripts and AI call summaries on the contact timeline.
- Voice agents for inbound reception, outbound calls, qualification, reminders and feedback calls. They can book into attached booking pages during a call.
- After a call, scenarios branch on answered, no answer, voicemail or the analysed outcome.

## Phone and voice AI: best practices

Apply these by default and tell the person in a line which ones you used.

- **Call only people who agreed to calls, inside local daytime hours.** Keep the campaign's calling window on. US and Canadian numbers are never called before 8:00 or after 21:00 their time, whatever the settings say.
- **Store every number with its country code.** In one account, numbers saved as "+" and ten digits were dialled as other countries, in the middle of their night.
- **Give the voice agent a script, the products and a booking page.** Without them it improvises: in one account an agent described a product that did not exist.
- **Decide what happens on voicemail** (the default is to hang up without a message) and keep retries few. In one account about a third of a month's calls reached voicemail.
- **Start with a small slice of the list** and listen to the first calls before calling the rest.
- **Texts follow the same consent rules as calls,** and the number must be registered with the carriers before it can text at all.

## Phone and voice AI: build

Discover live. Starting recipes today: `list_phone_numbers`, `check_telephony_prices`, `create_voice_agent`, `route_calls_to_ai_agent`, `call_contact_with_voice_agent`, `start_call_campaign`.

- Buying a number and enabling SMS are the person's steps in the admin.
- A voice agent works only when it is enabled and a number routes to it.
- Calls cost money and reach real people. Outbound calls need the called people's consent and the person's explicit go. Never start a call or a campaign without a yes in chat.
- Quote prices only from `check_telephony_prices`. Calls, SMS and numbers are paid from the balance on every plan.

## Do not promise

Call hold or transfer, numbers outside the US and Canada, latency figures, or a fixed setup time.

## Hand back

Admin links to the agent and numbers, which channels or numbers it is live on, and the steps left for the person.
