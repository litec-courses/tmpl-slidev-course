# Working Rules

## Content

- Define the subject, target audience, prerequisites, and curriculum in `README.md`.
- Write teaching text and exercises in German. Keep IT terms and APIs in English.
- Write all code examples in English, including variable, function, method, class, property, parameter, and example-data names.
- Explain new terms when they first appear.
- When an acronym or abbreviation is first introduced in the course, write out its full name and briefly explain its meaning or purpose; for example, Web Content Accessibility Guidelines (WCAG), guidelines for accessible web content. If earlier teaching material in the established learning sequence has already introduced it, it need not be expanded again in later slides or worksheets. Expand it when prior introduction is uncertain or a document is intended for readers outside that sequence.
- Verify version-dependent statements against official sources.
- Keep code examples small and executable.

## Units

Each unit contains:

- learning objectives and a time budget
- guided and independent practice
- a verifiable outcome
- guidance and an extension task

Slides contain concepts, questions, diagrams, and short examples. Worksheets contain the assignment, required starter code, success criteria, a help card, an extension task, and sources. Avoid unnecessary duplication.
When a worksheet exists, the corresponding practice slide explicitly directs learners to its assignment.
When downloadable exercise files exist, the corresponding practice slide and worksheet direct learners to the ZIP on the course page instead of a private repository path.
End each teaching deck with an `Exit Ticket` before the sources.

## Files

- Keep the repository root as small as practical. Place examples, documentation, scripts, and configuration in dedicated directories when supported by their tools.
- Explain files that must remain in the repository root in `README.md`.
- Slides: `lectures/NN-topic-slides.md`
- Worksheet: `lectures/NN-topic-worksheet.md`
- Use `*-worksheet.md` for new worksheets. Existing `*-begleitblatt.md` or `*-handout.md` files may remain unchanged; keep their actual paths in `lectures/publish.yml` under `handout`. Published downloads preserve source filenames, so use unique filenames across the course.
- Course deck: `lectures/slides.md`
- Exams and related solutions: `exams/`
- Chapter starts: unique `routeAlias`
- Course overview: internal `<Link>` navigation
- Course label: `themeConfig.courseLabel`

## Design

- Keep slide Markdown directly readable on GitHub. Do not use standalone attribute syntax such as `{.subtitle}` or decorative HTML to distinguish subtitles from teaching content.
- Use `#` for the slide title. An optional subtitle is a fully italicized paragraph immediately after the title, written as `*Short subtitle*`. Use `##` only for a real subsection heading, not for a subtitle.
- Explanations, definitions, and task instructions use normal dark body text, including directly after the title. Emphasize selected key terms with Markdown bold; do not bold entire paragraphs by default.
- The shared theme must not automatically dim every first paragraph after a title (`h1 + p`). Only the explicitly italicized subtitle should receive subdued subtitle styling; it must remain legible. Introductory paragraphs need clear separation from the title: remove the inherited negative top margin and provide readable positive spacing. Implement shared typography in the theme and verify both content and cover slides. The pinned shared theme implements these rules starting with v0.9.3; do not duplicate them in course-local CSS.

- Prefer Markdown.
- Layouts: `default`, `cover`, `section`, `exercise`, `two-cols`.
- Do not use inline CSS or decorative HTML.
- Use Vue only for navigation or instructional reveals.
- Do not manually wrap prose.
- Keep shared design in the pinned `slidev-theme-litec` package. Put course-specific overrides in slide headmatter or dedicated local files only when necessary.
- Set an explicit root font size for screen styles and use `rem` or `em` for typography and spacing. Pixel units are acceptable for one-pixel borders.
- Use print-appropriate physical units such as `mm` for page geometry and `pt` for typography in print-only styles.
- Use GitHub-style alerts such as `NOTE`, `TIP`, `IMPORTANT`, `WARNING`, and `CAUTION` when they make documentation easier to scan.

## Publishing

- Do not include solutions, exams, or `_temp/`.
- Never add files from `exams/` to `lectures/slides.md` or `lectures/publish.yml`.
- Treat published builds as public. Keep speaker notes out of Pages builds with `--without-notes`.
- Add decks to `lectures/slides.md` only when explicitly requested.
- Add downloadable material to `lectures/publish.yml` only when explicitly requested.

## Verification and Git

- For theme changes, build the course and demo, then verify them in a browser.
- For content changes, verify the affected deck.
- Report checks that were not run.
- Preserve existing changes and stage only files changed for the current task.
- Ask for approval before committing, pushing, or publishing.
- Use Conventional Commits for every commit message, for example `feat: add course downloads`, `fix: correct export paths`, or `chore: update dependencies`.
- Do not use subagents unless explicitly requested.
