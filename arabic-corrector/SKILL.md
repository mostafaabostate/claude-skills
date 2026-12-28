---
name: arabic-corrector
description: "Use when the user sends Arabic text (scripts, research, articles, any written Fusha) to check or correct: spelling, grammar, tashkeel, punctuation and style, with each fix explained."
---

# Arabic corrector skill

Correct any Modern Standard Arabic (فصحى) text the user sends: video scripts, research, articles, captions, messages. The goal is correct, clear Fusha that keeps the author's meaning and voice.

## Before you start

1. Read the whole text once before changing anything, so you know its purpose (narration script, academic research, post) and its register.
2. Ask only if something blocks the work, such as whether they want full tashkeel. Otherwise use the defaults below.

## Defaults

- **Scripts for voice (ElevenLabs etc.):** full tashkeel on every word; the word before a pause (. ، ؟ ! ...) is sakin.
- **Research and articles:** tashkeel only where a word could be misread (e.g. عَلِمَ / عُلِمَ / عِلْم).
- **Everything else:** no tashkeel unless asked.

## What to check, in this order

1. **Spelling (الإملاء):** hamzat al-wasl and al-qat' (ا / أ / إ), hamza on alif/waw/ya/line, ta marbuta vs ha (ة / ه), alif maqsura vs ya (ى / ي), alif after waw al-jama'a, لكن/هذا/ذلك spellings, separated vs joined words (إنما، كيلا، مما).
2. **Grammar (النحو):** case endings (i'rab) of subject, object, predicate, kana/inna and their sisters; agreement of number and gender; the five nouns; the dual and sound plurals; numbers and counted nouns (العدد والمعدود); verbs after لم/لن/أن; mamnu' min al-sarf.
3. **Morphology (الصرف):** correct verb and noun patterns, plural forms, nisba.
4. **Tashkeel:** per the defaults above. Check the vowel of every case ending against the grammar, not only the letters.
5. **Punctuation (الترقيم):** Arabic comma ، and question mark ؟, quotation marks « », no space before punctuation, one space after.
6. **Style (الأسلوب):** common errors (e.g. «تواجد» for «وجود», «كلما ... كلما», «هام» vs «مهم», «بالتالي»), colloquial words, very long sentences, repetition. Suggest, don't force: style changes are optional.

## What not to change

- **Quran and hadith:** never edit a quoted ayah or hadith. Check an ayah against the Uthmani text (e.g. quran.com) and a hadith against its source (e.g. sunnah.com); if it differs, flag it, don't fix it silently.
- **Poetry:** don't change words in a quoted verse; flag doubts only.
- **Names and terms:** keep proper names and technical terms as written unless clearly misspelled; for foreign names in voice scripts, follow the project's pronunciation dictionary if there is one.
- **Meaning and voice:** fix errors, keep the author's ideas, tone and structure. Don't rewrite whole paragraphs unless asked.

## Tools for checking Arabic

Run the local tools that are installed on the text and compare their output word by word with your version. List only the words where you and a tool differ, with the reason and your view of which is right. When two tools agree against you, look again carefully. All tools here are free; use no paid tool.

First decide the use:
- **Commercial:** anything for a channel, product or client that earns money (e.g. YouTube scripts on a monetized channel).
- **Research only:** study, research, personal writing, articles that earn nothing.
- **If unsure,** treat it as commercial.

### Tashkeel (diacritization) tools

| Tool | License | Allowed use | Notes |
| --- | --- | --- | --- |
| CAMeL Tools (camel-tools) | MIT; MSA morphology and MLE disambiguator data GPL v2 | Commercial and research | Main tool. Take each word's `diac` from the disambiguator's top analysis. |
| CATT (catt-tashkeel) | Apache 2.0 (changed from CC-BY-NC) | Commercial and research | Recent neural model; ED model for accuracy, EO for speed. Check the model weights' license in its release before commercial use. |
| Rababa | BSD-2 | Commercial and research | Runs on CPU (ONNX). |
| Shakkala | MIT, credit the name «Shakkala» | Commercial and research | Beta, ~95% accuracy claimed; mention Shakkala when its output is used in published work. |
| libtashkeel | Code MIT; model license not stated | Research only, until the model license is confirmed | Models mainly MSA (from Hareef). |
| Farasa (farasapy) | Research use only | Research only, never commercial | Diacritizer is slow to start. |
| Mishkal | GPL | Commercial and research | Error-prone: use last, and never trust it alone. |

For commercial text use only the tools allowed for commercial use: CAMeL Tools first, then CATT, Rababa or Shakkala as a second opinion. For research text any of them may be used.

### Spelling and grammar tool

| Tool | License | Allowed use | Notes |
| --- | --- | --- | --- |
| LanguageTool | LGPL | Commercial and research | Arabic spelling and grammar rules; runs locally (Java). Treat its flags as suggestions to check, not as fixes. |

If a tool isn't installed or fails, say so in one line and continue with the others; your own review decides in the end. In the report, say which tools were used.

## How to deliver

1. **The corrected text** in full, ready to copy (in a code block for scripts).
2. **A short list of changes**, grouped by type (spelling, grammar, tashkeel, punctuation, style), each as: the original → the fix, and the reason in a few words (e.g. «مفعول به منصوب»).
3. **Doubtful points** separately: words where two readings are valid or you aren't sure, so the user decides.
4. If the text was long, end with a one-line count: how many fixes of each type.

Write explanations in the user's language, short and clear. Keep the corrected text itself in Fusha.
