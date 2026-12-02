# Booking pages (Calendly-style)

## Fits

- Consultations, intro calls, demos, sessions, classes with a seat limit.
- One host or a team with round robin by priority and workload.
- Availability rules: working windows, minimum notice, buffers, a closing date, a guest cap per slot. Guests book in their own time zone.
- Busy time hides slots: the host's bookings on other pages, timed tasks, events marked Busy in a connected Google or Microsoft 365 (Outlook) calendar, and any calendar shared as an ICS link. Busy time is read from those calendars.
- Locations: Zoom, Google Meet, Microsoft Teams (the person connects the account in the admin), phone or in person.
- Intake questions land on the contact record. Each booking also creates a task for the host.
- Guests reschedule or cancel themselves from the link in their confirmation and reminder emails; the booking keeps its answers.
- Shared as a link, embedded on any website with HTML, or placed on an AXL page.

Not a fit: hosting the call itself (AXL schedules it; Zoom, Meet or Teams runs it), or a booking screen the person is coding into their own app.

## Settle first

- Meeting name and length.
- Host or hosts, and round robin if a team.
- Working hours, time zone, minimum notice, buffers.
- Location: Zoom, Google Meet, Microsoft Teams, phone or in person.
- Intake questions.
- Paid or free. Payment is a separate step (see below).
- Confirmation and reminder messages: channel and timing.

## Best practices

Apply these by default and tell the person in a line which ones you used.

- **One booking page per person who takes calls.** Never a "preferred specialist" field on one page. For a team that shares the work, use round robin.
- **Set hours and time zone on purpose.** A new page defaults to Monday to Friday, 9:00 to 18:00 in the account's time zone. Confirm the real hours per host before sharing the link.
- **Connect the host's calendar before sharing.** Otherwise slots stay open while the host is busy elsewhere.
- **Keep the form short.** Email and first name by default, a phone field only for phone calls, and only the intake questions the host will actually read before the call.
- **Add a minimum notice and a buffer** so nobody books a slot the host cannot prepare for, and calls do not run back to back.
- **Keep the 30-minute reminder, and add one the day before** for meetings booked more than a day ahead. Every reminder carries the reschedule link, so a guest who cannot come moves the meeting instead of not showing up.
- **Put the booking link where the decision is made:** on the thank-you page after a form, in the welcome email, and in the AI chat agent, which can book into attached pages.
- **Mark every meeting Held or No-show.** The no-show share, late cancellations and money after the meeting in the meeting analytics are counted from those marks.

## Build

Discover live. Today the path is `list_meetings`, then `create_booking_page`, `set_meeting_weekly_schedule`, `configure_booking_page` and `get_booking_page_url`.

- A booking page is public as soon as it is created. Settle the details first, or tell the person it is already reachable.
- Get the shareable link from `get_booking_page_url`. To put the widget on an AXL page, use the native meeting element from the page guide.
- A new booking page arrives with its automation: an email to the guest on booking and a reminder 30 minutes before the start, both with system texts. Read it before adding steps, give those emails real copy before you say reminders are set, and add more reminders, texts or chat messages as nodes in it. See [automations](automations.md).
- Paid sessions: create the product and order first, then send the booking link after payment through a scenario. Deposits work as partial payments. See [crm-and-payments](crm-and-payments.md).
- Zoom, Teams and calendar accounts are connected by the person in the admin. Send them the link; do not ask for their credentials.

## Do not promise

- That bookings are written into the host's own calendar. Busy time is read from it; check the live schema before saying more.
- That AXL runs the video call.

## Hand back

The booking link, the admin link, which reminders are set, and whether the page is already public.
