---
name: flashcard-maker
description: Create study flashcards in Markdown for the user's FlashCard learning workflow. Use for requests to generate, format, or revise Front/Back flashcards with question-specific thinking logic.
---

# Flashcard Maker

## Output format

Create one Markdown file for each flashcard unless the user asks for a batch.

Use this exact structure:

```markdown
Front: <question> <答题逻辑>
---
Back:
<b><section label>:</b> ...

<b><section label>:</b> ...
```

Rules:

- Keep `Front:` and `Back:` labels.
- Put the complete question and thinking logic on the Front.
- Use `---` on its own line immediately after the Front line.
- Put no blank line between the Front line and `---`.
- Put no blank line between `---` and `Back:`.
- Keep blank lines only between Back sections.
- Do not add keywords or a separate keywords section.
- Derive the thinking logic from the question. Do not default to `Definition → Example → Result` or `定义 → 举例 → 结果` unless that logic actually fits.
- Put the complete question and an arrow-style answer logic on the Front, for example `Definition → Two Differences → Conclusion`.
- Use plain-English section labels in the Back that match the answer logic, such as `Definition`, `Two Differences`, `Conclusion`, `Example`, or `Result`.
- Follow the Front thinking logic exactly in Back section order.

## Visual formatting

- Mark difficult or important vocabulary in blue:
  - `#2563EB`
  - Format as `<span style="color: #2563EB;"><b>...</b></span>`
- Mark verbs and verb phrases in orange:
  - `#D97706`
  - Format as `<span style="color: #D97706;"><b>...</b></span>`
- Highlight the Back as well as the Front:
  - Every Back section label must be highlighted in blue.
  - Highlight difficult or important terms and acronyms in blue when they first appear in the Back.
  - Highlight key verbs or verb phrases in orange when they carry the answer logic.
  - Do not leave the Back entirely plain or use plain `<b>` only for section labels.
- Before saving, review the Back sentence by sentence and highlight all key action or change phrases that express the answer logic, including multiword phrases such as `closed out`, `rolled over`, and `grow`. Do not highlight every verb; focus on the verbs and phrases that explain the mechanism, example, or impact.
- Do not over-mark ordinary words. Do not mark basic words such as `positive`, `negative`, `has`, or `market value` merely because they are verbs or common vocabulary.
- Avoid excessive nested HTML.
- Prefer plain text or `<b>` for short emphasis where safe.

## Markdown safety

- The flashcard file must contain plain Markdown content and valid HTML, never escaped HTML such as `&lt;span&gt;`.
- Use plain text for currency and quantities, for example `10 million dollars`, rather than `$10 million`.
- Avoid raw `$` sequences that can be parsed as math.
- Do not add extra headings or code fences to the generated file.

## Revision behavior

When revising an existing flashcard:

1. Preserve its Front question and Back meaning.
2. Make only the requested formatting or wording changes.
3. Keep the exact Front/Back divider structure.
4. Use `<span>` only for deliberate blue or orange highlighting.
