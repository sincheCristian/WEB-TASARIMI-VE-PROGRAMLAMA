# Copilot Instructions for AI Agents

## Project Overview
This repository contains web design and programming exercises organized by week (`hafta1`, `hafta2`). Each week includes multiple example projects (`örnek1`, `örnek2`, etc.), each with its own HTML and (sometimes) CSS files. There are no build scripts, tests, or external dependencies; the code is static and intended for direct browser use.

## Directory Structure
- `hafta1/` and `hafta2/`: Weekly folders containing example projects.
  - Each `örnekX/` subfolder contains:
    - `index.html`: Main HTML file for the example
    - `index.css`: CSS file (may be missing in some examples)

## Key Patterns & Conventions
- Each example is self-contained; do not assume shared assets or code between examples.
- HTML and CSS files follow basic web standards. No JavaScript or frameworks are present.
- File and folder names use Turkish terms (`hafta` = week, `örnek` = example).
- No build, test, or deployment workflows are present. Editing HTML/CSS and viewing in a browser is the primary workflow.
- No external libraries or package managers are used.

## AI Agent Guidance
- When adding new examples, follow the existing naming convention: `haftaN/örnekM/index.html` and `index.css`.
- When updating styles, keep changes local to the relevant `örnekX/index.css` file.
- Avoid introducing JavaScript, build tools, or external dependencies unless explicitly requested.
- Reference Turkish folder and file names accurately in all edits and instructions.
- If creating new instructional content, place it in a new `örnekX` folder within the appropriate `haftaN` directory.

## Example: Adding a New Example
To add a new example to week 2:
1. Create a folder: `hafta2/örnek7/`
2. Add `index.html` and (optionally) `index.css` files
3. Use simple HTML/CSS, matching the style of existing examples

## Contact & Iteration
If any conventions or workflows are unclear, ask the user for clarification before proceeding. Update this file as new patterns or requirements emerge.
