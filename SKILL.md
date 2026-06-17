---
name: composer-grammar
description: >-
  Design an Elden-Ring-style constrained-grammar message composer for any
  domain — a small set of building blocks that compose a huge, always-grammatical
  range of messages, while emitting structured tokens for logging/ML. Produces a
  full composer design (vocabulary, token scheme, optional conjunctions, worked
  examples) plus ready-to-use TypeScript (SlotKind/CompState/CompSubject/SLOT_OPTIONS/
  COMPOSER + fillTemplate/addPhrase) and the progressive-disclosure UI pattern.
  Trigger when the user says any of: "design a message composer", "build a phrase
  grammar for X", "Elden Ring messaging for Y", "constrained input / structured
  input without free text", "let users describe X fast on a phone", "canned phrases
  are cluttering the screen", "I need both readable prose AND structured labels",
  or asks to turn free-text capture into typed, taggable input.
---

# Composer Grammar — constrained-grammar message composers

Port FromSoftware's *Elden Ring* messaging technique to **any** domain: instead of
free text (no structure) or a flat list of canned phrases (finite, screen-cluttering),
users compose from a tiny grammar where **grammaticality lives in the template, not
the author**. Every message comes out coherent by construction, and every tap also
yields a decomposed token for structured logging / ML training labels.

This skill takes a **DOMAIN** and **USE CASE** and produces a complete composer
design: vocabulary, token scheme, optional conjunctions, worked examples, and a
ready-to-use data structure + helpers + UI pattern.

---

## 1. The technique

Elden Ring lets players write messages from a constrained grammar rather than free
text or a fixed phrase list:

```
Template × Word  [+ Conjunction + Template × Word]
```

~20 sentence templates ("Be wary of \*\*\*", "\*\*\* ahead") × ~100 categorized words
× 8 conjunctions → **thousands** of coherent messages. Finiteness, screen clutter,
and structured capture are all solved in one move because the author only ever picks
*fillings*, never *sentence shapes*.

Generalized into a three-part composer grammar:

```
SUBJECT (the noun / phenomenon being described)
  × STATE  (a sentence template — what the subject is doing — that MAY carry one typed SLOT)
  × shared SLOTS (typed, reusable word-lists: direction / time / place / severity / …)
  [+ optional CONJUNCTIONS to chain phrases]
```

**UI = progressive disclosure.** Tap a SUBJECT → only *its* STATES show → tap a STATE
that needs a SLOT → pick the slot value → a readable phrase is composed and appended to
a text field. Never more than one subject's states on screen. One-handed, phone-fast.

**Two outputs from one tap:**
1. **Human-readable prose** — appended to an editable note (e.g. `·`-joined). This is
   what humans read and what you feed to any downstream LLM/draft step.
2. **A decomposed token** — e.g. `wind:out_of:sw`, `od:building_when:after2`. This is
   the structured signal at the granularity that actually predicts the outcome
   (`subject : state : slot`). Logs cleanly; becomes ML training labels for free.

**Why it beats the obvious approaches**

| Approach | Finite? | Screen clutter | Structured signal |
|---|---|---|---|
| Free text | No (good) | None (good) | **None** (bad) |
| Flat canned-phrase list | **Yes** (bad) | **High** (bad) | Coarse (per-phrase) |
| **Composer grammar** | No | Low (progressive) | **Fine-grained tokens** |

The grammar fixes finiteness, clutter, AND structured-data capture simultaneously.

---

## 2. Algorithm — derive a grammar for a new domain

Follow these steps in order. Keep everything **PROVISIONAL** — see step 8.

**Step 0 — Confirm domain & use case.** If the user hasn't named the worked-example
domain, ask. Pin down: who composes (the author's role), on what device, and what the
captured data is *for* (a log? a broadcast? training a model? all three?). The "for"
decides token granularity.

**Step 1 — Enumerate SUBJECTS.** List the nouns/phenomena the author talks about. These
are the top-level chips — the things that *have states*. Aim for ~8–15. Each gets a
short `word` (the lowercase noun used inside templates, e.g. `wind`, `OD`, `latency`).
Order them by tap-frequency (most-tapped first) — this is a phone keyboard, not an
alphabetical index.

**Step 2 — For each subject, enumerate STATES.** A state is *what the subject is doing*
— expressed as a **template** (`tpl`) with `{subj}` and at most one `{slot}` placeholder.
Aim for 3–8 states per subject. Templates carry ALL the grammar: articles, word order,
capitalization. The author never types a word, only picks a state.
- Prefer `{subj}`-relative templates (`"Strong {subj}"`, `"{subj} building {when}"`) so
  one state reads correctly for any subject sharing it.
- A state with no slot is a complete phrase on its own (`"Light & variable {subj}"`).
- A state's `label` is the short chip text; the `tpl` is the full prose.

**Step 3 — Factor out shared SLOTS.** Whenever two states need the same kind of value
(a compass direction, a time, a place, a severity), make it a **SlotKind** with a
shared `SLOT_OPTIONS` word-list — don't inline it. Typical reusable kinds: direction,
time/when, place/feature, severity, magnitude, quantity, person/role. Each option has a
`key` (token-stable, lowercase) and a `label` (display + prose).

**Step 4 — Design the TOKEN scheme.** Token = `subject.key : state.key [ : slot.key ]`.
- Colon-delimited, all lowercase, segments are stable identifiers (never the display
  labels — labels can change, keys must not).
- Granularity rule: tokens must distinguish whatever predicts your outcome. If
  "OD building" and "OD building after 2pm" lead to different decisions, the time slot
  MUST be in the token. If a slot is cosmetic, you may omit it from the token.
- Tokens are a `text[]` / `string[]` set per message — dedupe on insert.

**Step 5 — Decide on CONJUNCTIONS (optional).** Add them only if chaining *changes
meaning* (causal "so", contrastive "but", temporal "then"). Many domains don't need
them — a `·`-joined list of phrases reads fine and is simpler. If you add them, they're
a fourth pick between two committed phrases; token them too (`conj:so`) if the
relationship is signal.

**Step 6 — Write 5–8 worked sample messages.** Show the *range*: a one-tap phrase, a
slotted phrase, a multi-phrase note, an edge case. For each, show BOTH outputs (prose +
tokens). This is your spec's acceptance test and the fastest way to spot gaps.

**Step 7 — Emit the data structure + helpers + UI.** Use the template in §3 (TypeScript
by default; ask if the user wants another stack). Ship `fillTemplate()`, `addPhrase()`,
and the progressive-disclosure render.

**Step 8 — Mark vocab PROVISIONAL; plan expert refinement.** The first vocab is a
strawman. The real subjects/states are *the domain expert's actual decision drivers* —
they are the training labels. Explicitly tell the user: sit with a practitioner, watch
them describe real situations, and rename/add/cut subjects and states to match their
words. Note where vocab should eventually be data-driven (DB-managed, per-tenant) rather
than hardcoded.

---

## 3. Data-structure template (TypeScript)

Mirror this shape. The `SlotKind` union, `SLOT_OPTIONS`, and `COMPOSER` array are the
**only** things that change per domain; the helpers and UI are reusable as-is.

```ts
// ---- Types ---------------------------------------------------------------
type SlotKind = 'dir' | 'when' | 'place'          // ← your shared typed slots

interface CompState  { key: string; label: string; tpl: string; slot?: SlotKind }
interface CompSubject { key: string; label: string; word: string; states: CompState[] }

// ---- Shared typed slots (reusable word-lists) ----------------------------
const SLOT_OPTIONS: Record<SlotKind, { key: string; label: string }[]> = {
  dir:   ['N','NE','E','SE','S','SW','W','NW'].map(d => ({ key: d.toLowerCase(), label: d })),
  when:  [['now','now'],['soon','soon'],['later','later']].map(([key,label]) => ({ key, label })),
  place: [['here','here'],['nearby','nearby']].map(([key,label]) => ({ key, label })),
}

// ---- The grammar: subjects × states --------------------------------------
const COMPOSER: CompSubject[] = [
  { key: 'subjectKey', label: 'Subject', word: 'subject', states: [
    { key: 'plain',   label: 'is strong',  tpl: 'Strong {subj}' },                 // no slot
    { key: 'fromDir', label: 'from the',   tpl: '{subj} from the {dir}', slot: 'dir' }, // slotted
    { key: 'timed',   label: 'changing',   tpl: '{subj} changing {when}', slot: 'when' },
  ] },
  // … more subjects
]

// ---- Helper: fill a template into readable prose -------------------------
function fillTemplate(tpl: string, word: string, slotVal: string | null): string {
  let s = tpl.replace('{subj}', word)
  if (slotVal) s = s.replace(/\{[a-z]+\}/, slotVal)   // replaces the one typed {slot}
  return s.charAt(0).toUpperCase() + s.slice(1)
}

// ---- Helper: commit a composed phrase ------------------------------------
// Appends readable prose to `note` (· separated) AND records the decomposed
// token. Wire setNote/setTokens to your component state.
function addPhrase(
  subj: CompSubject,
  st: CompState,
  slot: { key: string; label: string } | null,
  setNote: (fn: (n: string) => string) => void,
  setTokens: (fn: (t: string[]) => string[]) => void,
) {
  const text  = fillTemplate(st.tpl, subj.word, slot?.label ?? null)
  const token = `${subj.key}:${st.key}${slot ? `:${slot.key}` : ''}`
  setNote(n => (n.trim() ? `${n.replace(/\s+$/, '')} · ${text}` : text))
  setTokens(t => (t.includes(token) ? t : [...t, token]))   // dedupe
}
```

### Progressive-disclosure UI pattern (React sketch)

Three pieces of state drive it: `compSubject` (the expanded subject), `pendingState` (a
state awaiting its slot pick), and the committed `tokens` / `note`.

```tsx
const [compSubject,  setCompSubject]  = useState<string | null>(null)
const [pendingState, setPendingState] = useState<CompState | null>(null)
const openSubject = COMPOSER.find(s => s.key === compSubject) ?? null

// 1) SUBJECT row — always visible. Tapping toggles the open subject.
{COMPOSER.map(s => (
  <button key={s.key}
    onClick={() => { setCompSubject(compSubject === s.key ? null : s.key); setPendingState(null) }}>
    {s.label}
  </button>
))}

// 2) STATE row — only the open subject's states. A slotted state shows "…".
{openSubject && !pendingState && openSubject.states.map(st => (
  <button key={st.key}
    onClick={() => st.slot ? setPendingState(st) : addPhrase(openSubject, st, null, …)}>
    {st.label}{st.slot ? ' …' : ''}
  </button>
))}

// 3) SLOT row — only when a slotted state is pending. Picking commits the phrase.
{openSubject && pendingState && (
  <>
    <button onClick={() => setPendingState(null)}>‹ back</button>
    {SLOT_OPTIONS[pendingState.slot!].map(opt => (
      <button key={opt.key} onClick={() => addPhrase(openSubject, pendingState, opt, …)}>
        {opt.label}
      </button>
    ))}
  </>
)}

// `note` feeds an editable <textarea> (humans + any AI draft step).
// `tokens` (string[]) is logged as the structured signal / training labels.
```

Key UI rules:
- Only ever **one** subject's states on screen (collapse on commit: `setCompSubject(null)`).
- A slotted state goes to the slot picker; a slotless state commits immediately.
- The note stays a real, editable text field — the chips *seed* it; users can still type.
- `addPhrase` does both outputs atomically, so prose and tokens never drift.

---

## 4. Fully worked example — flight-ops weather composer

**Domain:** aerotow flight-park operations. **Use case:** a tow operator at the field
makes a go/no-go call and broadcasts conditions to pilots. They need to describe weather
**fast, one-handed, on a phone**, AND the captured factors must become training labels
that predict go/no-go (AT-ops rules ≠ cross-country soaring rules — the vocab is the
operator's own decision drivers). Outputs: a readable note (also fed to an AI phone-script
draft) + a `factors text[]` of decomposed tokens stored on each `weather_call`.

### 4a. Shared slots

```ts
type SlotKind = 'dir' | 'when' | 'feature'

const SLOT_OPTIONS: Record<SlotKind, { key: string; label: string }[]> = {
  dir:     ['N','NE','E','SE','S','SW','W','NW'].map(d => ({ key: d.toLowerCase(), label: d })),
  when:    [['now','now'],['soon','soon'],['early','early'],['morning','this morning'],
            ['midday','midday'],['afternoon','this afternoon'],['evening','this evening'],
            ['late','late'],['allday','all day']].map(([key,label]) => ({ key, label })),
  feature: [['mtn','mountain'],['ridge','ridge'],['valley','valley'],['lz','LZ']]
            .map(([key,label]) => ({ key, label })),
}
```

### 4b. Subjects × states (the grammar)

12 subjects, each with 3–8 states. Abbreviated — full set follows the same shape:

```ts
const COMPOSER: CompSubject[] = [
  { key: 'wind', label: 'Wind', word: 'wind', states: [
    { key: 'out_of',     label: 'out of the',        tpl: '{subj} out of the {dir}', slot: 'dir' },
    { key: 'lv',         label: 'light & variable',  tpl: 'Light & variable {subj}' },
    { key: 'strong',     label: 'strong',            tpl: 'Strong {subj}' },
    { key: 'gusty',      label: 'gusty',             tpl: 'Gusty {subj}' },
    { key: 'switchy',    label: 'switchy',           tpl: 'Switchy {subj}' },
    { key: 'down_strip', label: 'down the strip',    tpl: '{subj} straight down the strip' },
    { key: 'picking_up', label: 'picking up',        tpl: '{subj} picking up {when}', slot: 'when' },
    { key: 'easing',     label: 'easing',            tpl: '{subj} easing {when}', slot: 'when' },
  ] },
  { key: 'od', label: 'Overdevelopment', word: 'OD', states: [
    { key: 'building',      label: 'building',        tpl: '{subj} building' },
    { key: 'building_when', label: 'building (time)',  tpl: '{subj} building {when}', slot: 'when' },
    { key: 'to',            label: 'to the',          tpl: '{subj} to the {dir}', slot: 'dir' },
    { key: 'overhead',      label: 'overhead',        tpl: '{subj} overhead' },
    { key: 'capping',       label: 'capping the lift', tpl: '{subj} capping the lift' },
  ] },
  { key: 'rotor', label: 'Rotor', word: 'rotor', states: [
    { key: 'off',     label: 'off the',     tpl: '{subj} off the {feature}', slot: 'feature' },
    { key: 'on_flow', label: 'on (dir) flow', tpl: '{subj} on {dir} flow', slot: 'dir' },
    { key: 'in_lz',   label: 'in the LZ',   tpl: '{subj} in the LZ' },
  ] },
  { key: 'window', label: 'Time Window', word: 'window', states: [
    { key: 'good_when',   label: 'good (time)',     tpl: 'Good {subj} {when}', slot: 'when' },
    { key: 'short',       label: 'short',           tpl: 'Short {subj}' },
    { key: 'opens',       label: 'opens',           tpl: '{subj} opens {when}', slot: 'when' },
    { key: 'closes',      label: 'closes',          tpl: '{subj} closes {when}', slot: 'when' },
    { key: 'delay_open',  label: 'delay open until', tpl: 'Delay open until {when}', slot: 'when' },
    { key: 'close_early', label: 'close early',     tpl: 'Close early' },
    { key: 'ending',      label: 'ending soon',     tpl: '{subj} ending soon' },
  ] },
  // … crosswind, rain, lightning, storms, lift, ceiling, visibility — same shape.
]
```

Note the design choices this surfaces:
- **`od` `word` is `"OD"`** — uppercase noun, so `fillTemplate` capitalization still reads
  right (`"OD building"`, not `"oD building"`); the `.charAt(0).toUpperCase()` is harmless.
- **`ceiling.low_clouds`** is a fixed coaching sentence (`"Low clouds — fly to 1,500, not
  3,000"`) with no `{subj}` at all — a state template is free to be a whole canned line
  when the operator's mental model wants one.
- **`when` labels differ from keys** (`midday` → `"midday"`, `morning` → `"this morning"`)
  so prose reads naturally while the token stays terse.

### 4c. Token scheme

`subject.key : state.key [ : slot.key ]`, stored as `factors text[]` per call:

| Composed prose | Token |
|---|---|
| Wind out of the SW | `wind:out_of:sw` |
| OD building this afternoon | `od:building_when:afternoon` |
| Rotor off the ridge | `rotor:off:ridge` |
| Strong wind | `wind:strong` |
| Close early | `window:close_early` |

Granularity is deliberate: `wind:out_of:sw` and `wind:out_of:n` are *different labels*
because a SW wind down the strip is fine and a N crosswind is not — direction predicts the
call, so it lives in the token. This token set, accumulated over many calls, is the
training corpus for conditioning the AI draft on the operator's own history.

### 4d. Conjunctions — deferred (correctly)

The note `·`-joins phrases (`Wind out of the SW · OD building after 2 · last tow 5pm`),
which reads fine, so conjunctions were **not** shipped. They're noted as a *later* option
(ER's "but / so / then") for when contrastive/causal chaining proves it adds signal —
exactly the §2-step-5 judgment call.

### 4e. Worked sample messages (range)

| # | Taps | Prose (note) | Tokens (factors) |
|---|---|---|---|
| 1 | Wind → strong | `Strong wind` | `["wind:strong"]` |
| 2 | Wind → out of the → SW | `Wind out of the SW` | `["wind:out_of:sw"]` |
| 3 | OD → building (time) → this afternoon | `OD building this afternoon` | `["od:building_when:afternoon"]` |
| 4 | Wind → out of the → SW · OD → building (time) → afternoon | `Wind out of the SW · OD building this afternoon` | `["wind:out_of:sw","od:building_when:afternoon"]` |
| 5 | Rotor → off the → ridge | `Rotor off the ridge` | `["rotor:off:ridge"]` |
| 6 | Window → delay open until → midday | `Delay open until midday` | `["window:delay_open:midday"]` |
| 7 | #4 then operator types ` · last tow 5pm` | `Wind out of the SW · OD building this afternoon · last tow 5pm` | `["wind:out_of:sw","od:building_when:afternoon"]` |
| 8 | Ceiling → low clouds (1.5k ok) | `Low clouds — fly to 1,500, not 3,000` | `["ceiling:low_clouds"]` |

#7 shows the prose/token split on purpose: free-typed prose enriches the **note** (and
the AI draft) without polluting the **tokens** — structured signal stays clean while
humans keep full expressive freedom.

---

## 5. Output checklist for the skill

When invoked, deliver all of:

1. **Vocabulary** — SUBJECTS, per-subject STATES (templates with `{slot}` placeholders),
   shared typed SLOT word-lists.
2. **Token scheme** — the `subject:state:slot` convention + granularity rationale tied to
   the use case's outcome.
3. **Conjunctions** — only if chaining changes meaning; otherwise say so and recommend
   `·`-joining.
4. **5–8 worked sample messages** — showing range, each with BOTH prose and tokens.
5. **Ready-to-use data structure** — `SlotKind`, `CompState`, `CompSubject`,
   `SLOT_OPTIONS`, `COMPOSER`, plus `fillTemplate()` / `addPhrase()` and the
   progressive-disclosure UI (TypeScript by default — ask if another stack).
6. **Provisional-vocab guidance** — state plainly that subjects/states are a strawman,
   that the real vocab = the domain expert's decision drivers, and where it should later
   become data-driven (per-tenant, DB-managed) rather than hardcoded.
