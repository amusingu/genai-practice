# LabLens AI: Final Product Requirements Document

**Author:** Ategeka Musinguzi
**Course:** Generative AI + Algorithmic Systems (ESTM 60244), Final Project
**Version:** Final, December 3, 2026
**Prototype described here:** the checkpoint version submitted for the Prototype Revision milestone (Nov 2026). It is unchanged for the final.

| | |
|---|---|
| Live prototype | https://lab-lens-ai.replit.app/lablens-streamlit/ |
| Repository | https://github.com/amusingu/genai-practice |
| Checkpoint evidence | [revision.md](revision.md): test table (section 3), feedback response (section 2), before-and-after comparison (section 3) |
| Raw test output | [tests/test_output.txt](tests/test_output.txt) |

---

## 1. Problem and primary user

**Primary user:** a graduate student researcher in a physical science, engineering, or biomedical lab.

**Context:** one experiment leaves a trail of records in different places. Settings go in a paper notebook, a photo goes on a phone, and the measurement goes into a file on the instrument PC. Weeks later, when the student writes a paper, reports to an advisor, or tries to repeat a run, they have to rebuild what happened: which sample, which equipment, which settings, and what went wrong.

**The need:** an accurate, structured record of each experiment that takes almost no extra effort on the day of the experiment. Students know they should log runs properly. They skip it because it means retyping and tagging everything by hand, at the end of a long day at the bench.

**Intended benefit:** the researcher writes notes the way they already do, and LabLens turns them into a record they can search, check, and trust. The time saved matters, but the real benefit is a record that someone (the student, their advisor, or a future lab member) can use to reproduce the work.

**Non-goals for this prototype:** connecting to lab instruments directly, replacing an electronic lab notebook, and storing records long term.

---

## 2. Central user journey

| Step | What the user does | How LabLens responds | What the user gets |
|---|---|---|---|
| 1. Add notes | Pastes raw notes, picks a sample note, or attaches a TXT/CSV instrument file | Reads the text. A photo is listed by name only, with a message asking the user to type its key values | Their notes in one place |
| 2. Extract | Clicks **Extract draft record** | Pulls out date, sample ID, equipment, settings, observations, follow-ups, and file names. Each field is labeled *found*, *ambiguous*, or *not found*. Empty or non-lab text is refused with a specific message | A draft record, plus warnings for missing or conflicting values |
| 3. Review | Opens "Where this came from" under each field, edits values, picks between conflicting values, and edits the settings table | Shows the exact words each value came from and rebuilds the summary from the corrected values | A record they have checked against their own notes |
| 4. Confirm or reject | Ticks "I checked these values against my original notes", then clicks **Confirm record** or **Reject draft** | Confirm stays locked until there is a sample ID, every conflict is resolved, and the box is ticked. Confirming saves the record to the session log and notes which fields the user edited | A confirmed record in the log, downloadable as JSON |

**Example:** the note "Nov 3 2026. Sample GaN-117. Ran PECVD SiN deposition, 300C, 40 min. Thickness looked thin on ellipsometer, recheck tomorrow." becomes a record with date *Nov 3 2026*, sample *GaN-117*, equipment *PECVD, ellipsometer*, settings *300 C* and *40 min*, and the follow-up flagged.

---

## 3. Features and status

| Feature | Status | Notes |
|---|---|---|
| Paste notes, choose a sample note | **Functional** | Two synthetic sample notes included |
| Read TXT/CSV instrument files | **Functional** | Up to 20,000 characters, read in memory |
| Extract fields from notes | **Simulated** | A rule-based stand-in (`extractor.py`) plays the role of the planned AI model. See section 4 |
| Show the source words for every value | **Functional** | "Where this came from" under each field, plus the original notes side by side |
| Flag missing and conflicting values | **Functional** | Missing values are never filled in. Two different values for one field (e.g. W-12 and W-14) force a choice |
| Edit fields and the settings table | **Functional** | The summary updates from the edits |
| Confirm/reject with a check box gate | **Functional** | Records which fields the user changed |
| Session log and JSON download | **Functional** | Lost when the tab closes |
| Refuse empty, non-lab, or image-only input | **Functional** | Each case gets its own message |
| Flag hedged values ("LT-3? maybe LT-8") as uncertain | **Partial** | Not flagged today. The source words are still shown, and the user must still check before confirming |
| Read photos of handwritten notes (OCR or vision model) | **Planned** | Photos are listed but not read |
| Live multimodal AI extraction | **Planned** | Top next priority |
| Saving records between sessions, linking related runs | **Planned** | |

Everything marked *Planned* is a future idea. It is not part of the submitted prototype.

---

## 4. AI role

| | |
|---|---|
| **Task** | Turn unstructured lab notes, instrument text, and (later) photos of handwritten notes into a structured experiment record |
| **Inputs** | Pasted notes and TXT/CSV files today. Photos are planned |
| **Outputs** | Date, sample ID, equipment, settings, observations, follow-ups, linked files, a summary, and for each value, the source words it came from and a status (found, ambiguous, not found) |
| **Place in the flow** | Step 2 (Extract). It produces a *draft*. Nothing is saved until the user reviews and confirms it in steps 3 and 4 |
| **Intended value** | It removes the retyping and tagging that researchers skip, so a usable record exists from day one |
| **User control** | Every value can be edited. Conflicts must be resolved by the user. Confirm is locked until the user ticks the check box. Reject discards the draft completely |

**How the simulation works:** in the submitted prototype, `extractor.py` stands in for the model. It uses transparent pattern matching: date formats, labeled sample IDs ("Sample ID:", "wafer", "sample"), a word list of equipment and process steps, numbers with units (C, min, W, nm, sccm, rpm, and others), and cue words for observations ("looked", "uneven", "thin") and follow-ups ("recheck", "redo", "tomorrow"). This is a Wizard-of-Oz setup: it lets me test whether the review experience works, without paying for or debugging a model API. It does not understand chemistry or physics.

**Why AI rather than rules, search, or templates:** the checkpoint tests show where rules run out.
- **Rules only know their word lists.** The stand-in missed "laser" as equipment, because it wasn't in the list. Every lab, instrument, and student has different shorthand.
- **Rules can't read doubt.** In "LT-3? maybe LT-8", the meaning sits in "?" and "maybe". A language model can read the writer's uncertainty; a pattern match cannot.
- **Rules and search can't read handwriting or photos.** Much of the record lives there.
- **Templates move the work back to the user.** A form with fixed fields would fix the extraction problem, but it asks the student to rewrite their notes in the form's structure. That is exactly the step they skip today.

AI is useful here because it can read messy, varied text and images the way a lab mate would. The review screen exists because AI can also be confidently wrong.

---

## 5. Implementation overview

```mermaid
flowchart LR
    A[Researcher's notes<br/>pasted text, TXT/CSV file] --> B[app.py<br/>Streamlit interface]
    B --> C[extractor.py<br/>rule-based stand-in<br/>for the AI model]
    C --> D[Draft record<br/>values + source words<br/>+ found/ambiguous/not found]
    D --> E[Review screen<br/>edit, choose, check box]
    E -->|Confirm| F[Session log<br/>JSON download]
    E -->|Reject| G[Draft discarded]
```

- **Interface:** a single Streamlit page (`app.py`), hosted on Replit. In Replit the app lives in `artifacts/lablens-streamlit/` and is started by `run.py`.
- **Data:** synthetic sample notes only. Uploaded files are read in memory. Records are kept in the browser session and disappear when the tab closes. There is no database.
- **Services:** no model or outside service is connected. The "AI" step is `extractor.py` (see section 4).
- **Manual steps:** the user types in the values from any photo, and checks every value before confirming.
- **Planned live version:** the same review screen, with `extractor.py` replaced by a call to a multimodal model. The model would be told to return "not found" rather than guess, and every value it returns would be checked against the source text before display.

---

## 6. Evidence and decisions

These come from the checkpoint tests and feedback in [revision.md](revision.md). The extraction step is rule-based, so the evidence is about the **user experience and the safeguards**, not about how accurate a real AI model would be.

**Finding 1: custom notes were the real path, and they didn't work.** When I tested the first live app, every note a user typed produced the same placeholder record (`EXP-2026-9999`, "Custom Sample / Ingested", "General Workbench Log"), even when the sample ID and settings were written plainly. *Decision:* make extraction from the user's own text the first priority, and remove all placeholder values. After the revision, the same GaN-117 note produced a record built from its own words ([before-and-after table](revision.md#before-and-after-same-input)).

**Finding 2: the safeguard works for clear conflicts, but not for hedged wording.** The Risk case (two wafers, "not sure which one cracked") passed: the sample ID was marked ambiguous and Confirm stayed locked until a choice was made. The Challenge case ("LT-3? maybe LT-8") was only Partial: LT-3 was shown as if it were certain. *Decision:* I reported it as Partial instead of tuning the rules to pass that one case, kept the confirm gate, and made flagging hedged values the next fix ([test table](revision.md#3-evaluation)).

**Finding 3: reviewers couldn't reach the product.** All three peer reviewers said the same thing: the submission had no repository or app link. *Decision:* put the live app link, repository link, and how-to-try steps at the top of the README. Because peer feedback said nothing about the product itself, I ran one substitute session with a biochemistry researcher at Notre Dame. They pasted text from their own scanned and Drive-stored notes, and the central task worked for them ([feedback response](revision.md#2-response-to-feedback)).

**What the evidence supports:** a review-first record card is understandable, it builds records from the researcher's own words, and it refuses to make up a record from empty or non-lab input. When two values clearly conflict, it will not choose for the user.

**What remains uncertain:**
- **AI accuracy.** No model is connected, so nothing here measures how often a real model would be right, or how much its output would vary between runs. The stand-in gave identical output across three runs; a live model will not.
- **Whether users actually check.** The check box proves a click, not a careful read. One positive session with one researcher is encouraging but thin evidence.

---

## 7. Limitations and next priorities

**Supported uses:** typed or pasted notes in English, and TXT/CSV exports, from labs whose equipment and units appear in the stand-in's word lists. Use synthetic or non-sensitive notes only.

**Known constraints:**
1. Extraction is rule-based, not AI. It misses vocabulary outside its lists (e.g. "laser") and cannot read handwriting or photos.
2. Hedged values are not flagged as uncertain (Challenge case).
3. An observation and a follow-up in the same sentence are both filled with that whole sentence.
4. Records last only for the browser session.
5. Tested with one outside user.

**Most valuable next step:** connect a live multimodal model behind the *same* review screen, keep the "never guess" rule in its instructions, check every returned value against the source text, and re-run the five checkpoint cases plus a three-run variation check. The smaller fix of flagging "?" and "maybe" next to an ID would come first, because it closes the Challenge failure in a day. After that: a session with two or three graduate researchers using de-identified notes, to see what the extraction misses and whether they actually read the evidence before confirming.
