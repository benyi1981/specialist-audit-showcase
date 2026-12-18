# Specialist Audit

**Local AI for reviewing clinical evidence**  
Python · SQL · PySide6 · SQLCipher · llama.cpp

A neurologist wants to know how often consultations with patients who have epilepsy include a discussion about driving. A letter might mention advice given last year, a plan to discuss driving next month, or a conversation that happened today. Only the last one answers the audit question.

I’m building Specialist Audit to help Australian specialists check questions like this on their own computers. The project currently includes a desktop review demo and a local AI evaluation tool. All examples are fictional.

## When an exact quote gives the wrong answer

In one follow-up letter, the model reported a dose increase from an earlier visit. The quotation was genuine. The current plan was to continue the existing dose.

I tested three ways to catch that error.

| Approach | What I learned |
| --- | --- |
| Match a generated quote against the letter | This catches invented or stitched-together text. A genuine quote can still refer to the wrong visit. |
| Ask the model for a sentence number | Python can retrieve the original wording and page. The model sometimes picks a follow-up appointment when the question asks about treatment. |
| Filter for doses in the current management section | A simple Python rule found one candidate in each of three development letters. The model selected two and declined to answer on the third. |

That last result changed the evaluation plan. I’ll compare the model with the simple rule on unseen patients, including letters with several doses or no dose at all. Three letters from two fictional patients are enough to expose a failure, but too few to estimate accuracy.

## What the desktop demo does

A reviewer sees the suggested sentence alongside alternatives from the same letter. They can check the page, choose better evidence or leave the case pending. The app keeps the original suggestion and the reviewer’s correction separately.

The demo uses three prepared cases and resets on exit. Two temporary SQLCipher databases separate identity details from clinical records. Automated tests check that the clinical key cannot open the identity database and that evidence from one letter cannot be saved against another.

## Earlier prototype walkthrough

![Illustrated walkthrough of a fictional consultation letter, a medication change and a follow-up blood test](walkthrough.gif)

This illustration shows how the earlier Letter Tracker prototype turned a letter into a follow-up task. The current desktop work focuses on checking the evidence behind each extracted fact.

## Next evaluation

The review collection contains 50 synthetic neurology letters covering 25 patients, each with an initial consultation and a follow-up. Human review is pending. I’ll keep both visits for each patient together when separating development and evaluation data.

The planned audit workflow uses SQL to identify eligible consultations, then reads each relevant letter locally. Clinical use requires further validation.

---

This public portfolio contains a project overview and an illustrated walkthrough. The application source code is private. All rights reserved.
