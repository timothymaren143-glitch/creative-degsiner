# Production Guide: Applying Creative Intelligence

Operational instructions for using the Creative Intelligence Library during future MusicPromo production tasks.

## Pre-Production Workflow

### Step 1: Ingest the Brief
- Read the creative brief (or define it if missing).
- Identify: **Purpose, Audience, Target Emotion, Deliverables List**.

### Step 2: Consult the Frameworks
1. Open `frameworks/creative_brief_framework.md`.
2. Run the **12-Step Process**.
3. Document decisions in a **Creative Direction Doc** (markdown) for the project.

### Step 3: Select Visual Influences
1. Browse `movements/` for movements matching the Target Emotion.
2. Check `frameworks/style_combinations.md` for validated blends.
3. Select 2-3 "North Star" references (specific artworks/artists).

### Step 4: Define the Visual Language
Using `principles/design_foundations.md`:
- Build the **Color Palette** (5 swatches).
- Define **Typography System** (Display + Body fonts, scale).
- Set **Composition System** (Grid type).
- Choose **Lighting/Texture Strategy**.

### Step 5: Plan Multi-Medium Adaptation
Using `frameworks/campaign_design.md`:
- Map deliverables to the Adaptation Table.
- Define the "Master Key Visual" concept.
- Define the "Layout System" rules.

---

## During Production (Per Asset)

### For Video/Motion (Engines: Blender, MoviePy)
- **Reference:** `mediums/medium_guidelines.md` → Video section.
- **Check:** FPS, Resolution, Aspect Ratio, Safe Areas.
- **Apply:** Motion Hierarchy, Transition logic, Audio Sync.

### For Static/Print (Engines: Pillow, Blender Render)
- **Reference:** `mediums/medium_guidelines.md` → Print/Social sections.
- **Check:** DPI (300), Color Space (CMYK for print), Bleed.
- **Apply:** Distance readability, Thumbnail legibility.

---

## Post-Production: Quality Gate

**MANDATORY** before delivery.

1. Open `evaluation/quality_assurance.md`.
2. Score the asset 1-5 on all 12 criteria.
3. **If < 48 Total:** Do not deliver. Iterate.
4. **Red Flags Check:** Scan for automatic revision triggers.
5. Log the score and revision notes in the project folder.

---

## Knowledge Maintenance

### When to Update the Library
- **New Movement Discovered:** Add to `movements/` with 10-point structure.
- **Failed Combination:** Document in `frameworks/style_combinations.md` under Conflicts.
- **New Medium/Platform:** Add to `mediums/medium_guidelines.md`.
- **Recurring QA Failure:** Add specific check to `evaluation/quality_assurance.md`.

### Version Control
- All changes to `docs/creative_intelligence/` are versioned with the project.
- Major framework shifts require a new `MEMORY.md` entry.

---

## Quick Reference: File Map

| Task | File |
|------|------|
| "What style fits 'Melancholy'?" | `movements/historical.md` (Romanticism), `movements/contemporary_digital.md` (Vaporwave) |
| "How to combine X and Y?" | `frameworks/style_combinations.md` |
| "What size is an IG Story?" | `mediums/medium_guidelines.md` |
| "Is this design good?" | `evaluation/quality_assurance.md` |
| "I have a brief, now what?" | `frameworks/creative_brief_framework.md` |
| "How to keep campaign consistent?" | `frameworks/campaign_design.md` |
