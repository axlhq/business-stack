# Moving an existing website to AXL

## Fits

- A small-business site on another platform (WordPress, Wix, Squarespace, a page builder, hand-written HTML) that the person wants to host on AXL together with booking, chat, forms and payments.
- The move is a copy with fixes: each page is reproduced on AXL as it is today (its texts, pictures, logo, colours, menu and footer, in the same order), at the same address, and only then improved. The person approves it before it replaces the old one.
- Around the pages: a booking page in place of the old scheduler, native forms that write to the CRM, the website chat with an AI agent, checkout, email. Read the reference of each part before building it.

Not a fit: a large shop with stock and marketplace sync, a web application with its own logic, or a site the person wants to keep as code in their own repository.

An online store on Shopify stays on Shopify: do not offer to move it. Its pages, products, checkout and domain stay where they are; set up next to it what the store does not do (booking, site chat, contacts, email, courses) and tell the person where to put each link or chat code in the store. If they ask to move a small, simple shop anyway, say plainly that AXL's checkout covers simple cases only and let them decide.

## Settle first

- **How big the site is.** Read its sitemap (or collect the pages from the menu, the footer and the links). A site of a few pages is moved whole. A site with a blog, a catalogue or an archive of hundreds of pages is not: name that section and its size to the person, move the main pages, and agree what happens to the rest (move later, redirect, or drop) before anything else.
- Which parts they want now: pages only, or booking, chat, forms, payments too.
- What they already use (scheduler, email service, payment provider, course platform, video host) and what should stay where it is.
- If they bring an audit of the site or a list of fixes, apply it while rebuilding: new titles, descriptions, headlines, the fixes page by page.
- Whose step each thing is: the account sign-in, the payment provider, messenger channels, phone numbers and the domain registrar are always the person's.

## Build

Discover live, as for any site: [websites](websites.md) covers pages, forms and publishing.

- Check which sites exist in the account first. Do not create a second site next to one that is already there without asking.
- **Copy, do not redesign.** The person asked for their site on a new host, not for a new site. A page that looks different, says different things or shows different people is a failed move, however good it looks.
- **Invent nothing.** No new facts, numbers, people, reviews, services or prices, and no generated pictures of people. What cannot be copied is named to the person and left out.
- Fixes (new titles, a clearer first screen, a working form) are made on the copy, one by one, and listed to the person.
- **Keep every address.** A page at `/services/` on the old site is `/services/` on AXL. Search rankings and old links depend on it.
- Bring the pictures into the account's media library from their current addresses, and keep their descriptions.
- Forms, booking and checkout are the exception to copying: they become native elements. A hand-written form saves nothing.
- Everything is created as a draft. Send preview links and publish only after a yes.
- **The domain moves last**, after the person approved the pages. Before it moves, every address of the old site has either the same path on AXL or a 301 redirect to its new address: one hop, and never everything to the home page.
- After the switch, open the old addresses and confirm each answers 200 or one redirect.

## Do not promise

- A copy of everything. A custom feature, a members' area, a shop's stock or a large blog may not move, or may move later.
- That a course is imported: courses from another platform are rebuilt from the files the person gives access to (see [courses](courses.md)).
- That active subscriptions move by themselves: the person's customers may have to subscribe again (see [crm-and-payments](crm-and-payments.md)).
- That rankings will not change. Same addresses and redirects protect them; nobody can guarantee search results.
- A fixed time for the move.

## Hand back

The list of pages moved with their preview links, what was changed on each compared with the original, what is published and what is still a draft, the pages that were not moved and what was agreed for each, and the steps left for the person: the domain records to set, the provider and channel connections.
