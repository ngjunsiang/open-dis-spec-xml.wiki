# Spec Authority and Verification

## Sources of truth

- **IEEE Std 1278.1-2012** (the DIS 7 PDF) — the sole authority on any
  wire discrepancy. This repo's responsibility is to align to it as
  faithfully as possible; consumers resolve discrepancies against `xml/`
  alone and never consult the PDFs unless a spec-repo issue says
  otherwise.
- **SISO-REF-010 v37** — the enumeration register; every
  `<sisoenum>`/`<sisobitfield>` carries `uid` + `size` via the join
  against the `ref010` submodule (validated by `validate.py`).
- **SISO-REF-056-2018** — style hygiene census only
  (`scripts/ref056_check.py`); its practices are transferable
  suggestions, not corrections.

No published errata exist for IEEE 1278.1-2012 (checked 2026-10-17: the
IEEE SA page lists none; the standard is Inactive-Reserved since 2023;
the P1278.1 revision project is active). A PDF-internal discrepancy is
therefore ruled on, not fixed away.

## Standing rulings

- **Literal `[UID 5]` stays literal** — Attribute Record Protocol
  Version cites [UID 5] where the register would suggest another uid;
  the PDF's text is reproduced as-is.
- **Field names take the PDF's spellings**, including its typos
  (`orginatingEntityID`), unless a name is mechanically derived.
- Every correction carries an IEEE §/Table citation, recorded in the
  wave's evidence doc and the `MANIFEST` stage note.

## Verification method (pdftotext workflow)

1. Extract with `pdftotext -layout`; locate the clause AND its table.
2. **Never trust a single extraction pass** — table parsers drop rows.
   The dropped-row lesson: Table 183's trailing 32-bit M count went
   missing once, producing a false 1056-vs-1088 "erratum" that cost a
   whole investigation. Re-derive every total from the rows and check
   it against the standard's own PDU-size formula.
3. Reconcile by **position walk**: walk the PDU's fields in wire order,
   accumulating bits, and require the walk to land on the stated total
   (mod alignment). A gate exists for every total that matters
   (`validate.py` 8a-8n).
4. Wire-shape corrections land with a size gate or a deep-consistency
   expectation — an unverified correction is not done.
