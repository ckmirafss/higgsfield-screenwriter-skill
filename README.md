# Screenwriter Skill — Quick Start

A universal skill-tool for the screenwriter. Not tied to any specific story. Works in Claude / Cowork / Claude Code as a skill folder.

---

## WHAT'S INSIDE

- **`SKILL.md`** — the main skill description (read first).
- **`methodology.md`** — McKee + Campbell + Aristotle.
- **`style-rules.md`** — Hollywood-format writing rules.
- **`workflow.md`** — collaboration mode with the user.
- **`timing-and-cutting.md`** — estimating screen time and cutting length.
- **`templates/`** — blank templates for your story.
- **`tools/`** — .docx generators (screenplay, bilingual, treatment).

---

## HOW TO START

### Step 1. Installation

Copy the `screenwriter-skill/` folder wherever is convenient: inside a Claude Code project, as a user-skill in Cowork (`~/.claude/skills/screenwriter/`), or simply alongside your working files.

### Step 2. Tell Claude

> "Load the screenwriter skill and let's begin."

Claude will read SKILL.md, the methodology, the writing rules, and the workflow.

### Step 3. Bring Your Material

One of three options:

**A. You already have a synopsis / treatment / draft scenes.**
Share the files — Claude will read them and ask where to start.

**B. You only have an idea.**
Describe it in a paragraph or two. Claude will ask questions and first help develop the synopsis, then the treatment, then the scenes.

**C. You only have a title and a genre.**
Fill in `templates/synopsis.template.md` and `templates/characters.template.md`. Then — iteratively.

### Step 4. Work Scene by Scene

Standard cycle:
1. You request a scene from the treatment.
2. Claude gives ONE version + argument.
3. You give notes.
4. Claude edits precisely.
5. When the scene is final — export to .docx via `tools/build_screenplay.js`.

---

## EXPORT TOOLS

### Screenplay (Hollywood format)
```bash
cp tools/build_screenplay.js my_scene.js
# open my_scene.js, fill the `screenplay` array via slug/action/character/dial/trans
NODE_PATH=/usr/local/lib/node_modules_global/lib/node_modules node my_scene.js
# you'll get screenplay.docx
```

### Bilingual (dialogue + translation)
```bash
cp tools/build_bilingual.js my_bilingual.js
# fill via ...dialB("Main lang", "Translation")
node my_bilingual.js
# you'll get screenplay-bilingual.docx
```

### Treatment
```bash
cp tools/build_treatment.js my_treatment.js
# fill via scene("Title", "Body", "[optional] audit-tag")
node my_treatment.js
# you'll get treatment.docx
```

---

## TYPICAL SKILL REQUESTS

| Request | What Claude Does |
|---|---|
| "Write scene 5" | Reads the treatment → writes one version + argument |
| "This doesn't work" | Asks one narrow binary question → new version |
| "Make it bilingual" | Uses `tools/build_bilingual.js` |
| "Run a causality audit" | Goes through the treatment with ⚠ tags |
| "How many minutes will it be?" | Calculates by scene types (see `timing-and-cutting.md`) |
| "Fit it into X minutes" | Gives a specific cut plan with numbers |
| "Make character Y's voice different from X" | Compares lines, proposes changes |

---

## THREE THINGS CLAUDE DOES NOT DO

1. **Does not write 5 versions** — gives ONE + argument.
2. **Does not "improve" adjacent lines** — changes only what was asked.
3. **Does not describe emotions** — only action verbs.

If Claude violates this — say: "One version, not five" or "Change only X."

---

## PERSONALIZING THE SKILL

If you write many films in the same genre — you can fork this skill and add:

- **`reference-films.md`** — a list of reference films with scene breakdowns.
- **`my-style.md`** — your personal style preferences (e.g. "dislike flashbacks", "always end on silence").
- **`recurring-tropes.md`** — your recurring techniques.

The skill becomes yours, not generic.
