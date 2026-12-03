# LabLens AI: Implementation and Ethics Write-Up

**Author:** Ategeka Musinguzi
**Course:** Generative AI + Algorithmic Systems (ESTM 60244), Final Project
**Date:** December 3, 2026

Related documents: [prd-final.md](prd-final.md) · [revision.md](revision.md) (checkpoint tests, feedback, risk response) · [ai-use-disclosure.md](ai-use-disclosure.md)

---

## Product judgment

I chose the problem of lab record continuity because it sits where my two backgrounds meet. I studied biology and did lab research, and I am now in ESTEEM looking at products from the market side. From the lab side, I know that the hard part of an experiment is often not running it but reconstructing it weeks later: which sample, which settings, whether an odd result came from the instrument or the person. The information usually exists, but it is spread across a notebook, a phone, and an instrument PC, and nothing connects it.

I gave AI a narrow role: drafting a structured record from notes the researcher already writes. I deliberately did not make it an assistant that interprets results or suggests next experiments. Turning messy text into fields is a task where AI is clearly better than rules or forms, and where a person can check every output against the source in seconds. Interpreting science is a task where a wrong answer is hard to spot and expensive to act on.

My priorities changed during the project. At the problem-framing stage, I thought of LabLens as an extraction tool, and I measured success by how much it could pull out of a note. Testing the first live version changed that. Any note a user typed came back as the same placeholder record, "Custom Sample / Ingested", and on screen it *looked* like a successful result. That is when I realized the product is really the review step, not the extraction. A record that looks official but is wrong is worse than no record, because it will be trusted. So I moved most of the checkpoint effort into showing where each value came from, refusing to fill in missing values, and blocking confirmation until conflicts are resolved.

## Building with AI

I used three AI tools. Gemini helped me outline the architecture during problem framing. Replit Agent helped port and publish the first Streamlit version. Claude drafted the rule-based extractor, the review-and-confirm changes to the app, the test script, and the first drafts of my documentation, and later restyled the interface.

AI helped most with speed and structure. I could go from "the custom path doesn't work" to a working extractor with test cases in one session. Without AI help, I would have spent that time learning regular expressions and Streamlit session state rather than thinking about the user.

It also created problems. The first live version, built with Replit Agent's help, looked finished: the two prepared sample notes produced complete records, while the custom-input path quietly returned a hardcoded template. AI-assisted code can run smoothly without doing what the product promises, and I only found the gap by testing the path a real user would take. A related problem: the revised `app.py` was drafted without access to my Replit source, so it had to be fitted into the existing structure (the `artifacts/lablens-streamlit/` folder and the `run.py` launcher) to keep the live link working. AI can write a correct file that still does not fit the system it belongs to.

My own judgment mattered at three points, and I can name a concrete case for each.

- **A suggestion I changed:** Gemini's architecture outline sent note images and instrument data to a multimodal AI endpoint and integrated with lab hardware. I narrowed it to a single-page prototype with no hardware integration, because hardware integration would have consumed the whole semester without testing whether researchers want the core record at all.
- **A suggestion I rejected:** Claude suggested adding before-and-after screenshot files to the repository. I left them out and kept the comparison as a written table in `revision.md`, backed by the raw test output, so the evidence is readable in the repository itself.
- **A result I refused to tidy up:** when the Challenge case ("LT-3? maybe LT-8") came back with LT-3 shown as certain, the easy fix was to adjust the rules until that one case passed. I reported it as **Partial** instead. A test tuned to pass teaches me nothing, and the failure points at the product's most important risk.

## Risks and trade-offs

**Risk 1: wrong or invented details in a record people trust.** The people affected are the researcher, their advisor, and anyone who later tries to reproduce the experiment, including a future student who inherits the project. An extractor could fill in a missing value, attach an observation to the wrong sample, or sound certain when the researcher was not. In a lab, a crack attributed to the wrong wafer or a wrong temperature can waste weeks or make a published result impossible to reproduce. The danger is greater because the output looks clean and official. Researchers are busy, and a neat record card invites a quick glance and a click.

This connects to Bender, Gebru and colleagues' argument in *On the Dangers of Stochastic Parrots* (course reading, Lecture 3; [ACM link](https://dl.acm.org/doi/10.1145/3442188.3445922)): language models produce fluent text without any grounding in what it means, and people tend to read meaning and authority into fluent text. A live model in LabLens would produce exactly that kind of output, a polished record that may or may not match what happened at the bench. My prototype does not have a language model yet, but the Challenge case already shows the same pattern at small scale: the summary presented "run on LT-3" in confident prose, while the researcher's own note expressed doubt.

**Risk 2: over-reliance that erodes the researcher's own judgment.** The second risk is less about any single wrong value and more about habit. If LabLens works well most of the time, users will stop reading the evidence and start clicking Confirm. The tool would then be making record-keeping decisions that the researcher believes they are making. Shaw and Nave's paper on "cognitive surrender" (*Thinking—Fast, Slow, and Artificial*, course reading, Lecture 12) describes this pattern: people hand reasoning over to AI and accept its output without the checking they would apply to their own work. In a lab, the person most affected is the junior researcher still learning what a good record looks like. If the tool always structures the notes, they may never learn which details matter.

There is also a privacy and ownership side to both risks. Lab notes can contain unpublished methods and data that belong to the lab, and sometimes to industry partners. Today the prototype reads everything in memory and stores nothing after the tab closes. A live version would send those notes to an outside model provider, which raises the questions from our ownership, data and privacy session (Lecture 10) about who can see, keep, or train on that data.

## Safeguards and limits

The safeguards already in the prototype all aim at Risk 1, and they partly address Risk 2:

- **Never guess.** A value not found in the notes is shown as "not found", and the summary says "[not given]". All placeholder values were removed.
- **Conflicts force a choice.** When the note names two values for one field, the field stays empty until the user picks one.
- **Evidence beside every value.** "Where this came from" shows the exact words each value was taken from, and the original notes can be shown side by side.
- **A gate before saving.** Confirm stays locked until there is a sample ID, every conflict is resolved, and the user ticks "I checked these values against my original notes." The saved record notes which fields the user changed.

The evidence is mixed, and I want to be honest about it. The Risk case passed: with two wafers and "not sure which one cracked", the app would not pick a wafer and would not save until a choice was made. The Challenge case failed in the most important way. When the doubt was written in words rather than as two clear values, the tool showed a single confident answer. The evidence snippet still showed "LT-3? maybe LT-8", but only to someone who opened it.

The biggest unresolved issue is that the check box proves a click, not a careful read. It is a speed bump, not a guarantee. It does nothing for Risk 2 if users learn to tick it without thinking. My one user session tells me the flow worked for one researcher. It does not tell me whether they read the evidence. Before a live model is connected, the next steps are to flag hedged values as uncertain, check every model output against the source text before it is shown, and watch two or three researchers use it to see whether they actually open the evidence. On privacy, the honest position is that a live version should not go to real labs until it has a clear data agreement with the model provider, or runs on a model the university controls.

## Entrepreneurial learning

The main thing I learned is that **an AI product is only as good as the evidence you have about it, and AI makes it very easy to produce things that look like evidence.** A demo that works on prepared samples, a summary that reads well, and a user who says "it worked well" all feel like progress. Only one of my findings came from testing the path a real user would take with real input. That one finding, the placeholder record, changed the whole direction of the project.

This applies directly to my ESTEEM capstone with Upparent, a family-trip planning startup. There I track my assumptions in an assumptions tracker and test them in customer interviews. The hardest discipline in that project has been the same one: separating what people *do* from what they *say*. "Sounds useful" is not evidence that a parent will come back to the product. My one LabLens user saying the flow "worked well" is the same kind of weak signal. LabLens taught me the product-side version of that lesson. The safeguards in the review screen are my way of designing for what users will actually do (skim and click) rather than what I hope they will do (read every field).

For a future venture, the lesson I would take is to decide early which claim the product rests on, and test that claim before building around it. For LabLens, that claim is not "AI can extract fields". It is "researchers will check an AI-drafted record before trusting it". I have not proven that yet, and it is the first thing I would test next.

---

### Sources

- Bender, E. M., Gebru, T., McMillan-Major, A., & Shmitchell, S. (2021). On the Dangers of Stochastic Parrots: Can Language Models Be Too Big? *Proceedings of FAccT '21.* https://dl.acm.org/doi/10.1145/3442188.3445922 (course reading, Lecture 3)
- Shaw, S., & Nave, G. *Thinking—Fast, Slow, and Artificial: How AI Is Reshaping Human Reasoning and the Rise of Cognitive Surrender.* Wharton. (course reading, Lecture 12)
- Course session: Ownership, Data, and Privacy (Lecture 10, Nov 5, 2026)
