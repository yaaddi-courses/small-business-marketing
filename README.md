# Marketing for Small Business

How marketing works today when you run a small business: know your customer, shape your message, get found in search and AI answers, use social, email and ads, and measure what works. No marketing background needed.

This course is study help, not legal, financial or professional advice. See the [Terms of use](https://courses.yaaddi.com/terms/).

Rules that change over time (email sender requirements, review rules, browser cookie behaviour, AI search features, email law) were checked in December 2026
against Google Help, Google Search Central, Privacy Sandbox, FTC, European Union and Government of Canada pages. Check the current official pages before acting on them.

Part of the [Yaaddi](https://github.com/yaaddi-courses) course catalog: a spaced-repetition flashcard course, ready to build and validate with the standard Yaaddi course tooling.

## Structure

- `meta.json`: course metadata (title, description, cover image, version)
- `source/`: authoring source (`meta.csv`, `units.csv`, `cards.csv`, `glossary.csv`, `articles/`, images)
- `plan.csv`: table of contents (not shipped in the course file)
- `small-business-marketing.yaaddi`: built from `source/` with `build_course_zip.py`

## Editing this course

```bash
python validate_course.py . --source
python build_course_zip.py .
```
