# Vocis Medical Templates

An open library of clinical note templates in the [Vocis](https://nordistech.ca) template
format — JSON documents with dictation fill-in fields, usable with the Vocis dictation
device or as plain structured note templates.

## Contents

```
templates/
  emergency-medicine/        Adult ED medical-decision-making (MDM) templates
  emergency-medicine-peds/   Pediatric ED MDM templates
```

Directories are organized by specialty; new specialties get a new directory as content
arrives. Each template is one JSON file:

```json
{
  "schema_version": 1,
  "id": "chest-pain-mdm",
  "name": "Chest Pain MDM",
  "trigger": "insert chest pain mdm",
  "section": "assessment",
  "body": "... narrative with [fill-in] and [choice a/choice b] fields ...",
  "source": {
    "name": "WikEM",
    "url": "https://wikem.org/wiki/MDM_for_different_chief_complaints#Chest_pain_MDM",
    "license": "CC BY-SA 4.0",
    "modified": true
  },
  "created": "2026-07-28"
}
```

The `body` is plain text with embedded markers: `[label]` is a free-text dictation field,
`[option a/option b]` is a constrained choice. `\` escapes a literal `[`, `]`, or `/`
inside a marker. An optional `field_hints` key (object: field index as a decimal string →
list of spoken synonym phrases) gives the recognizer anchor terms for locating a field's
content in dictation; without it, the field label is the anchor.

## License and attribution

Everything in this repository is licensed under
[Creative Commons Attribution-ShareAlike 4.0 International](https://creativecommons.org/licenses/by-sa/4.0/)
(see `LICENSE`).

The current template set is adapted from [WikEM](https://wikem.org), The Global Emergency
Medicine Wiki, under the same license family (WikEM publishes its content under CC BY-SA —
see [WikEM:Copyrights](https://wikem.org/wiki/WikEM:Copyrights)). The material has been
modified: restructured into the Vocis template format, with placeholders converted to
fill-in fields and light copy-editing. **Attribution travels inside each file**: every
adapted template carries a `source` key naming the origin, the specific source page, the
license, and that it was modified — so a template stays attributed wherever the file goes,
including imported onto a device. Each directory's `ATTRIBUTION.md` is a generated,
human-readable index of those keys. **WikEM does not endorse this project or its use of
the material.**

## Disclaimer

These templates are documentation aids for clinicians, provided for informational purposes
only. They are not medical advice, not a clinical decision tool, and no substitute for
clinical judgment or institutional protocols. Review and adapt every template to your own
practice before use. Provided as-is, without warranty of any kind (see `LICENSE`).

## Contributing

Contributions are welcome — new templates, corrections, and new specialties. See
`CONTRIBUTING.md`. By submitting a contribution you license it under CC BY-SA 4.0.
