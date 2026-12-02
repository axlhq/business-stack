# Websites, landing pages, forms and quizzes

## Fits

- A landing page for an offer, event, course or webinar; a small business site; a lead form or quiz funnel; a checkout page with a thank-you page.
- Pages are hosted and server-rendered, with SEO basics (robots.txt, sitemap, per-page noindex, OG fields, redirects), A/B tests, page revisions and traffic analytics.
- Forms, quizzes and checkout are native page elements. Every submission writes to the CRM contact.
- Own domain (SSL is automatic) or a platform subdomain to start. Domains can also be bought or transferred inside AXL.

Not a fit: a web app with its own logic and backend, or a site the person wants to keep as code in their own repo. If they only need a form, booking or checkout inside their own site, an AXL embed can still save work.

## Settle first

Ask only for what you cannot infer or default:

- the goal of the page and who it is for;
- brand: logo, colours, an existing site to match;
- what a form collects and what happens after a submission (tag, email, booking link, task);
- domain: an existing one, or a platform subdomain for now;
- live straight away, or a draft to review first.

## Best practices

Apply these by default and tell the person in a line which ones you used.

- **One page, one goal.** One main action, with the same button label in the header, the first screen and the footer. Two different labels for one action read as two choices.
- **The offer lands in the first screen.** A headline of two lines at most, one sentence under it, the main button visible without scrolling. Logo walls, feature lists and prices go lower down. These are the rules AXL's own page builder follows.
- **Build for the phone first.** 88% of visitor sessions on AXL sites are on mobile (measured on the platform, August 2026). Check the page at phone width before publishing.
- **A button says what happens next:** "Book a call", "Get the guide", never "Submit". Phone numbers are tappable links.
- **Ask for as little as you will use.** Name and email by default; every extra field needs a reason in the follow-up.
- **Every form gets a thank-you page and a follow-up.** A form on its own only creates the CRM contact. The thank-you page gives the next step (a booking link, a download, a messenger), and the page scenario sends the first message.
- **Never invent proof.** No made-up testimonials, ratings, client logos, numbers or prices. Leave a marked placeholder and ask the person for the real thing.
- **Keep it light and findable.** The main content visible within about 2.5 seconds, the page under about 1.6 MB, the first-screen image not lazy-loaded, one H1, a title of 30–60 characters and a description of 70–160, alt text on images. These are the targets of AXL's Site Check (axl.tech/tools/site-check).

## Build

Discover live. Today the path is `list_sites`, then `create_landing_site` or `create_site_page`, then `edit_site_page_html`, `preview_site_page` and a thank-you page.

- Check existing sites first. The recipe asks you to confirm with the person before creating another site.
- Page HTML writes need the guide token (`section="guide"`, then `guideAck`). Use the guide's native elements for forms, quizzes, checkout and booking widgets. A handwritten form renders fine and saves nothing.
- Site pages go live unless the person asked for a draft. Respect their choice.
- On Free, publishing needs a confirmed email, a custom domain needs a phone verified by SMS, the AXL badge stays, and forms may not ask for passwords or card numbers. See [plans and billing](plans-and-billing.md).
- Wire what happens after a submission with a page scenario. See [automations](automations.md).
- Standalone forms and quizzes have their own recipes. Read `get_quiz_item_schema` before adding fields.
- Domains: the domain recipe offers three routes (move DNS to AXL, add records at the current registrar, buy a new domain). Buying happens through a checkout link the person opens. Changes at their registrar are theirs to make.
- Images: `import_image_from_url`, the media library, or `generate_image` (billed, so ask first and pass `confirmSpend` only after a yes).

## Do not promise

- Automatic canonical tags or Twitter Cards. Add them through head HTML when needed.
- An instant sitemap refresh, or a blog engine with categories (a blog is pages under `/blog`).
- Permanent links for non-image files. Those links expire after 6 hours.

## Hand back

The public page link and the admin link from the tool result, the domain status, and what is still a draft.
