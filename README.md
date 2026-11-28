# AI Systems Architect Portfolio

A plain, HTML-only personal portfolio built for the web fundamentals final gate. It has no CSS, JavaScript, frameworks, builders or inline styles. The plain look is intentional: the project is about structure, meaning and accessibility.

## Pages included

| File | Purpose |
|---|---|
| `index.html` | Home page with introduction, layered-system figure and a process list |
| `about.html` | Background, working method and a glossary (description list) |
| `services.html` | Services data table with caption and header cells |
| `blog.html` | Three short articles with `time` elements |
| `contact.html` | Email and resource links, plus a fragment-linked checklist |
| `pages/application.html` | Complete mentorship application form (child folder) |

Other folders: `images/` (three original SVG drawings) and `media/` (a downloadable text summary).

## HTML features used

- Valid document structure: doctype, `lang="en"`, charset, viewport, description and author metadata, unique `title`
- Semantic landmarks: `header`, `nav` (labelled), `main`, `section`, `article`, `footer`; one `h1` per page with logical `h2`/`h3` order
- Text: paragraphs, `strong`, `em`, `abbr`, `small`, `time`
- Lists: ordered, unordered and a description list (`dl`)
- Links: internal and relative (`services.html`), fragment (`#main`, `#faq`), external (MDN, W3C), email (`mailto:`), download (`media/portfolio-summary.txt`), skip link
- Cross-folder paths: `pages/application.html` uses `../index.html`, `../images/...`; root pages use `pages/application.html`
- Images with meaningful `alt`, `width`/`height`, wrapped in `figure` and `figcaption`
- Data table with `caption`, `thead`, `tbody`, and `th` using `scope`
- Form: text, email, tel, select, radio group, checkboxes, textarea, `label for`, `fieldset`/`legend`, constraints (`required`, `minlength`, `maxlength`, `pattern`), autocomplete, submit button
- `aria-current="page"` on the active navigation link

## What I learned

- Correct structure and meaning matter more than appearance.
- Relative paths change by folder depth (`../` to go up one level).
- Every control needs a programmatically linked label.
- Native HTML elements are keyboard-usable without extra code.

## Challenges encountered

- Keeping the form accessible without JavaScript or CSS (grouping with `fieldset`/`legend`).
- Getting `../` paths right between the root and `pages/`.
- Writing useful alt text and link labels instead of "click here".
- The form has no server, so it uses a `mailto:` action as a demonstration.

## Validation

Each page was checked with the Nu HTML Checker engine (vnu) locally with zero errors and zero warnings. Final evidence must also come from https://validator.w3.org/nu/ : validate each page by file upload or address and screenshot the result.

## Resources and media licences

- All three SVG images in `images/` were drawn for this project and are the author's own work, free to reuse.
- `media/portfolio-summary.txt` is original text.
- The email address `hello@example.com` is a reserved placeholder domain; replace it with a real one.
- External links (MDN Web Docs, W3C) are linked only, not copied.
- Sample values in the services table and blog dates are placeholder content.
