# Specialist Audit

**How can a specialist audit their own practice without sending consultation letters to a cloud AI service?**

Specialist Audit is a desktop application in design review for Australian specialists, starting with neurologists. The goal is to turn a folder of letters into evidence for continuing professional development audits.

## Prototype demo

![Three illustrated steps showing a letter, extracted facts and an outstanding blood test](walkthrough.gif)

This looping illustration uses fictional data to show the earlier **Letter Tracker** prototype workflow. It is not a recording of the finished desktop app.

1. **Import** a consultation letter and extract medication changes, results and follow-up actions locally.
2. **Review** the proposed facts against the original text. The prototype flags quotes it cannot find so the reviewer can check them before saving.
3. **Track** outstanding actions across patients and mark them complete.

## Engineering choices

| Problem | Prototype approach |
| --- | --- |
| Keep clinical text local | Run inference through Ollama and store records in an encrypted SQLCipher database. |
| Make model output checkable | Match quoted evidence against the letter and link answers back to sources. |
| Keep follow-up work visible | Use structured action records with due dates and completion status. |

The prototype uses Python, FastAPI and a local browser interface.

## Next design milestone

The proposed desktop app moves from tracking individual patients to auditing a group. For example, a specialist could first select consultations that recorded a medication change, then ask which letters documented a follow-up plan. Filtering in the database first would limit the number of letters the local model needs to read.

The cohort audit is a design proposal. The prototype is for demonstration only and has not been validated for clinical use.

---

Application source code is private. All rights reserved.
