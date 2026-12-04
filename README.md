# Full Bible

## Repository purpose

This repository contains a faithful transcription of the 66 books of the Protestant canon in one consistent edition of the King James Bible.

## Master text and edition

Use only the **King James Version, standardized 1769 text (Oxford edition associated with Benjamin Blayney)** for every book. Do not mix this text with the 1611 first-edition spelling or with the New King James Version (NKJV).

The edition authority is the eBible.org **King James (Authorized) Version, eng-kjv2006**, identified as the standardized 1769 KJV. For plain-text verse-by-verse transcription, use the complete 1769 KJV text file in the public GitHub repository below as the working text source, and keep the eBible edition record as the edition reference. Do not switch source editions midway through the project.

- Working plain-text source: https://github.com/pstephens/kingjames.bible/blob/main/kjv-src/kjv-1769.txt
- Working source repository: https://github.com/pstephens/kingjames.bible

The working text is formatted one verse per line with book headers and chapter:verse references. It does not supply paragraph pilcrows; therefore do not add pilcrows to transcriptions from this file. The text file is a plain-text source copy, not the eBible USFM archive.

- Edition information: https://www.ebible.org/find/show.php?id=eng-kjv2006
- Direct USFM source archive: https://ebible.org/Scriptures/eng-kjv2006_usfm.zip
- Source description and 1769 edition notes: https://freely-given.org/OBD/KJB-1769/details.htm
- CrossWire's description of its 1769 Oxford reference text: https://wiki.crosswire.org/CrossWire_KJV

The eBible source describes the text as the standardized 1769 edition, protocanon only, with Strong's numbers added. The Strong's numbers and USFM control markup are source apparatus, not Bible wording; do not include them in the plain-text book files. Preserve all actual Scripture words, including words traditionally printed in italics.

The 1769 KJV retains traditional KJV vocabulary and grammar (such as "thee," "thou," and "ye"). "Modern spelling" means the standardized later spelling, not contemporary paraphrasing or NKJV wording.

## Transcription rules

- One plain-text `.txt` file per book, in Biblical order, under `bible/`.
- Use the same 1769 KJV source edition for all 66 books.
- Preserve the source's wording, spelling, capitalization, punctuation, verse numbering, and paragraph structure.
- Do not paraphrase, summarize, modernize the grammar, silently correct, or harmonize the text.
- Do not import wording or spelling from the 1611 edition or the NKJV.
- Chapter number on its own line.
- Verse number followed by the verse text on each verse line.
- One blank line between chapters.
- Use the pilcrow (`¶`) only where the selected source marks a paragraph beginning. Do not add it by guesswork.
- Book files contain Scripture text only. Do not include headings, commentary, cross-references, footnotes, Strong's numbers, or other editorial apparatus unless they are part of the Scripture text itself.
- Treat source markup carefully. Remove markup only after confirming it is not part of the verse wording or paragraph structure.
- A book is marked complete only after its entire text has been transcribed and checked against the same master source.

## Progress

**File-presence checklist:** A checked box means that the matching `.txt` file is present in `bible/`. It records repository contents only. It does **not** mean that the book has been compared completely against the designated 1769 KJV source.

**Source verification:** This is a separate, per-book task performed as work proceeds. A book should be described as source-verified only after its entire transcription has been compared against the designated 1769 KJV source. Do not infer source verification from a checked file-presence box.

### Old Testament

- [x] Leviticus
- [x] Numbers
- [x] Deuteronomy
- [x] Joshua
- [x] Judges
- [x] Ruth
- [x] 1 Samuel
- [x] 2 Samuel
- [x] 1 Kings
- [x] 2 Kings
- [x] 1 Chronicles
- [x] 2 Chronicles
- [x] Ezra
- [x] Nehemiah
- [x] Esther
- [x] Job
- [x] Psalms
- [x] Proverbs
- [x] Ecclesiastes
- [x] Song of Solomon
- [x] Isaiah
- [x] Jeremiah
- [x] Lamentations
- [x] Ezekiel
- [x] Daniel
- [x] Hosea
- [x] Joel
- [x] Amos
- [x] Obadiah
- [x] Jonah
- [x] Micah
- [x] Nahum
- [x] Habakkuk
- [x] Zephaniah
- [x] Haggai
- [x] Zechariah
- [x] Malachi

### New Testament

- [x] Matthew
- [x] Mark
- [x] Luke
- [x] John
- [x] Acts
- [x] Romans
- [x] 1 Corinthians
- [x] 2 Corinthians
- [x] Galatians
- [x] Ephesians
- [x] Philippians
- [x] Colossians
- [x] 1 Thessalonians
- [x] 2 Thessalonians
- [x] 1 Timothy
- [x] 2 Timothy
- [x] Titus
- [x] Philemon
- [x] Hebrews
- [x] James
- [x] 1 Peter
- [x] 2 Peter
- [x] 1 John
- [x] 2 John
- [x] 3 John
- [x] Jude
- [x] Revelation

### Source verification

A checked box means the entire book file has been compared with the designated 1769 KJV working source using the required chapter/verse layout. Line endings are normalized and trailing spaces or tabs at the ends of lines are ignored; all Bible wording, spelling, capitalization, punctuation, verse numbering, chapter layout, and other characters must match exactly. Repository transcription files should not contain trailing spaces at line ends. File presence alone does not count as source verification.

- [x] Genesis
- [x] Exodus
- [x] Leviticus
- [x] Numbers
- [x] Deuteronomy
- [x] Daniel
- [x] Hosea
- [x] Joel
- [x] Amos
- [x] Obadiah
- [x] Jonah
- [x] Micah
- [x] Nahum
- [x] Habakkuk
- [x] Zephaniah
- [x] Haggai
- [x] Zechariah
- [x] Malachi
- [x] Ezra
- [x] Nehemiah
- [x] Esther
- [x] Job
- [x] Psalms
- [x] Proverbs
- [x] Ecclesiastes
- [x] Song of Solomon
- [x] Isaiah
- [x] Jeremiah
- [x] Lamentations
- [x] Ezekiel
- [x] Joshua
- [x] Judges
- [x] Ruth
- [x] 1 Samuel
- [x] 2 Samuel
- [x] 1 Kings
- [x] 2 Kings
- [x] 1 Chronicles
- [x] 2 Chronicles
- [x] Matthew
- [x] Mark
- [x] Luke
- [x] John
- [x] Acts
- [x] Romans
- [x] 1 Corinthians
- [x] 2 Corinthians
- [x] Galatians
- [x] Ephesians
- [x] Philippians
- [x] Colossians
- [x] 1 Thessalonians
- [x] 2 Thessalonians
- [x] 1 Timothy
- [x] 2 Timothy
- [x] Titus
- [x] Philemon
- [x] Hebrews
- [x] James
- [x] 1 Peter
- [x] 2 Peter
- [x] 1 John
- [x] 2 John
- [x] 3 John
- [x] Jude
- [x] Revelation
