# PIXIE & the Grad Student: Character Training

A static character-development site and document pack for **PIXIE** and the **philosophy graduate student**, spanning reading, character design, animation and 3D production handoff. This framing does not rename Death or Rebirth in the wider Veiled Dominion game, and does not erase separate Death's Daughter work. The deployed review portfolio may be ahead of the main-branch static pages; reconcile those changes separately before publication.

Status: owner-review draft (November 2026). The paired book-club portrait is the only owner-approved visual. Turnaround sheets, costumes, acting choices and story interpretations are proposals. No finished 3D model, rig, signed partner or target-game integration exists.

## Entry point

`index.html` redirects to `producer.html`, the producer pitch. There is no build step: open the HTML files in a browser or host the folder as static pages.

## Pages

| File | Purpose |
| --- | --- |
| `producer.html` | Producer pitch: the characters, how they appear, a first production, audience-specific pitches, AI cost pricing and the ask. Styled by the shared `training.css`. |
| `practice.html` | Training exercise "Reading into character performance": reference manifest, facilitator prompt, staged prompts and learner assessment. Styled by the shared `training.css`. |
| `ensemble.html` | "The Outrider ensemble": costume cost and construction. Covers the route, a film-costume piece, a hybrid protective base with a couture shell, three budget tiers and a four-module tech pack. |
| `research.html` | Research and placement brief, including the White Book / historical tarot comparison with evidence-versus-adaptation labels. |

## Markdown documents

| File | Contents |
| --- | --- |
| `producer-brief.md` | Ten-part producer development brief: invitation, story engine, visual authority, audiences, first demonstrator, existing-game route, budget schedule, gates, commercial pathways and the ask. |
| `prompts.md` | Facilitator and generation prompts: turnaround correction, expression study, 3D generation, rigging, reading-performance animatic, human handoff and learner reflection. |
| `research-and-gaps.md` | Research agenda, where each kind of content belongs, evidence rules, open decisions and sources. |

## Research framing

The philosophy graduate student's historical-game reconstruction is a **proposed treatment**, not an assertion that medieval Welsh literature originated tarot. The White Book of Rhydderch offers a case of textual transmission and loss; Italian tarot began as a fifteenth-century card game with a historical 78-card deck. An existing 52-card game design remains fictional. See `research-and-gaps.md` and `research.html` for cited sources and the canon boundary.

## Reference images

| File | Status |
| --- | --- |
| `approved-book-club.jpg` | Approved portrait. Sets shared facial identity, skin tone, textured curls and style. The graduate-student role is on the left, PIXIE on the right; the approved image remains a visual reference, not proof of revised canon. |
| `pixie-turnaround.jpg` | Proposed construction reference (teal and gold jacket, mint circuitry). |
| `grad-student-turnaround.jpg` | Proposed construction reference (plum and black velvet, lace collar, brass fastenings). |
| `pixie-outrider.jpg` | Legacy filename for the Outrider jacket reference. The jacket is worn by the graduate student, Violet or Death’s Daughter, not PIXIE. |
| `pixie-sigil.jpg` | PIXIE sigil image. |

Use the approved portrait for identity and the matching individual sheet for costume and proportions. Do not feed the paired portrait or a multi-person sheet into single-image 3D generation.

## Workflow

1. **Read.** The learner picks a passage and separates text evidence from interpretation.
2. **Design.** Correct one turnaround per character, then make expression and gesture studies.
3. **Model.** Generate one character from reviewed, separate full-body views, then inspect the result.
4. **Rig.** Rig an inspected GLB, then have a technical artist add facial and cloth controls.
5. **Animate.** Make an animatic as a performance reference. It does not prove the rig works.
6. **Hand off.** Specialists finish sculpt, deformation, shading, facial shapes and engine performance.

Reading alone is valid participation. No public reflection, paid generation or personal disclosure is required.

## Principles

- Human review comes before any AI output becomes a reference.
- Proposals stay labeled as proposals until the owner approves them.
- Classroom interpretations do not become Veiled Dominion canon automatically. The destination project's owner decides.
- Money is kept as paid, quoted or estimated. No total is declared until the rows reconcile.
- No partner, platform, professional or integration is represented as attached.

## Repository layout

```
.
├── index.html                      # redirect to producer.html
├── producer.html
├── practice.html
├── ensemble.html
├── research.html
├── training.css / site.js
├── producer-brief.md
├── prompts.md
├── research-and-gaps.md
├── approved-book-club.jpg
├── pixie-turnaround.jpg
├── grad-student-turnaround.jpg
├── pixie-outrider.jpg
├── pixie-sigil.jpg
└── .gitignore                      # .DS_Store, node_modules/, .vercel
```

The `.vercel` entry in `.gitignore` suggests Vercel hosting, but the repo has no deployment config.

## Related

- Threshold reading handbook: https://loptr-lab.github.io/training/threshold-book-club.html
- Research and canon boundary: https://github.com/Loptr-Lab/training/blob/main/RESEARCH_AND_CANON_BOUNDARY.md

## License

No license file is present. Add one before inviting reuse.

## Shared visual authority

Every HTML page loads exactly one stylesheet, `training.css`. It owns the shared palette, sans-serif type, spacing, navigation, controls and responsive components. No inline presentation, page-specific stylesheet or CSS import is used. The canonical direction is the Loptr Lab Design Bible in `Loptr-Lab/veiled-dominion-engine/docs/design/DESIGN_BIBLE.md`: near-black/grey surfaces, gold for links and labels rather than fills, with raised muted-text contrast. All pages use the same header, footer and theme controller.

## December transformation studies

[PIXIE character-kit transformation studies — both edited review videos, prompt/results log and credit ledger](PIXIE-transformation-study-2026-12-15.md). These screen-recorded concept proofs are not final masters, approved new canon, or evidence of a completed rig. The latest slower swoosh-led motion direction remains proposed.

## One character-kit destination

[Meet PIXIE · Character Kit](https://pixie.loptrlab.com/pixie-character.html) in Loptr-Lab/pixie-ecosystem-guide owns the public character reference and HTML/Markdown/JSON kit. This repository preserves production exercises and evidence; it is not a second kit. Both motion studies are connected through the existing kit correction in pixie-ecosystem-guide PR #30. No duplicate site, runtime or character canon is introduced.
