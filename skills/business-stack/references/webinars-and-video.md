# Webinars and video hosting

For the webinar playbook (registration, reminders, the room, the offer, follow-up, evergreen) and measured benchmarks, read the [webinars skill](../../webinars/SKILL.md). This file covers what AXL offers and how to build it.

## Webinars: fits

- Live webinars from the browser or OBS, with guests on stage, slides, chat moderation, hosts and moderators; a YouTube, Vimeo or Facebook link also works as the source.
- Evergreen (automated) webinars on a timeline with scripted chat and timed offer buttons, recurring on a schedule. A finished live webinar can become the template.
- Registration on the person's own domain with personal join links.
- Attendance, watch time, drop-off, orders, who registered and which channel brought them in, per webinar; watch time can drive follow-ups.

## Webinars: settle first

- Live or evergreen; date, time and time zone.
- What registrants receive and through which channels (email, a messenger, texts).
- An offer during the webinar, and the follow-up for attendees and no-shows.

## Webinars: best practices

The full set, with the numbers behind each, is in the [webinars skill](../../webinars/SKILL.md). The defaults to apply even when only this file is read:

- **Plan for about one registrant in four in the room.**
- **Keep registration open until the start and after it,** and push hardest on the day itself. On evergreen, always offer a session that starts within minutes.
- **After the form, invite people into a messenger** and send every reminder with their personal room link: on registration, an hour before, at the start, and 15 minutes in to those not in the room yet.
- **Make the offer while the room is full,** and follow up the same day by watch time; no-shows get the replay or the next session.

## Webinars: build

Discover live. Starting recipes today: `create_webinar`, `edit_webinar_page`, `get_webinar_links`, `register_webinar_participant`, `get_webinar_analytics`.

- Every webinar arrives with its own registration page and waiting room. Registering there creates the CRM contact and starts the webinar's automation. Give that page its look with `edit_webinar_page` and hand over `registrationUrl` from `get_webinar_links`; never build the address yourself.
- A form on another page of the person's site does not register anyone by itself. It needs a page scenario that registers the contact for the webinar on submission. Wire it and check it with a real submission.
- A new live webinar (or evergreen template) arrives with an active automation: the registration email with the join link, a reminder 1 hour before, and one 5 minutes before to people not yet in the room, all with system texts. Read it and give the emails real copy before adding steps. An evergreen session runs its template's automation.
- To also list the webinar in the account's event calendar, follow `schedule_calendar_event`; the webinar itself does not create that entry.
- Use the streaming options the account's webinar settings show. Do not promise audience capacity.
- Going on air, ending the broadcast and making a replay are the host's own actions in the room.

## Video hosting: fits

- Upload, or import from Drive, OneDrive, Dropbox or Zoom.
- A player with download protection and a moving watermark; embeds locked to listed domains or limited to courses and sites.
- Versions: replacing the current version updates every embed.
- Views, unique viewers, watch time, and "watched" as a condition for segments and automations.
- Automatic subtitles, and AI chapters built from them.

## Video hosting: best practices

Apply these by default and tell the person in a line which ones you used.

- **Upload the best source you have.** The player builds every lower quality from it. On Free, uploads are capped at 720p.
- **Turn on subtitles.** They serve people who watch with the sound off, and chapters need them.
- **Replace a video with a new version, not a new video,** so every page and lesson that embeds it updates.
- **Lock embeds to the person's domains and keep the watermark on paid content.** Do not call it copy protection.
- **Follow up on watching.** "Watched" is a segment and automation condition: thank the people who finished, nudge the ones who stopped.

## Video hosting: build

Discover live. Today the path is `upload_file`, `add_video_from_upload`, `mark_video_upload_complete`, `check_video_ready`, then `get_video_for_embedding` or `configure_video_access`.

- Uploads finish outside MCP: a raw PUT of file parts to pre-signed URLs, without the AXL Authorization header. If you cannot make HTTP requests, send the person to the admin to upload.
- Adding a video by URL takes direct file links, not YouTube or Vimeo pages.
- Wait for processing before embedding.

## Do not promise

DRM or download prevention, a ready-made replay page, or webinar capacity figures.

## Hand back

Admin links, the registration link, the schedule, and which reminders and follow-ups are active.
