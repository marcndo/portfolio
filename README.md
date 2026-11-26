# Marcel Ndowah — Engineering Portfolio

A static GitHub Pages portfolio showcasing Python development, technical support experience, engineering projects and open-source contributions.

## Files
- `index.html`: home page and contribution history.
- `about.html`: professional background and contact information.
- `style.css`: shared theme and responsive layouts.
- `README.md`: maintenance instructions.

## Local preview
Run `python3 -m http.server 8000` from this directory and visit http://localhost:8000.

## Updating contributions
Add a row to the table body in `index.html` with eight cells in the existing order. Preserve each `data-label` for mobile layouts. Verify the title, review events, merge event, date and official issue labels using the original GitHub PR and linked issue. Do not infer difficulty or treat merging as proof of formal review. Use `Not verified` for unknown values. Apply the `merged` class only to confirmed merged contributions. The table is static and works without JavaScript.

## Deployment
Commit these four files to the existing GitHub Pages publishing branch and directory. Check Settings → Pages for the configured source.

## Verification
PRs 43132, 38954 and 38642 were checked against accessible GitHub pages; 39019 and OCaml PR 90 could not be retrieved. Browser/device testing remains to be performed. Test at 320, 390, 768, 1024 and 1440 CSS pixels and check keyboard navigation.
