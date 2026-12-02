# Automations (scenarios)

## Fits

- "When a form is submitted, tag the contact, send a welcome email and create a task."
- Booking confirmations and reminders, abandoned checkout, webinar follow-up for attendees and no-shows, subscription renewals, Instagram comment to DM.
- Triggers include orders, forms, page visits, comments, lessons, webinars and incoming webhooks. Actions send on email and chat channels, grant or revoke access, move a deal, create a task, or call a webhook (retried for 24 hours).
- A scenario can wait, listen for an event, and branch on segment conditions. It can also run in bulk on a saved segment.

## Settle first

- The trigger, the steps, the wait times and the branches, in plain words.
- Who it applies to, and whether it should run for people already in the account or only for new ones.

## Best practices

Apply these by default and tell the person in a line which ones you used.

- **Every form, booking and purchase gets a confirmation and a short follow-up,** one to three messages, each with one next step. A form or booking on its own sends nothing beyond its defaults.
- **Test on one contact before activating.** Run the flow on a test contact the person owns, read what it received, then activate. Events that happened while the automation was off are not replayed.
- **Before a bulk run, count the segment and read every step as it applies to those people today.** In one account, a year-old scenario run again on a large segment granted thousands of accesses that had already expired, because its end dates were never updated.
- **Keep conditions simple.** A condition built on nested dynamic lists is checked for every contact and slows the whole run. Save the segment once and test against it.
- **Messenger steps must fit the reply window.** A chat message sent more than about a day after the contact's last message needs a WhatsApp template or a message tag, or it fails for everyone outside the window.
- **Large runs take time.** Bulk starts are paced, so a run on tens of thousands of contacts can take a while. Tell the person, and never start it a second time to speed it up.
- **Name scenarios by trigger and result,** for example "Workshop sign-up: confirmation and reminders", so the person can find and switch them off later.

## Build

Discover live. Today the path is `create_entity_scenario`, `create_site_page_scenario` or `create_chat_channel_scenario`, then `create_scenario_node`, `configure_scenario_node`, `connect_scenario_nodes` and `activate_scenario`.

- Read the scenario already attached to the host (a page, webinar or channel) before creating another. Some arrive with default nodes.
- Fetch `get_scenario_node_schema` for each node type and run `check_scenario_node_payload` before writing a node.
- Link nodes with the source node's real output ports. A link can save and still never fire. Read the graph back.
- Nodes must be connected and the scenario active. Authoring, activating and running are separate steps, and a run can message real people. Activate only when the person asked for it.

See the scenario section of [operation pitfalls](operation-pitfalls.md).

## Hand back

The admin link to the scenario, whether it is active, and what will happen to whom.
