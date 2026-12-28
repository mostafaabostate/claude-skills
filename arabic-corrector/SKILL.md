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

### The tools, in the order to use them

| Tool | License | Allowed use | Good at | Weak at |
| --- | --- | --- | --- | --- |
| CAMeL Tools (camel-tools) | MIT; MSA data GPL v2 | Commercial and research | Wrong word shapes and hamza, very few false alarms | Case endings: catches none |
| CATT (catt-tashkeel) | Apache 2.0 | Commercial and research | Case endings, word shapes, adding tashkeel to plain text | Some false alarms |
| LanguageTool | LGPL | Commercial and research | Spelling and some grammar in text without tashkeel | Tashkeel and case endings |
| Farasa (farasapy) | Research use only | Research only, never commercial | Case endings, splitting words, finding names | Many false alarms; removes existing tashkeel |

Small test on planted mistakes (December 2026): case endings, CATT 10 of 12, Farasa 11, CAMeL 0, LanguageTool 0. Word shape and hamza, CAMeL 8 of 8, CATT 7, Farasa 6, LanguageTool 1.

- For commercial text use CAMeL, then CATT, then LanguageTool. Never Farasa.
- Treat every flag as a word to look at, not as a mistake.
- All of them miss plenty of grammar. Always review the i'rab yourself, word by word; that review decides.
- If a tool isn't installed or fails, say so in one line and continue with the others. In the report, say which tools were used.

## How to deliver

1. **The corrected text** in full, ready to copy (in a code block for scripts).
2. **A short list of changes**, grouped by type (spelling, grammar, tashkeel, punctuation, style), each as: the original → the fix, and the reason in a few words (e.g. «مفعول به منصوب»).
3. **Doubtful points** separately: words where two readings are valid or you aren't sure, so the user decides.
4. If the text was long, end with a one-line count: how many fixes of each type.

Write explanations in the user's language, short and clear. Keep the corrected text itself in Fusha.
