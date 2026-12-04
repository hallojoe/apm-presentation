---
name: summarize-presentation
description: Summarize this repository's APM presentation for attendees or presenters. Use when asked for a recap, key takeaways, a short talk overview, or a slide-by-slide summary of the APM deck.
---

# Summarize the APM presentation

Read the current deck each time so the summary follows edits to the presentation.

## Sources

Resolve these paths from the presentation repository root, not from this skill's
directory (APM deploys this skill into a different directory):

- `slides.js`: primary source. Read the ordered `slides` array, including titles,
  body content and speaker `notes`. Also read `exampleManifest` and `demos`, which
  supply the manifest and command walkthrough shown in the deck.
- `README.md`: presentation context, intended audience, timing and delivery notes.
- `assets/example-apm.yml`: the downloadable teaching example, when explaining
  the manifest or installation walkthrough.

If the deck cannot be found, ask for its location instead of summarizing APM from
general knowledge. Read the JavaScript as source; rendering the deck is optional.

## Write the summary

Follow the user's requested audience, language, length and format. Otherwise,
write a short opening paragraph followed by five key takeaways, around 200 words
in total. For a slide-by-slide request, use the actual slide order and number
slides from one; treat resource and closing slides as supporting material.

Explain the deck's central npm analogy, how `apm.yml`, `apm install` and
`apm.lock.yaml` fit together, the distinction between the six building blocks,
and the proposed small team pilot. Use the speaker notes to retain qualifications
that the visible slides abbreviate. Convert HTML and template formatting to
readable prose and preserve command and filename spelling.

Keep illustrative policies and proposed workflows clearly labeled. Distinguish
the deck's example manifest from the repository's current `apm.yml`; consult the
latter only when asked about the live setup. Do not imply that APM runs the AI
assistant, grants service access, or guarantees identical AI answers.

Return the summary in chat unless the user requests a saved artifact. Summarizing
the deck does not require installing packages, running its example commands, or
editing slides. When useful, point readers to the relevant slide numbers or local
source files. Report gaps in the source rather than inventing details.
