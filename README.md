# FORMA — Architecture Course

*A spine course in structural thinking: three ways to span, the history that
repeats them, and the practice of designing with them.*

Two things live here: a **17-lesson self-paced course** (`course.html`) and an
**interactive 3D form-finding lab** (`index.html` + `p5.min.js`), plus this
README with the curriculum, content notes, and an analysis of how the thing is
built and what has been verified.

## Contents

| File | What it is |
|---|---|
| `course.html` | The course app: home screen, 17 lessons across 3 phases, "check yourself" quizzes, exercises with tutor buttons, progress tracking, resume-where-you-left-off. Single file, no dependencies, works offline. |
| `index.html` | FORMA 3D lab — four interactive form-finding chapters (catenary/Gaudí, hypar/Candela, soap film/Plateau–Otto, tensegrity/Snelson). p5.js, bundled. |
| `p5.min.js` | p5.js v1.11.3 library, bundled so the lab runs offline (p5.js is LGPL-2.1, © the p5.js contributors). |

## Run it

Open `course.html` in any browser (double-click works). Keep `index.html` and
`p5.min.js` in the same folder if you want the "open lab" links to work.

Or serve it:

```bash
python3 -m http.server 8000
# then open http://localhost:8000/course.html
```

No build step, no npm, no internet required.

## The curriculum

Three phases, 17 lessons, ending in a capstone pavilion. Each lesson has a
lede, a body with a "key idea", (where relevant) a tie-in to the 3D lab, a
"Check yourself" quiz with answers, and exercises — one of which can be sent
to the tutor (see below).

**Phase I · Structure & Space** (lessons 1–5)

| # | Lesson | Core idea |
|---|---|---|
| 1 | Three Ways to Span | Compression / tension / bending; the decoder ring ("where does the compression go?") |
| 2 | The Arch Grows Up: Vaults & Domes | Extrude (barrel), intersect (groin), rotate (dome); hoop tension; the Pantheon's graded concrete |
| 3 | The Gothic Engine | Pointed arch + rib vault + flying buttress + pinnacles; thrust to the edge of stability |
| 4 | The Material Palette | Stone, timber, steel, concrete, glass; reinforced concrete and the steel frame |
| 5 | Light, Gravity, Procession | Light as gradient, weight as emotion, sequence as film-edit |

**Phase II · History as a Spine** (lessons 6–12)

| # | Lesson | Core idea |
|---|---|---|
| 6 | Post & Lintel: Egypt and Greece | Same system, two philosophies: awe-by-mass vs harmony-by-proportion; entasis |
| 7 | Rome: Space Becomes the Subject | Concrete + arch = interior space; the basilica plan; the oculus |
| 8 | Renaissance & Beaux-Arts: Composition | Proportion, axis, central plan; the *parti*; Beaux-Arts training |
| 9 | Iron, Glass & the Birth of the Tall | Crystal Palace, Chicago frame, Sullivan's "form follows function", Eiffel |
| 10 | Modernism: Space, Honesty, the Flat Roof | Loos, Bauhaus, Le Corbusier's Five Points, Mies, Wright; the free plan |
| 11 | Structural Art: Gaudí, Nervi, Candela, Otto, Snelson | Form-finding as a lineage; shape as the cheapest material |
| 12 | Now: Computation & the Turn to Climate | Parametric design, topology optimization, passive design, embodied carbon |

**Phase III · Thinking Like an Architect** (lessons 13–17)

| # | Lesson | Core idea |
|---|---|---|
| 13 | Reading & Drawing Plans | Plan / section / elevation; poché; reading a building as a diagram |
| 14 | Site & Climate | Sun, wind, water, approach; warm- vs cold-climate strategies |
| 15 | Program & Circulation | Program vs client needs; circulation patterns; zoning and thresholds |
| 16 | Detail & Skin | Joints, layers, transitions; why details set credibility |
| 17 | Capstone: Design a Pavilion | Brief → site plan, plan, two sections, elevation, structure statement — worked in order: site → parti → plan → section → structure → skin |

## The tutor

Each lesson's exercise buttons can send your work to the tutor (the Hermes
assistant) as a chat message. This works when the page is opened inside the
Hermes app/preview pane (it uses `window.hermes.send`). If the page is opened
in a normal browser — mobile, file://, another machine — the button shows the
prompt instead, and you can paste it into any chat. Either way the tutor reads
the exercise, critiques it, and answers as a teacher.

## Analysis

### Design intent

- **Spine, not survey.** The course repeats one question — where does the
  compression go? — across 17 lessons, so history (Phase II) reads as
  recurring strategies rather than a timeline of names, and Phase III applies
  the same lens to drawings, sites, programs and details.
- **Hands-on first, then theory, then a rabbit hole.** Every lesson ends in an
  exercise; the lab tie-ins connect abstraction to something you can play with.
- **Quizzes as retrieval practice.** Answers are collapsed (`<details>`) so the
  learner commits before seeing the reasoning.
- **Progress is a learning tool, not a score.** Per-lesson toggles, phase
  rollups on the home screen, and resume-on-reload.

### Engineering

- `course.html` is one self-contained file: no build, no frameworks, no
  network calls. All 17 lessons are data in a single `LESSONS` array; the DOM
  is rendered from that data.
- State lives in `localStorage` (`forma-course-progress-v1`, plus a
  "last lesson" key). An in-memory fallback (`lastIdx`) keeps resume working
  even if a browser blocks storage (e.g. some `file://` contexts).
- Mobile: below 820 px the sidebar becomes a top scrollable panel and the
  layout stacks.
- The lab is the original FORMA chapter app; the course links to it relatively
  (`index.html`), so the two must stay in the same folder.

### Verification (what was actually tested)

Tested in a real headless Chromium:

- All 17 lessons render; navigation between lessons and back home works.
- Mark complete / un-complete updates the sidebar ticks, the header counter,
  and the home stats and phase rollups.
- Resume: closing and reopening the page returns to the last lesson with
  progress intact (localStorage round-trip).
- The duplicate-home bug (returning home showed a stale first copy) was found
  by testing and fixed by clearing both `article` and `#home` on view changes.
- Earlier syntax errors (malformed ternary, missing commas in quiz objects) and
  a visibility bug (`article` never given its `.on` class) were fixed before
  delivery; the final file passes a JS syntax check and renders clean.

### Known limits

- No backend: progress is per-browser. Clearing browser data resets it.
- Tutor buttons need the Hermes bridge; otherwise use the paste fallback.
- The lab's 3D view is desktop-oriented (drag-to-orbit); on phones the course
  itself works fine, the lab is better on desktop.
- The capstone (lesson 17) is intentionally a prompt, not a checklist: the
  real work is the sketches and the studio critique with the tutor.