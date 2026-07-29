# Contributing

Thanks for helping build an open clinical template library.

## The one binding rule

**By submitting a contribution (pull request, issue attachment, or otherwise) you license
it under [Creative Commons Attribution-ShareAlike 4.0 International](https://creativecommons.org/licenses/by-sa/4.0/),
and you confirm it is your own work or compatibly licensed.** If you adapt material from
elsewhere (a wiki, a colleague's template, a textbook), it must be CC BY-SA-compatible and
you must say where it came from so we can record attribution.

## Adding a template

1. Pick the specialty directory (or propose a new one in your PR).
2. One JSON file per template, filename = `id` + `.json`, following the format shown in
   the README: keys `schema_version` (1), `id` (kebab-case slug), `name`, `trigger`,
   `section` (`subjective` / `objective` / `assessment` / `plan` / `any`), `body`,
   `created` (YYYY-MM-DD), optionally `field_hints` (field index → spoken synonym
   phrases, lowercase; only where a phrase adds something the field label doesn't).
   No other keys.
3. Body markers: `[label]` for a free-text dictation field, `[a/b/c]` for a constrained
   choice (2+ options). Escape a literal `[`, `]`, or `/` inside a marker with `\`.
   Prefer a choice over free text when the sensible values are few — it reduces
   dictation error.
4. If your template adapts existing material, add a `source` key to the file —
   `{"name": ..., "url": ..., "license": ..., "modified": true}` — and a matching row to
   the directory's `ATTRIBUTION.md`. Original work carries no `source` key.

## Editing a template

Corrections and improvements to existing templates are welcome. Clinical-content changes
should say in the PR description why the change is right (a source is ideal). The file's
existing attribution stays.

## Style

- Write bodies as they should read in a finished note — complete sentences, standard
  medical abbreviations are fine.
- Field labels are short prompts ("age", "analgesic given"), not sentences.
- Keep one template per clinical situation; variants (admit vs discharge, adult vs peds)
  are separate templates.
