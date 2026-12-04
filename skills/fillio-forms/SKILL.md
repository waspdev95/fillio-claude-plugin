---
name: fillio-forms
description: Build, change and publish Fillio forms (surveys, RSVPs, sign-ups, orders, applications, quizzes) and read their responses with the Fillio MCP tools. Use when the person asks to make a form, change one, see who answered or summarize results.
---

# Working with Fillio forms

Fillio's tools act on the person's own Fillio account, with their role and plan.

## Making a form

- For a common form (wedding RSVP, job application, event registration, customer feedback), look for a template first with `list_templates` and create from its `template_id`; then adjust it with `edit_form`.
- Otherwise write the whole form in `create_form`'s `form`: a clear title, a one-line intro with the what, when and where, then the questions in the order people answer them.
  - Pick the narrowest type: `email`, `phoneNumber`, `date`, `number`, `radio` for one choice, `checkbox` for several, `starRating` for a rating.
  - Ask follow-ups only when they apply: `showWhen` on an earlier choice question (for example the number of guests only when someone is coming).
  - Use a `repeat` group for details asked once per person (each guest's name and meal).
  - Use `capacity` on an option for limited places, and `maxResponses` for a cap on replies.
- Give the person the share link and the edit link from the result.

## Changing a form

1. Read it with `get_form` to get the refs.
2. Send all the changes in one `edit_form` call. A choice question's `options` is the full new list; keep each existing option's ref so its answers stay with it.
3. On a published form the changes wait as unpublished changes. Tell the person, and call `publish_form` when they want them live.

## Reading responses

- "How many" questions: `list_responses` with `count_only` (and `filters` for one answer, `since` / `until` for a period).
- Overviews: `get_results_summary` gives each question's counts, percentages and averages.
- Individual answers: `list_responses`, paging with `next_cursor`.
- Many rows: `export_responses` gives a CSV link to hand to the person.
- Visits, sources and drop-off: `get_form_insights` (more than 2 days and drop-off need the Pro plan).

## Deleting

`delete_form` and `delete_responses` cannot be undone. Say exactly what will be deleted and wait for the person's yes before calling them.
