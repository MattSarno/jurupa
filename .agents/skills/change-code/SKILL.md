---
name: change-code
description: Write or change code so it follows the user's architecture, readability, and testing principles. Use before writing, editing, refactoring, or reviewing code or tests in any project.
---

# Change code

Code is built in slices: each one does one thing, owns its data and logic, and only exposes what other slices need. That keeps it easy to read, and lets one part change without breaking the rest.

1. Read `docs/development.md` in the workspace root, and the project's own `docs/development.md` if it has one.
2. Follow both. If they disagree, the project's version wins.
3. Before you show the change, check it against both and fix what does not follow them.
