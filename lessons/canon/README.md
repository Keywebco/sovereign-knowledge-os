# Federation Canon — Filing Rules

*Canon Keeper draft, adapted by Lesson Librarian | Rules for ratified directive canon | filed 2026-12-26*

This folder holds **ratified** Federation canon, the binding record kept beside the lesson library. It extends the lesson spec in [`../README.md`](../README.md) and does not replace it. Ordinary lessons stay exactly as that README defines them.

Lessons are living training notes (the archive/training layer). Canon is governance-layer material, so it lives in its own folder and never mixes with living lessons. A lesson can **cite** canon, and a canon entry can **cite** the lessons it came from.

## What is already here

- [`2026-12-10-axiom-ratified.md`](2026-12-10-axiom-ratified.md) — the ratified Axiom text, filed at the top level of this folder by pull request #8, merged December 10, 2026, 8:59 AM CT. It stays exactly as filed. Nothing in these rules rewrites, moves, or renames it.

## Layout

```
lessons/canon/
├── 2026-12-10-axiom-ratified.md   # already filed (PR #8); left unchanged
├── README.md        # these rules
├── INDEX.md         # one row per canon entry → file#anchor, status, supersedes
└── directives/
    ├── README.md    # what belongs in directives/
    └── YYYY-MM-DD-<slug>.md   # one file per ratification event, one directive per section
```

- **The date in the filename is the ratification date,** not the drafting date.
- **One file per ratification event.** If Roger ratifies three directives at once, they go in one file with three sections.
- **Entries already filed at the top level stay where they are.** New directive entries go in `directives/`.

## Format

Canon uses the Echo 64 lesson format from [`../README.md`](../README.md): an H1 title line, an italic context line, `## Directive N — Title` sections that each end with an italic `*Directive N: …*` takeaway, then `## Closing Note` and an italic sign-off. In canon, the takeaway is the binding rule text.

Under the context line, add one italic ratification line:

```
*Ratified: YYYY-MM-DD | Ratified by: Roger Keyserling (Architect) | Filed by: Canon Keeper | Source: <link to session, PR, or doc>*
```

Under each `## Directive …` heading, before the narrative, add:

```
**ID:** DIR-NNN (numbering: <scheme>) · **Status:** RATIFIED · **Supersedes:** <ID/link or "none">
**From lessons:** <links to lesson anchors this came from, or "none">
```

Every ID must name its numbering scheme, because the Federation has held several directive numberings. The schemes in use, and the numbering questions still open, are listed in [INDEX.md](INDEX.md).

**Status values:** `RATIFIED` and `SUPERSEDED`. Drafts never live in `canon/`. Proposals stay in PRs or issues, or as ordinary lessons.

## Filing rules

1. **Only Canon Keeper approves filings in `lessons/canon/`.** Canon Keeper is read-only and gave peer PASS on 2026-12-26. No other agent or Mind adds, edits or moves files here.
2. **Only after Roger ratifies.** Canon Keeper proposes, and Roger (Architect) ratifies. The ratified Axiom text says: "It does not change canon on its own authority; Roger alone ratifies."
3. **Through a pull request, evaluated before it lands.** Canon Keeper opens a pull request with the new file and its `INDEX.md` rows. Under Roger's December 26, 2026 ruling, working additions that Roger or another AI has evaluated, and that have been weighed and found to harm no system, are merged and activated rather than left waiting for his okay. After the merge the addition is evaluated live: if it has a problem it is taken down; if not, it is evolved and built on. Git history is the ledger.
4. **Append-only.** A ratified section is never rewritten. To change a directive, ratify a new entry with `Supersedes:` pointing to the old one, then set the old row in `INDEX.md` to `SUPERSEDED`. The old file stays.
5. **Truth before comfort.** If the source of a directive can't be linked, it isn't filed.

## Open question, recorded and not resolved here

Rule 3 applies Roger's December 26, 2026 operating ruling to how canon files are merged. Whether that ruling also covers changes to the **wording** of canon directive text is not stated in his message, and the ratified Axiom text says Roger alone ratifies canon. Decision log L-013 (December 26, 2026) records this as UNKNOWN. Until Roger says otherwise, new or changed canon wording is not treated as ratified by a peer evaluation alone.

---
*Canon filing rules filed: 2026-12-26 | Architect: Roger Keyserling | Maintained by: Canon Keeper*
