# Changelog

## 1.6.0 - 2026-12-01

- Best practices: every reference now has a "Best practices" section with the defaults the agent applies and names (websites, booking, CRM and payments, email, courses, chat and voice, automations, webinars and video). Numbers come from AXL's production data and carry their scope; the rest follow how the product works.
- Includes the `webinars` skill (also published on its own as [axlhq/webinar-skill](https://github.com/axlhq/webinar-skill)): a webinar playbook with benchmarks measured on 1.3M+ registrations on AXL.
- Corrected: guests reschedule or cancel bookings themselves from the email link; busy events in connected Google and Microsoft 365 calendars and ICS links hide booking slots; a new booking page arrives with an email on booking and a reminder 30 minutes before; AXL numbers can send texts after carrier registration; every webinar arrives with its own registration page and an active reminder automation.

## 1.5.0 - 2026-11-27

- New reference "Moving an existing website to AXL" (`site-move`), with its row in the skill's table: size the site first, copy each page as it is and only then fix it (nothing invented), keep every address, move the domain last with redirects, and what not to promise (a copy of everything, imported courses, unchanged rankings). An online store on Shopify is not offered a move: AXL is set up next to it.

## 1.4.1 - 2026-11-08

- Free plan now includes a monthly package of AI credits for AXL's built-in AI; AI is paid from the prepaid balance only after that package is used (README FAQ, plans and billing, chat and voice).

## 1.4.0 - 2026-10-19

- Free plan described as the plan new accounts start on, without the trial caveat.
- New first FAQ answer "Is it free?": what is free, what is limited on Free (with a link to axl.tech/pricing for the numbers), what is paid from balance; "Do I need an AXL account?" now says the agent builds with its own model.

## 1.3.0 - 2026-10-19

- "See it work": a 40-second demo recorded from a real MCP run (request, browser sign-in, page built and published, test signup, lead in the CRM).

## 1.2.0 - 2026-10-19

- README leads with the outcome: get more customers with the AI you already use. What you get today sits next to the free promise.
- New "Your first run" prompt with a clear definition of done, and a "One customer history" section.
- Real AXL admin screens replace the illustrated gallery; the banner shows a lead-generation run.

## 1.1.0 - 2026-10-19

- Free plan guidance: a new `plans-and-billing` reference (limits from the live billing recipe, what is paid from balance, step-by-step unlocks, reviewed mailings, the AXL badge, inactive-account removal) and "free to start" wording across the skill and README.

## 1.0.0 - 2026-10-19

- First release: the `business-stack` skill (runs on AXL) with references for connecting the MCP server, websites, booking, CRM and payments, email, courses, webinars and video, chat and voice, automations, and operation pitfalls.
- Installs through `npx skills`, the Claude Code and Codex plugin marketplaces, and as a Gemini CLI extension.
