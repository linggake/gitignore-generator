# gitignore-generator

A tiny, offline, single-file web tool that builds a ready-to-commit
`.gitignore` for your project.

Pick any combination of stacks and tools — Node, Python, Go, Rust, Java,
macOS, Windows, Linux, VS Code, JetBrains, Docker, Terraform, logs/temp
files, and secrets — and the tool merges their rule sets into one file,
automatically removing duplicate rules (for example, `.env` appears in
several templates but is only emitted once). A live counter shows how many
rules you got and how many duplicates were dropped.

## Usage

Open `index.html` in any modern browser. No build step, no dependencies,
no network access needed.

1. Click the chips for the stacks/tools your project uses.
2. Review the generated file in the preview pane.
3. **Copy** it to the clipboard, or **Download .gitignore** to save it
   directly into your repository root.

## Notes

- The rule sets are deliberately small and opinionated — a sensible
  starting point you can trim or extend, not an exhaustive catalogue.
- Negations such as `!.env.example` are preserved so example env files
  stay tracked while real secrets are ignored.
- Everything runs locally in your browser; nothing is uploaded anywhere.

## License

MIT
