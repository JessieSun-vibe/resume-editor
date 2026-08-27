# Final QA checklist

Inspect every page of the latest export.

## Content integrity

- All requested replacements appear exactly once in the intended location.
- Company names, roles, dates, section titles, and contact fields are complete.
- No confirmed text disappeared during reflow.
- No placeholders or unsupported claims remain.

## Visual integrity

- No clipping, overlap, overflow, black boxes, missing glyphs, or broken bullets.
- Font sizes and weights form a consistent hierarchy.
- Line spacing and paragraph spacing are deliberate and consistent.
- Dates share a right edge and do not collide with role titles.
- Section ornaments, rules, and blocks align correctly.

## Pagination

- Page count is appropriate for the content and target use.
- No employer heading or overview is stranded from its bullets.
- No lone bullet is carried to the next page when a cleaner boundary is available.
- Page endings feel intentional; whitespace is balanced without padding content.

## Delivery

- Final output uses a stable, descriptive filename.
- The file reopens successfully.
- Report what changed and what was visually checked.
- Do not cite or deliver scratch renders as the final artifact.

## Filename

- Include the candidate's name; avoid meta-words like "resume", "final", "v3", or a date stamp in the delivered filename.
- Default to matching the resume's internal title (the positioning statement on the resume), not the target JD's job title, so the filename and the document content tell the same story.
- When the internal title and the JD's stated title diverge (e.g. candidate's title implies a more senior scope than the JD posts), surface the tradeoff rather than silently picking one:
  - Matching the internal title signals consistency but may read as over-qualified for the posted level.
  - Matching the JD's title reduces friction with the reviewer's expectation but may undersell the candidate's actual scope.
  - A neutral, de-scoped term (role family without seniority, e.g. "产品" instead of "产品经理/负责人", or "市场" instead of "市场经理/总监") is a valid middle option when the user prefers not to commit to either framing. This logic applies to any field, not only product roles.
- Let the user decide when the two titles genuinely conflict; do not resolve this silently.
- Keep a separate, descriptive internal/working filename (e.g. with JD or iteration context) distinct from the filename actually delivered to the employer.
