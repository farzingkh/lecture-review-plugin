# Lecture Review Plugin for Claude Code

A Claude Code plugin that turns lecture PDFs into interactive study materials: teach-back HTML companions, conceptual quizzes, and dense LaTeX cheat sheets for exam prep.

## What It Does

| Mode | Command | Output |
|------|---------|--------|
| **Review** | `/lecture-review` | Interactive HTML teach-back + per-lecture cheat sheet |
| **Condense** | `/lecture-review condense 4` | All lectures condensed into N-page exam reference |
| **Status** | `/lecture-review status` | Progress table of reviewed vs. unreviewed lectures |

### Review Mode

1. **Reads your lecture PDF** — uses parallel dual-reader subagents for large PDFs (>20 pages) with consensus-based extraction to catch every formula and concept
2. **Generates an HTML teach-back** — an intuition-first companion that explains concepts with analogies, concrete examples, and SVG diagrams before showing formulas. Served locally so you can read it in your browser
3. **Runs a quiz** — 10 conceptual multiple-choice questions (warm-up → synthesis) that test understanding, not memorization. Tracks scores across attempts
4. **Generates a LaTeX cheat sheet** — compact, exam-ready reference sheet compiled to PDF

### Condense Mode

Combines all per-lecture cheat sheets into an ultra-dense exam reference (8pt font, minimal margins, 3+ columns). You specify the target page count and it fits everything in.

## Prerequisites

- **Claude Code** (CLI, desktop app, or IDE extension)
- **Python 3** — for the local HTTP server that serves teach-back files
- **pdflatex** (optional) — for compiling cheat sheets to PDF. Install with:
  ```bash
  # Ubuntu/Debian
  sudo apt-get install texlive-latex-base texlive-latex-extra texlive-fonts-recommended texlive-science

  # macOS
  brew install --cask mactex-no-gui

  # Or use a minimal install
  sudo apt-get install texlive-base
  ```
  If pdflatex isn't installed, the plugin saves `.tex` files that you can compile elsewhere (e.g., Overleaf).
- **pdfinfo** (optional) — for determining PDF page counts. Part of the `poppler-utils` package:
  ```bash
  sudo apt-get install poppler-utils   # Ubuntu/Debian
  brew install poppler                  # macOS
  ```

## Installation

### Option 1: Install from GitHub

```bash
claude plugin add <github-username>/lecture-review-plugin
```

### Option 2: Install from local directory

```bash
# Clone or download the repo
git clone <repo-url> ~/lecture-review-plugin

# Install locally
claude plugin add ~/lecture-review-plugin
```

## Setup

1. **Create a `Lectures/` folder** in your course directory and add your lecture PDFs:

   ```
   my-course/
   └── Lectures/
       ├── lecture01.pdf
       ├── lecture02.pdf
       └── ...
   ```

2. **Open Claude Code** in your course directory:

   ```bash
   cd my-course
   claude
   ```

3. **Start reviewing:**

   ```
   /lecture-review
   ```

   That's it. The plugin auto-creates `cheatsheets/`, `teach-back/`, and `.lecture-review-state.json` as needed.

## Directory Structure (Auto-Created)

After using the plugin, your course directory will look like:

```
my-course/
├── Lectures/                          # Your PDFs (you create this)
│   ├── lecture01.pdf
│   └── ...
├── cheatsheets/                       # Generated cheat sheets
│   ├── per-lecture/
│   │   ├── lecture01-cheatsheet.tex
│   │   └── lecture01-cheatsheet.pdf
│   └── final/
│       ├── final-cheatsheet.tex
│       └── final-cheatsheet.pdf
├── teach-back/                        # Generated HTML companions
│   ├── lecture01.html
│   └── ...
└── .lecture-review-state.json         # Progress & preferences
```

## Usage Examples

### Review a specific lecture

```
/lecture-review lecture05.pdf
```

### Check your progress

```
/lecture-review status
```

Output:
```
| Lecture        | Reviewed | Cheat Sheet                                    |
|----------------|----------|------------------------------------------------|
| lecture01.pdf  | Yes      | cheatsheets/per-lecture/lecture01-cheatsheet.pdf |
| lecture02.pdf  | Yes      | cheatsheets/per-lecture/lecture02-cheatsheet.pdf |
| lecture03.pdf  | No       | —                                              |
```

### Generate a condensed exam sheet

```
/lecture-review condense 4
```

Creates a 4-page ultra-dense reference from all your per-lecture cheat sheets.

## Customization

### Layout Preferences

On first use, the plugin asks for your cheat sheet preferences:

- **Columns:** 2 (default) or 3
- **Font size:** 9pt (default), 8pt, or 7pt
- **Margins:** 0.75in (default) or 0.5in

These are saved in `.lecture-review-state.json` and reused for all future cheat sheets.

### Teach-Back Style

The HTML teach-back uses a dark theme with KaTeX math rendering. The template is in `skills/lecture-review/references/teach-back-template.html` — you can customize colors, fonts, and layout by editing the CSS variables in `:root`.

## How It Works

### Dual-Reader Consensus

For large PDFs (>20 pages), the plugin splits the PDF into chunks and sends each chunk to **two independent reader subagents**. Where both agree, the content is accepted. Where they disagree, the plugin re-reads the source pages directly. This catches extraction errors that a single pass might miss.

### Intuition-First Teaching

The teach-back HTML doesn't just list formulas — it builds understanding through:
- Real-world analogies before any math
- Step-by-step formula unpacking (what each symbol means, why it's there)
- Concrete numerical examples with actual values plugged in
- SVG diagrams for architectures and data flows
- Deep Dive blocks for exam-critical or non-intuitive concepts

### Comprehension Quizzes

Quiz questions test *understanding*, not *memorization*. Since students can use cheat sheets, there's no value in asking "What is the formula for X?" — instead, questions ask "Why does the formula include term Z?" or "What happens if assumption Y is violated?" Scores are tracked across attempts so you can see improvement.

## Troubleshooting

**"pdflatex not found"** — The `.tex` file is still saved. Install texlive or paste the file into [Overleaf](https://www.overleaf.com).

**Teach-back not loading in browser** — Make sure nothing else is using port 8109. The plugin starts a Python HTTP server on that port. You can manually start it:
```bash
cd teach-back && python3 -m http.server 8109
```

**Quiz scores not saving** — Check that `.lecture-review-state.json` is writable. The plugin reads it before every write to avoid data loss.

**Large PDFs timing out** — PDFs over 100 pages may take longer due to the dual-reader approach. The plugin processes chunks in parallel, but very large lectures may need patience.

## License

MIT
