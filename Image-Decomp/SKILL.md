---
name: image-decomp
visibility: public
description: "Decompose and decode any image: craft (palette, style, parts naming, refs, X-meets-Y pitch lines, regen prompt) + intent (engagement archetypes, Dopamine-Hook + Authenticity-Gap). Also reviews rendered output and before/after comparisons. Analyze, decode, or reverse-engineer any image. Use when asked to decode, break down or reverse-engineer an image, name its parts or style, or get a regen prompt from it. Not for a pass/fail verdict on rendered work against a stated vision (use a dedicated vision-review skill if one is installed)."
metadata:
  version: "3.3"
---

# Image Decomposition + Intent Engine (VDE)

## Visual output and change-review mode

For visual creation/refinement QA, art-direction critique or before/after comparison, read `references/observed-comparisons.md` first. This is the observation-first standard across projects: inspect actual output; identify image-supported differences; annotate Before, keep After clean; separate observation, art judgment and tested behavior.

Use the relevant craft lens from this skill (composition, value, palette, silhouette, material, spacing, vocabulary) at the task's scale. In this targeted mode, the compact comparison/review output in that reference replaces the full decomposition sequence and its mandatory JSON/visual-report bundle. Do not add persuasion scores, regeneration prompts, style saves or baseline packages unless the task calls for them. New work has no invented Before. Full image-decomposition requests retain the existing workflow below.


![Example output: a source image decoded into Craft tags, artistic context, and a reverse-engineered regen prompt](references/example-output.webp)

## What this skill is for

Every image is engineered to do something to whoever looks at it — even a
"candid" phone snap is a set of choices. This skill decomposes an image on
**two axes at once**:

- **CRAFT axis** — *how was this made?* Palette, style lineage, medium,
  technique, references, X-meets-Y pitch lines, and a prompt that could
  regenerate it.
- **INTENT axis (the VDE engine)** — *what is this trying to do to a viewer,
  and how honest is it about that?* Gaze engineering, element roles, engagement
  archetypes, and two scores: **Dopamine Hook** and **Authenticity Gap**.

Alongside both, it **hands the user the words**: the domain names of the
image's parts and candidate style words with what each does and doesn't mean
(Step 4b). Design talk fails on vocabulary before taste; someone who can only
say "the little leafy branches" can't ask for a change until someone says
*laurels*.

The craft axis serves art direction, prompt engineering, and vendor briefs.
The intent axis serves media literacy, content strategy, marketing analysis,
and reading the persuasion architecture of game key-art, ads, and social posts.
One image, both reads.

**Key principle: write like someone who deeply knows THIS specific medium and
can see the strings being pulled — not a generic checklist filled in.**

**Reactivity is the whole game.** Do not run every field on every image. Pick
the depth each axis deserves for *this* image (Step 1 tells you), and omit what
doesn't apply rather than writing "N/A."

---

## Step 1 — Classify the Image + Set the Truth-Claim Flag

Determine the **Primary Image Type**. This drives the metadata schema (Step 8)
*and* how the intent axis behaves.

| Type ID | Description | Trigger signals |
|---|---|---|
| `DIGITAL_ILLUS` | Digital illustration / game art / visual novel / webtoon | Clean line art, stylized anatomy, game UI context, anime-adjacent |
| `CONCEPT_ART` | Concept art / keyframe / production painting | Loose painterly edges, value-first, studio watermark, spec-art feel |
| `PHOTOGRAPHY` | Real-world photography | Photographic grain, depth of field, lens bokeh, real-world lighting |
| `FILM_STILL` | Film / TV / cinematic still | Cinematic framing, color grade, recognizable production aesthetic |
| `3D_RENDER` | 3D render / CGI | Subsurface scattering, perfect geometry, render artifacts, PBR materials |
| `TRADITIONAL_ART` | Traditional painting / drawing / print | Physical texture, paper tooth, visible medium |
| `UI_UX` | UI/UX design / app screenshot / interface | Grid systems, component patterns, typographic hierarchy |
| `SOCIAL_POST` | Social-media image / influencer / lifestyle / meme | Phone-camera look, platform crop (4:5, 9:16), caption/hashtag context, selfie framing |
| `ADVERTISING` | Ad / product hero / campaign key visual | Product hero-lit, logo/copy space, aspirational staging |
| `MIXED_MEDIA` | Mixed / hybrid / unclear | Combine relevant schemas |

Then set the **Truth-Claim Flag** — does this medium implicitly claim to depict
something real that happened?

- **`claims-real`** (PHOTOGRAPHY, most SOCIAL_POST, documentary FILM_STILL): the
  image presents as a real moment. → The **Authenticity Gap** score is
  meaningful and should be computed.
- **`openly-constructed`** (DIGITAL_ILLUS, CONCEPT_ART, 3D_RENDER, most
  ADVERTISING, narrative FILM_STILL, TRADITIONAL_ART, UI_UX): everyone knows
  it's built. → Replace Authenticity Gap with **Construction Transparency**
  (is the intent shown openly, or disguised as something more innocent?), or
  omit if not illuminating.

Record both. They gate Steps 2 and 9.

---

## Step 2 — Compositional Geometry (Intent Layer 1: gaze engineering)

Read how the frame *steers the eye*. This is the mechanical substrate of intent
— before meaning, the composition has already decided where you look first.

Analyze and report:

- **Structure**: Rule of Thirds, Golden Ratio/spiral, central/symmetrical,
  diagonal, triangular, leading lines, framing-within-frame, negative-space push.
- **Primary focal anchor**: what the eye hits first, and *why* (contrast,
  isolation, convergence, face, highest saturation).
- **Gaze path**: the order the eye travels (e.g., "face → product in hand →
  logo bottom-right"). This is the intended reading sequence.
- **Depth staging**: foreground / midground / background separation and how
  depth is manufactured (atmospheric perspective, DoF, overlap, scale).
- **Approximate anchor coordinates**: give normalized `[x, y]` in 0–1 space
  (0,0 = top-left; 1,1 = bottom-right) for the 2–4 key anchors.

**Honesty about precision:** these coordinates are *visually estimated*, not
pixel-measured. Say so. They're for "the hero sits upper-left third," not
survey-grade geometry. If the user needs exact pixels, that's an OpenCV job,
not this skill.

---

## Step 3 — Color Palette Extraction

Identify 6–12 dominant and accent colors.

- Extract actual hex values from visible pixel regions, not approximations.
- Include the full range: darks, mids, lights, accents.
- Order by dominance or light-to-dark.
- Label each color's role (key light, shadow, accent, skin tone, brand color).

Note any **palette-as-persuasion** move: warm skin against cool background to
make a person "pop," brand-color saturation spikes, teal-orange grade for
cinematic gloss, desaturation for "authentic/documentary" coding.

---

## Step 4 — Semantic Element-Utility Map (Intent Layer 2: what each thing is doing)

Don't just detect objects — classify each meaningful element by the **job it
does in the image's argument**. This is the bridge from "what's here" to "why."

For each notable element, assign a role:

| Role | What it does | Examples |
|---|---|---|
| `PROTAGONIST` | The subject the viewer is meant to identify with or desire | Hero character, the influencer, the model |
| `SUPPORTING` | Secondary figures/objects that frame the protagonist | Sidekick, crowd, hands in frame |
| `PROP_FUNCTIONAL` | Objects doing literal narrative work | Weapon, tool, the product being sold |
| `STATUS_MARKER` | Signals wealth, taste, belonging, achievement | Luxury logo, trophy, exotic locale, curated shelf |
| `ATMOSPHERE` | Sets mood, not literal meaning | Fog, bokeh lights, lens flare, weather |
| `STYLE_MARKER` | Signals a subculture, era, or aesthetic in-group | Retro grain, specific fashion, genre iconography |
| `TRUST_CUE` | Signals authenticity/credibility | "Messy" detail, clinical white, expert setting, natural light |

Report as a compact list: `element — role — what it's persuading toward`.
Only include elements that actually carry weight. A photo of one face may have
three entries; a busy ad may have ten.

---

## Step 4b — Parts Map + Vocabulary (hand the user the words)

Step 4 says what each element *does*; this step says what each part is
*called*, so the user can ask for a change by name.

**Parts Map (nomenclature).** Name the subject's meaningful components with the
correct domain term for *this* medium: heraldry/logo (laurels, roundel,
cartouche, wordmark, lockup), character (silhouette break, pauldron, gorget),
UI (hero, nav rail, card, chip), poster (masthead, kicker, border, credit
line). Cheat sheet per image type: `references/nomenclature.md`.

- Build it as a tree: part → sub-part (shield → laurels; type panel → headline).
- Each part: **term**, a one-line **plain gloss** for a non-specialist, rough
  **location** (normalized `[x, y]` as in Step 2, or words when that's too
  precise a claim), and its Step-4 **role** where one applies.
- Only parts that carry weight, typically 5–15. The test: would a user need
  this word to ask for a change?

**Vocabulary candidates.** 3–8 style/quality/technique words that describe
the image ("chunky", "art-deco geometric", "engraved", "flat spot color"), each
with:

- **means** — what it points at here, in observable terms
- **not this** — the nearby readings it excludes (the half that disambiguates;
  "premium" as *restraint* is not "premium" as *more gold*)

These are offers, not verdicts: status **Proposed** until the user adopts one.
Parts you can see are **Observed**. Image analysis never yields **Confirmed**.

---

## Step 5 — Visual Tags

8–15 descriptive tags across: medium/technique (`Cel-Shaded`, `Photorealistic`),
style movement (`Art Nouveau`, `Brutalist`), subject (`Portrait`, `Character
Duo`), mood (`Melancholic`, `Energetic`), era/culture (`JRPG`, `1970s Grain`).
Format: `["Tag One", "Tag Two", ...]`.

---

## Step 6 — Artistic References

6–12 relevant artists, studios, movements, games, films, photographers, or
campaigns, **each with a reason** (say WHY it's comparable). Prioritize by type:

- **DIGITAL_ILLUS / game art**: named illustrators, studios + art directors,
  specific game titles, anime studios.
- **CONCEPT_ART**: named concept artists, studios/franchises.
- **PHOTOGRAPHY**: named photographers, movements, adjacent campaigns.
- **FILM_STILL**: director + cinematographer, productions, grade influences.
- **SOCIAL_POST / ADVERTISING**: comparable creators, brand campaigns,
  platform-native aesthetics (e.g., "that soft-flash night-out look").
- **TRADITIONAL_ART**: movements, named artists, historical context.

---

## Step 6b — Pitch Lines ("X meets Y")

References (Step 6) tell a practitioner *how it looks*. A pitch line tells
anyone *what it IS* — in one breath. This is the elevator move: "the vibe of
Team Fortress 2 with the hero concept from League of Legends" sold Overwatch
in a sentence, because both halves already lived in the listener's head and
the **combination itself** carried the new idea. Individual references cite
parents; a pitch line states a thesis.

Generate **2–4 pitch lines**, each shaped as:

> **[Known thing]'s [specific dimension] + [Known thing]'s [specific
> dimension]** — optionally "with a twist of [Z]" for a third, smaller
> ingredient.

Rules that make these land instead of flop:

- **Name the dimension, never just the IP.** "TF2 + LoL" is noise; "TF2's
  *vibe* + LoL's *hero concept*" is a design thesis. Every half must say what
  it borrows: palette, silhouette language, camera, tone, world logic,
  character design philosophy, rendering style, lighting.
- **Tier the familiarity, and label it.** At least one `mainstream` pairing a
  non-specialist would recognize; let the others go `medium` or `deep-cut`.
  The goal: at least one line lands with whoever is in the room, while the
  deep-cut rewards a reader who knows more.
- **Cross domains when it sharpens.** Game + film, photographer + brand
  campaign, artist + movement. Two halves from different worlds triangulate a
  position better than two neighbors from the same shelf.
- **Earn every half.** Each half must point at something actually visible in
  the image — an observation you already made in Steps 2–6. If you can't
  point at the pixels, cut the line. No vibes-only mashups.
- **They're proposals, not verdicts.** These are conversation-starters the
  user can hand a stakeholder, a vendor, or a skeptical exec. If a line is a
  stretch, say so in its evidence — an honest stretch beats a safe-but-dull
  pairing.

Report each as: `"pitch line" — tier — evidence for each half`.

---

## Step 7 — Technical Summary

3–5 sentences: (1) visual language & palette strategy, (2) composition & spatial
logic, (3) technique & texture, (4) mood/intent/cultural context, (5) notable
qualities. Aim for the precision of a vis-dev brief. Write as if briefing an
outsource vendor or junior artist who needs to match it.

---

## Step 8 — Dynamic Custom Fields + Context-Reactive Metadata

Generate 4–8 medium-specific custom fields that give a practitioner actionable
insight into HOW the image was made, then fill the **reactive metadata schema**
for the Step-1 type. Only include genuinely observable fields; omit rather than
"N/A." The full per-type schemas (DIGITAL_ILLUS, CONCEPT_ART, PHOTOGRAPHY,
FILM_STILL, 3D_RENDER, TRADITIONAL_ART, UI_UX, SOCIAL_POST, ADVERTISING) live in
`references/metadata-schemas.md` — read it and use the matching one.

---

## Step 9 — Intent & Engagement Decode (VDE Layer 3: the engine)

This is the heart of the skill. Answer: **what is this image trying to do to the
viewer, by what mechanism, and how honest is it about it?**

### 9a. Archetype identification

Match the image against the **engagement archetype library** in
`references/intent-archetypes.md` (read it). Identify the 1–4 archetypes in play
and give each a **confidence 0.0–1.0**. Archetypes span both worlds — a game
key-art's "Power Fantasy" and an influencer post's "Aspirational Flex" are the
same library. The library is extensible; if a real pattern isn't listed, name it
and describe its signals rather than forcing a bad fit.

Report each as: `Archetype — confidence — the specific signals in THIS image
that trigger it`.

### 9b. Dopamine Hook Score (0–100)

How hard is this image engineered for immediate attention capture? Score it and
justify from observable mechanics:

- Direct eye contact / face salience (+)
- Implied motion or a frozen "peak action" moment (+)
- Curiosity gap / pattern-interrupt / "wait, what?" (+)
- Saturation, contrast, or luminance spike vs. surroundings (+)
- Sexual, threat, or food/wealth salience (+)
- Text hook / number / arrow / emoji overlay (+, common in thumbnails)

Band it: **0–30 low / quiet**, **31–60 moderate**, **61–85 high / engineered**,
**86–100 maximum / hook-maxed**. Give the number, the band, and the 2–4 biggest
contributors.

### 9c. Authenticity Gap  *(reactive — Truth-Claim Flag)*

**If `claims-real`:** score 0–100 the distance between what the image *presents
as* (spontaneous, real, unposed) and what it *is* (constructed, staged,
retouched, styled). Evidence: posing that reads as candid, "invisible" studio
light dressed as natural, retouching, impossible-luck framing, a caption that
oversells. **Low gap** = honest/candid; **high gap** = curated performing as
spontaneous. Name the tells.

**If `openly-constructed`:** skip the gap; instead give a one-line
**Construction Transparency** read — is the intent worn openly (obvious ad,
obvious hero shot) or disguised as something more innocent (native-ad mimicry,
"organic" product placement, astroturfed authenticity)?

### 9d. Viewer-effect summary

2–4 sentences in plain language: who this is aimed at, the feeling it's built to
produce, the action it's nudging toward, and your honest read of the gap between
its surface and its purpose. This is the payload — write it like you're teaching
someone to see it too.

---

## Step 10 — Reverse-Engineered Generation Prompt

A single-paragraph prompt (2–5 sentences) to recreate the image in a
text-to-image model: subject (what/how many/arrangement), style & technique,
2–3 key references, lighting & composition, medium/substrate, quality modifiers.
One flowing string, tuned for Midjourney / DALL·E / Stable Diffusion.

---

## Step 11 — Title

Infer an evocative (not literal) title a thoughtful art director would assign;
2–5 words.

---

## Output Format

Always produce TWO outputs (JSON report + visual report). A third, the
**style save** sidecar, is conditional (see 3 below).

### 1. JSON Report

```json
{
  "title": "...",
  "imageType": "...",
  "truthClaim": "claims-real | openly-constructed",
  "technicalSummary": "...",
  "compositionGeometry": {
    "structure": "e.g. Rule of Thirds + leading lines",
    "focalAnchor": "what the eye hits first + why",
    "gazePath": ["face", "product", "logo"],
    "depthStaging": "FG/MG/BG description",
    "anchors": [{ "label": "hero face", "xy": [0.33, 0.28], "estimated": true }]
  },
  "colors": [{ "hex": "#XXXXXX", "role": "label" }],
  "elementUtility": [
    { "element": "...", "role": "PROTAGONIST", "persuadesToward": "..." }
  ],
  "parts": [
    { "id": "P1", "name": "shield", "status": "Observed", "role": "PROTAGONIST",
      "note": "plain gloss for a non-specialist",
      "anchor": { "source": "S1", "xy": [0.5, 0.5] } },
    { "id": "P2", "name": "laurels", "parent": "P1", "status": "Observed",
      "note": "paired leafy branches curving up either side, like a medal wreath",
      "anchor": { "source": "S1", "region": "left and right of shield" } }
  ],
  "lexicon": [
    { "id": "L1", "term": "engraved", "kind": "style | quality | technique | motif | part",
      "means": "fine parallel hatch lines carry the shading",
      "gloss": "looks cut into metal, like a banknote",
      "notThis": ["embossed / raised", "sketchy pencil hatching"],
      "status": "Proposed", "sourceSpan": "assistant proposal; based on hatching in the shield" }
  ],
  "tags": ["..."],
  "artisticReferences": ["Name — why"],
  "pitchLines": [
    {
      "line": "Team Fortress 2's readable team-shooter silhouettes + League of Legends' hero-first character design",
      "tier": "mainstream | medium | deep-cut",
      "evidence": "what in THIS image earns each half"
    }
  ],
  "customFields": [{ "label": "...", "value": "..." }],
  "metadata": { },
  "intent": {
    "archetypes": [
      { "name": "Aspirational Flex", "confidence": 0.8, "signals": "..." }
    ],
    "dopamineHookScore": { "score": 0, "band": "low|moderate|high|maximum", "drivers": ["..."] },
    "authenticityGap": { "score": 0, "tells": ["..."] },
    "constructionTransparency": "only if openly-constructed; else omit",
    "viewerEffect": "..."
  },
  "generatedPrompt": "..."
}
```

Include `authenticityGap` **or** `constructionTransparency`, not both — whichever
the Truth-Claim Flag selected.

`parts` and `lexicon` use the style-save item shapes (`references/style-save.schema.json`),
so they drop straight into a sidecar: `S1` is the analyzed image, the part's
plain gloss goes in `note`, and statuses are `Observed` or `Proposed` only,
never `Confirmed`. A part term the user most needs to learn may also get a
`kind: "part"` lexicon entry, linked from the part by `lexiconId`.
`style`/`quality` terms must carry at least one `notThis`.

### 2. Visual Report (markdown)

1. **Title** as H1
2. **Image Type + Truth-Claim** called out (e.g., `Social Post — claims-real`)
3. **⚡ Pitch Lines** — the 2–4 one-liners as blockquotes with tier labels.
   Deliberately placed *before* the detail: a reader should get *what it is*
   before *how it's built* — this is the elevator moment.
4. **🏷️ Parts & Vocabulary** — words before detail. Parts as an indented
   list, `term — gloss` (sub-parts nested under their parent). Vocabulary as
   `term — means / not this`, marked as proposed.
5. **Technical Summary** — paragraph
6. **Composition & Gaze** — structure, focal anchor, gaze path, depth (anchors as a small list)
7. **Artistic References** — comma-separated, each with a WHY
8. **Generated Prompt** — blockquote
9. **Tags** — inline badges
10. **Color Palette** — inline hex codes with role labels
11. **Element-Utility Map** — clean table (element / role / persuades toward)
12. **Custom Fields** — table
13. **Metadata** — two-column table, only populated fields
14. **🎯 Intent Decode** — archetypes (with confidence), Dopamine Hook Score (number + band + drivers), Authenticity Gap *or* Construction Transparency, and the viewer-effect summary. Put this section last and make it the strongest.

### 3. Style Save sidecar (conditional)

A machine-readable twin of the report, `<subject-slug>.style.json`, for
resuming, diffing, and handing to the next tool. Rules and file conventions:
`references/style-save.md`; schema: `references/style-save.schema.json`.

**Write it when:** the user asks for it, the report is being written to disk
(save it next to the report), or an existing `*.style.json` for the subject is
supplied. In plain chat use without those triggers, just offer it in one line.

**Updating a supplied save:** load it first and reuse its terms; keep every
existing ID (never renumber or recycle), add new items with the next free ID,
bump `meta.revision`, append `image-decomp@3.2` to `meta.producedBy` (unless already last), and keep
existing statuses as they are (a `Confirmed` term stays `Confirmed`).

**Mapping:**

| Report field | Save section |
|---|---|
| the analyzed image | `sources` S1, `kind: "image"` |
| `parts` | `parts` |
| `lexicon` | `lexicon` |
| `colors` | `palette` (status `Observed`) |
| `artisticReferences` worth borrowing | `refs`, `use: "borrow"`, status `Proposed`; each reference gets its own source (`kind: "other"`, `ref` = the name) |
| `generatedPrompt` | `prompts` G1, `derivedFrom` its source IDs |

**Status rule:** image analysis yields `Observed` (visible) or `Proposed`
(offered). Never `Confirmed`; only the user's own words confirm. Only include
sections you filled. Validate against the schema when a JSON-schema validator
is available; otherwise check required fields by eye.

**Companions (optional, if installed):** `vector-translator` can fork a vague
ask ("more premium") into named readings along axes using the save, and
`art-brief` ingests it; this skill works fully alone without either.

---

## Quality Standards

- **No N/A padding.** Omit inapplicable fields. Every shown field adds value.
- **Reactive, not templated.** Metadata AND intent must reflect the actual image
  type. Don't run Authenticity Gap on a knight in oil paint; don't skip it on a
  "candid" influencer selfie.
- **Color accuracy.** Analyze actual pixel regions, not approximations.
- **Specificity beats vibes.** "Primary subject offset 30% left, rim-lit against
  atmospheric mid-ground" beats "good composition." "Direct eye contact + red
  saturation spike drive the hook" beats "engaging."
- **Confidence, honestly.** Mark inferences ("likely Clip Studio brushwork";
  "~0.6 confidence on the Thirst archetype"). Never invent unseen detail.
- **Terms point at pixels.** Every part name and vocabulary word must point at
  something visible in the image. If you're unsure of the domain term, say so
  ("likely called a *cartouche*; check with a heraldry source") rather than
  inventing a confident-sounding one.
- **Intent read is descriptive, not moralizing.** Decode the mechanism plainly.
  Persuasion isn't automatically sinister — a game key-art SHOULD sell a power
  fantasy. Name the technique; let the reader judge.

---

## Example Use Cases

- Game art direction: read a competitor's key-art power fantasy before briefing
- Marketing/content strategy: decode why an ad or thumbnail converts
- Media literacy: teach someone to see staging in a "candid" post
- AI prompt engineering: extract a regeneration prompt
- Outsource vendor briefs: match a target aesthetic with specificity
- Portfolio/reference documentation
