# Courses, membership and community

## Fits

- Online courses: lessons with text, hosted video, images and files; tests with auto-grading; homework with optional AI review against the author's instructions; certificates.
- Drip by enrolment day, weekday, cohort start or prerequisite; access that expires; cohorts.
- Selling a course, a plan, a library or a bundle through products and checkout.
- Community: spaces in sections, view/comment/publish permissions set by CRM filters, paid access through subscriptions, one login with the courses. One community per account.

Not a fit: SCORM packages, an app-store app, or automatic import of a course from another platform (lessons, video and tests are rebuilt).

## Settle first

- Structure: modules and lessons, and where the content comes from (their text, documents, videos).
- Access: free, paid, cohort, drip schedule, expiry.
- Tests, homework review and a certificate, if wanted.
- Draft for review, or published.

## Best practices

Apply these by default and tell the person in a line which ones you used.

- **Short lessons, one idea each,** with the task at the end of the lesson it belongs to. Short lessons are easier to finish and to come back to.
- **Open the first lesson the moment someone enrols,** and drip the rest, so the student starts while the purchase is fresh.
- **Drip by days, or set the account time zone to where students live.** Fixed-time openings use the account's time zone, not the student's.
- **Cohorts: decide which clock rules.** A cohort student must pass both the enrolment delay and the cohort delay. If the cohort schedule alone should apply, leave the enrolment delay off.
- **Bring back the stuck students.** Learning analytics marks a student stuck after 7 days without activity (the default). Check that list every week and message those students with a link to the lesson they stopped on.
- **Start the AI tutor in With Human Review mode,** and switch to Autopilot only when its drafts match the team's verdicts. In one account, a tutor on Autopilot kept rejecting correct answers until its reference answers were fixed.
- **Write the reference answer as the correct answer itself,** not as a list of what to check. The tutor treats it as the standard to judge against.
- **Keep auto-graded tests and AI homework review apart** when describing the course to students: a test scores itself, homework is reviewed.

## Build

Discover live. Today the path is `create_course`, `create_lesson`, `set_lesson_content`, `configure_lesson`, `configure_course`, then `sell_a_course` or `grant_course_access_to_contact`.

- Lesson theory HTML needs the guide token like page HTML.
- Lessons start as drafts. Publishing a course is a separate step and needs the publish permission.
- Creating content, publishing it, putting it in a product and granting someone access are four separate actions. Do only the ones the person asked for.
- Videos: upload them first. See [webinars-and-video](webinars-and-video.md).
- Keep auto-graded tests and AI homework review apart when describing the course.
- Community spaces and permissions are in the communications area of `capability_map`.

## Hand back

Admin links to the course and lessons, what is published, the product or checkout link if it is for sale, and who has access.
