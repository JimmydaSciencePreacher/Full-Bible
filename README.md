# Full Bible — 1611 King James Version

This repository is being prepared to hold a complete, word-for-word transcription of the **1611 King James Bible** selected by the repository owner.

## Governing rule

The Bible text must be copied from one explicitly identified controlling 1611 source. It must not be reconstructed from memory, paraphrased, modernized, silently corrected, or mixed with a later KJV edition.

**No Scripture transcription is authorized until the controlling source has been identified and recorded in [the source register](sources/SOURCE-REGISTER.md).** A file is not verified merely because it looks familiar or agrees with another later KJV text.

## Repository layout

- `bible/` — final Bible text, organized as one file per canonical book after source approval.
- `metadata/` — canonical book order and structural reference information.
- `sources/` — controlling-source identification and provenance.
- `verification/` — transcription and checking rules.
- `scripts/` — future validation utilities; scripts do not replace comparison with the controlling source.

## Intended workflow

1. Identify and record the exact 1611 source edition and digital witness to be transcribed.
2. Confirm the transcription conventions required by that witness (including spelling, capitalization, punctuation, and any original typographic forms the project intends to preserve).
3. Prepare the complete set of book files.
4. Transcribe the complete Bible from the controlling source—not from model memory or a different KJV edition.
5. Compare each file against the controlling source and record the verification status.
6. Publish the completed collection only with an accurate source and verification record.

## Status

This is the initial repository framework. **It does not yet contain Bible text and does not claim that any Scripture has been transcribed or verified.**

See:
- [Source register](sources/SOURCE-REGISTER.md)
- [Transcription standard](verification/TRANSCRIPTION-STANDARD.md)
- [Verification record](verification/VERIFICATION-RECORD.md)
- [Book list and file plan](metadata/BOOKS.md)
