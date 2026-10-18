# Release Process

## The ritual

1. Wave work lands on a branch → PR → **merge commit** (no rebase/squash;
   the merge is the record).
2. Corrections carry an evidence doc in `docs/` (before/after + PDF
   quotes) — see [[Spec Authority and Verification]].
3. `MANIFEST` gains a **stage note**: date, version, PR, branch, what
   changed, evidence pointer, gate status, downstream effect.
4. Release commit subject: `Release vX.Y.Z: summary` (docs-only waves may
   land without a tag).
5. **Annotated tag** `vX.Y.Z`, pushed with main.
6. Merged wave branches are deleted.
7. Downstream (open-dis-python) repins the submodule at its own pace; a
   spec wave may proceed during a downstream alignment round because
   that round only consumes tagged versions at or below its pin. The
   exception is **enum-uid rebinding** class changes — those want
   lockstep, because uids flow into the annotations the downstream
   harness validates.

## Version scheme

- **minor** (v0.12.x → v0.13.0): wire changes — shapes, enum bindings,
  vocabulary semantics.
- **patch**: comments, scripts, docs, CI — nothing the parser or a
  generator consumes.
- **rc**: candidate milestones (`v1.0rc1`, 2026-10-18) awaiting consumer
  confirmation; the final (`v1.0`) tags only after downstream confirms.

## Quality bar

Gates green in **both invocations**, locally before every tag:

```sh
python3 scripts/validate.py
python3 scripts/check_consistency.py
# pinned-upstream (gate E) invocation — note: the FILES directory,
# because the gate lists *.xml directly:
git clone https://github.com/open-dis/opendis7-source-generator upstream
git -C upstream checkout 7d2716136292dee9a16257b5d5f606ac02fc3b9e
SPEC_UPSTREAM_DIR=$PWD/upstream/xml/dis_7_2012 python3 scripts/check_consistency.py
```

CI (`.github/workflows/gates.yml`) reproduces both invocations plus
`ref056_check.py` on every push/PR. Gate E's `EXPECTED` table must gain
every structural delta a wave introduces — the v0.12.8/v0.12.9 waves
skipped the pinned invocation and their unrecorded `-class` surfaced
only at v1.0rc1 prep. Run both invocations; the default one alone is
not the bar.

## Tag vs GitHub Release

This repo is consumed as a **pinned submodule** (the gitlink records the
SHA), so plain annotated tags are mechanically sufficient and are the
release record; `MANIFEST` is the changelog. No GitHub Release objects
are maintained for routine versions. A Release object may be minted for
milestones (`v1.0`) for the notifications and the notes page — nothing
consumes it mechanically.

## Evidence docs

`docs/*-evidence.md` files are retained. Any future removal is one
collective decision, not piecemeal deletion.
