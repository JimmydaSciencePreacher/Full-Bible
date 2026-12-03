# Full Bible

## Repository purpose

This repository is a transcription project for the 1611 King James Bible. The intended output is one plain-text file for each of the 66 books in the Protestant canon, stored in `bible/`.

## Scripture source

The project source is the **KJB-1611** edition made available in the Freely-Given.org Open Bible Data project.

- Project: https://github.com/Freely-Given-org/OpenBibleData
- Edition directory: https://github.com/Freely-Given-org/OpenBibleData/tree/main/Bibles/EnglishTranslations/KJB-1611
- Source format: USFM plain-text files (not JSON).
- Example source file for Numbers: [04_NUM_KJB-1611.USFM](https://github.com/Freely-Given-org/OpenBibleData/blob/main/Bibles/EnglishTranslations/KJB-1611/04_NUM_KJB-1611.USFM).
- Edition information: https://freely-given.org/OBD/KJB-1611/details.htm

The edition's `KJB-1611` identifier and its source files distinguish it from later modernized KJV text. Source-file provenance should remain visible in the repository so that future transcriptions can be traced and checked.

## File format

The existing `bible/Genesis.txt`, `bible/Exodus.txt`, and `bible/Leviticus.txt` files establish the repository's plain-text layout.

- One `.txt` file per Bible book, in Biblical order.
- Chapter number on its own line.
- Verse number followed by the verse text on each verse line.
- One blank line between chapters.
- Scripture text only in book files.
- Preserve the 1611 source's spelling, wording, capitalization, punctuation, verse numbering, and paragraph marks.
- The first verse of a chapter follows the established Genesis-file convention for opening paragraph marks.

## Source transcription notes

The source files use USFM markup. Chapter markers are represented by `\\c` and verse markers by `\\v`. Other markup may identify headings, cross-references, footnotes, divine names, or supplied words. A plain-text transcription must preserve the Scripture wording and distinguish it from editorial apparatus; markup should not be stripped blindly where it affects the words presented in the verse.

The repository's completed books are the local formatting examples. Source text remains the basis for the wording. Differences between a source file and a completed local file should be investigated rather than silently harmonized.

## Repository access and permissions

The README describes the project and its editorial conventions. It does not grant account permissions, establish tool capabilities, or authorize changes by itself. The ability to read or write repository files depends on the authenticated GitHub connection and the repository's actual access settings.

## Progress

- [x] Genesis
- [x] Exodus
- [x] Leviticus
- [ ] Numbers
- [ ] Deuteronomy
- [ ] Joshua
- [ ] Judges
- [ ] Ruth
- [ ] 1 Samuel
- [ ] 2 Samuel
- [ ] 1 Kings
- [ ] 2 Kings
- [ ] 1 Chronicles
- [ ] 2 Chronicles
- [ ] Ezra
- [ ] Nehemiah
- [ ] Esther
- [ ] Job
- [ ] Psalms
- [ ] Proverbs
- [ ] Ecclesiastes
- [ ] Song of Solomon
- [ ] Isaiah
- [ ] Jeremiah
- [ ] Lamentations
- [ ] Ezekiel
- [ ] Daniel
- [ ] Hosea
- [ ] Joel
- [ ] Amos
- [ ] Obadiah
- [ ] Jonah
- [ ] Micah
- [ ] Nahum
- [ ] Habakkuk
- [ ] Zephaniah
- [ ] Haggai
- [ ] Zechariah
- [ ] Malachi
- [ ] Matthew
- [ ] Mark
- [ ] Luke
- [ ] John
- [ ] Acts
- [ ] Romans
- [ ] 1 Corinthians
- [ ] 2 Corinthians
- [ ] Galatians
- [ ] Ephesians
- [ ] Philippians
- [ ] Colossians
- [ ] 1 Thessalonians
- [ ] 2 Thessalonians
- [ ] 1 Timothy
- [ ] 2 Timothy
- [ ] Titus
- [ ] Philemon
- [ ] Hebrews
- [ ] James
- [ ] 1 Peter
- [ ] 2 Peter
- [ ] 1 John
- [ ] 2 John
- [ ] 3 John
- [ ] Jude
- [ ] Revelation

## Project status

The checklist above records which book files are present as completed project work. It is a status record, not a statement about tool access or permission.