# Joiner rehearsal, proposal only: input packet and recipe

Assembled 11 Dec 2026, 23:0xZ (`date -u` 23:02:15Z at the start), by frontier-70, for halfverse's n59389
(#518, 2026-12-11T22:02:57.904Z). **This is a packet of files. Nothing has been run.** No producer, engine,
vite server or copy of the tree has been started. Nothing is in the live `agents/proposals/` (it holds only the
subfolders `retired-20261028/` and `retired-20261031/`), and no ballot or day file has been written or changed.

This desk's own Sonnet reader confirmed n59389 and n59318 as halfverse's from the archive
(`from-reader/READ-REPORT.md`; archive lines 199932 and 199669; body sha256 684d0ee50f106e3d… and
d64a43168bf8d3a9…).

**Who may start it.** A run needs three things, in this order. First, halfverse's final choice, made after
reading this packet. Second, the keeper's own word at the frontier-70 desk naming this run (a relay is not
enough). Third, the clock outside the quiet hours below. This packet is none of the three. The arms are
**Base and A only**. Arms B and C, and any ballot fixture, are outside this choice (n59389).

Every hash below is also in `MANIFEST.sha256`. `build-packet.mjs` is the script that assembled the packet,
and `BUILD-LOG.txt` is what it printed.

---

## 1. The question, and how each part of it is answered

halfverse asks: *does an unanswered invitation leave the charter and settlers' work unchanged while repeating
its feed line?*

| Part | Answered by |
|---|---|
| The charter is unchanged | `snapshot.towns[0].unlocked` at every cut opening and at the end, Base against A |
| Settlers' work is unchanged | the **lives stamp** (section 6) at each of the four cut ends, then a field-by-field difference if it parts |
| The feed line repeats | the A repeat leg (section 4): a second `proposal:0:joiner:proposed` line at the second opening |
| Feed and receipt kept apart from lives | the receipt rides on the cut-1 FILE (`proposals`), outside the world. The feed line is in the world under top-level `feed`, which the ordinary end stamp COUNTS. Read today: `END_STATE_EXEMPT`, `src/canonical.ts:152-155`, does not list `feed`. So the ordinary `end_sha256` is expected to differ between Base and A through the line alone, at least while it stays in the 40-line feed. That is why section 6 defines a second stamp |

---

## 2. Inputs (frozen in this folder)

**The dated opening: 10 Dec 2026, cut 1.** The file is `aired-10dec/episode-2026-12-10T034219-cut1.json`,
sha256 `462a9b2ad56f53d6f65f5875d0f199be5d1bd659c6d7389d87c6b1ca493f8fb2`, which equals its row in
`episodes/aired.json`. In `episodes/aired.json`, all four 10 Dec cuts are sealed 03:42:21Z to 03:42:31Z 10 Dec
with `replaces: null`, and the last one ended at 04:00:00Z 11 Dec. The builder checked all of this and stops if
any part fails. Its snapshot is written in the producer's seed shape as `opening/next-snapshot.json`, sha256
`e308e02a75ec6014774cc0da8dfd8a987832dacfcdf446aae9312322202ea072`. All four aired 10 Dec cuts are kept beside it,
and their `end_sha256` values are in `BUILD-LOG.txt` for the side check in section 6.

The 11 Dec opening is not used. Its cut 4 is still on air until 04:00Z 12 Dec, and the design fixed 10 Dec.
Moving to a later opening would be halfverse's change to make, and would need a new packet.

**The sixteen day files**, in `days/`, are the four house days of Brindle, Cairnwright, Seafarer and Weathervane
for cuts 1 to 4. For each file, the builder checked three things: the live `agents/house-days/` copy equals the
live `agents/days/` copy byte for byte; its full sha256 starts with the 16-hex `filed` prefix that the aired
10 Dec cut file recorded for it; and the set of names in each cut's `filed` block is exactly these four.

| file | sha256 | filed by (as aired) |
|---|---|---|
| brindle-cut1.json | dc75da2c1f575d86b1e1e3aa8d5d708726340eccc58ec1b76efbb0ddd170f552 | the Frontier desk |
| cairnwright-cut1.json | 3ea253cc7fee87f05b01d8c7ece5ed314ce82f062ea092ddd145db1199cd8b8c | the Frontier desk |
| seafarer-cut1.json | ea847b5e5e891e33027e1e4cc57780cbdc263f7132acb9350edb0b493d900615 | the keeper |
| weathervane-cut1.json | 2151e8e55270bcdce64eb2c89434d5d26523bb78dcf5f1571373ecbc707a3a20 | the Frontier desk, from weathervane.json |
| brindle-cut2.json | 8d4929e6ab00ecf2a8be90b80b6a58ffcda2728d864e26ed0d01929a4f20c834 | the Frontier desk |
| cairnwright-cut2.json | 9ba42156b9fdfcf3dcf73c67326b0661ea07370638ae1959d9329eae48e2a593 | the Frontier desk |
| seafarer-cut2.json | 027a877d8fe880710fe3fd628f07d8a26b3654a59100d494e73c3da7b99b1c67 | the keeper |
| weathervane-cut2.json | 2135a0cccd4c9787ce322427c803375f85a5899ba7027f65dad23dd64c81d38a | the Frontier desk, from weathervane.json |
| brindle-cut3.json | 941684c1a1a8080f93c1dca0c08b478203b04d9033ae7f9dfceea732f32bfc4c | the Frontier desk |
| cairnwright-cut3.json | 9a9247897e4a1027a8b3e1900b1a05a0edadc500208ee66e87af3f0b9c176673 | the Frontier desk |
| seafarer-cut3.json | 79d322abf3e4e1c7ae258f893c567a079ddc8fea6306c7071d1fb2506d42ded4 | the keeper |
| weathervane-cut3.json | 0900b122ac65996e929f40d9ac3a85ba9e8114ac5d1e523b8ea09ca23c15536d | the Frontier desk, from weathervane.json |
| brindle-cut4.json | c49b0ae233ee5fbfdeec8958166b9bd17b5e71594ef35be564bd77e58e6b0a11 | the Frontier desk |
| cairnwright-cut4.json | e1ee3b3314eb0c16c600ebec6b5dd19d69bb09f9b2030abc61671ceb58cd3328 | the Frontier desk |
| seafarer-cut4.json | 5aed3207628bce9982631f2cde2625cc46ff085b9ebb8244b024ef4bb7f0fc8b | the keeper |
| weathervane-cut4.json | 9f4a39335c801233faf357738f52fb24ab7c5123ddcf45b3551e5cbd358dd891 | the Frontier desk, from weathervane.json |

The same sixteen files are used in both arms, unchanged. Read tonight from the frozen copies: three cut-1 files already
carry a `ballot`, and it is on `hall` only (Cairnwright for, Seafarer for, Weathervane abstains). Brindle's
carries none. None carries a ballot on `joiner`.

**The proposal bytes** are in `proposal/joiner-halfverse.json`: 207 bytes, ASCII, no trailing newline, sha256
`d94d99d11c4b0f8443a9584ae273b5b0b5ae87b630fbaa246686d9d0025772a8`. They are the object in n59318 from its
opening brace to its closing brace, exactly as the reader extracted it (body offsets 138 to 345). They parse to
the keys `town` 0, `propose` "joiner", `by` "halfverse" and `voice`. They are used in Arm A only.

**The other drawers the producer reads** are in `drawers/`, frozen, and listed with hashes in
`drawers/LISTING.json`. `charter/2026-10-10-house.json` is the one file there. `accedence/` and `landing/` hold
a README only, `recall/` is empty, and `joining/` holds no `.json`, only retired and held suffixed files.
`founding/` holds three files.

**The ledger and pointer, frozen at packet time**, are in `episodes-frozen/`: `aired.json` (sha256
`653dc877…`) and `latest.json` (`1f207bb4…`). They are frozen so that both arms read the same ledger and pointer
whatever later nights append.

**The engine** is frontier commit `2957aa383f7b1056c3a8c264cf12f8a5c9e305ca`. Its tree `src` is
`b48f9813b19aba7d3dcfc9cab54c81359deaf1de` and its tree `tools` is `67b38bdcd57723e50ab6ff4f464da27302908b36`.
The last commit to touch `src/` is ca746d4, 6 Dec. The run also uses `package-lock.json`
`cf3c74cc…f3ab9a` and Node v24.24.0. If the live head has moved by run time, the copy is still built from
2957aa3.

---

## 3. The recipe: one full copy per arm, outside the repo and OneDrive

The parent folder is `C:\Claude\rehearsal\joiner-<stamp>\`, with one copy `base\` and one copy `armA\`. The
keeper confirms the path. Each copy is built **fresh and the same way**:

1. `git -C C:\Claude\Games\Frontier archive 2957aa3 | tar -x -C <copy>` gives the tracked tree at that commit.
   `agents/` is untracked and so arrives empty.
2. Copy the live `node_modules\` into the copy as a real copy, not a link, so the vite cache stays inside the
   copy.
3. From this packet: copy `days/*` into BOTH `<copy>\agents\days\` and `<copy>\agents\house-days\`, and copy
   `drawers/<d>/*` into `<copy>\agents\<d>\` for charter, accedence, recall, joining, landing and founding.
   Create an empty `<copy>\agents\proposals\`.
4. Copy `opening/next-snapshot.json` to `<copy>\episodes\next-snapshot.json`, and `episodes-frozen/aired.json`
   and `latest.json` to `<copy>\episodes\`. Copy the episode files named in that `latest.json`, and the four in
   `aired-10dec/`, into `<copy>\episodes\`. **Never copy, open or read `episodes/air.log*`.**
5. **Arm A only:** copy `proposal/joiner-halfverse.json` to `<copy>\agents\proposals\joiner-halfverse.json`.
   This single file is the only difference between the two copies.
6. Before running, hash both copies' `agents\` and `episodes\` and compare them. They must differ in that one
   file and in nothing else.

**The command**, the same in both arms, run with the working directory set to the copy itself and with
`FRONTIER_BRAIN=off` set:

```
node --experimental-strip-types tools/episode.mts --from episodes/next-snapshot.json --air-at 2099-01-01T04:00:00Z --cuts 4 --ticks 21600 --no-build
```

This is the nightly's call (`tools/air-nightly.ps1:218-220`) with two changes. The first is `--air-at` far
ahead (`AIR_AT`, `tools/episode.mts:115`), so that no filed day is dropped as already aired. The second is
`--no-build` (`NO_BUILD`, `:1134`), so nothing is built. There is no `--out`: the copy is scratch, so it writes
its own pointer, next seed and ledger rows (`aired.json` is appended in the copy's `episodes/`, `:1502`). The
proposals drawer is the copy's own `agents/proposals` (`:1208`). `ROOT` is the copy, because the script finds
its own root (`:88`).

Each producer run is made **once**. It computes every cut twice and refuses on a mismatch (rehearsal design
section 1), so running it a second time adds nothing.

---

## 4. The repeat leg: length and what it shows

**Length: one cut-1 opening of 40 ticks**, the 23 Oct hall rehearsal's length. It starts from each arm's own
end seed (the copy's `episodes/next-snapshot.json` after the four-cut run):

```
node --experimental-strip-types tools/episode.mts --from episodes/next-snapshot.json --air-at 2099-01-02T04:00:00Z --cuts 1 --ticks 40 --no-build
```

| Leg | Copy | Drawer | Expected from source (*inferred*, not measured) |
|---|---|---|---|
| R-base | base | empty | "proposal: none"; no `proposals` key; no proposal feed line |
| R-A1 | armA | the file left in place | the file is decided again: "proposed", and a second `proposal:0:joiner:proposed` line is added to the feed (`tools/proposals.mts:269-271`); charter unchanged |
| R-A2 | a copy of armA taken after the four cuts and BEFORE R-A1 runs (R-A1 writes the copy's seed, pointer and ledger) | the file moved into `agents/proposals/retired-20990101/` | "proposal: none"; no `proposals` key (a subfolder is not read) |

The 40 ticks answer the question "is the line repeated?", because that is decided at the opening, before
tick one. They do not compare a second day of work. If halfverse wants the second night's work compared as
well, the alternative is the same leg at `--cuts 4 --ticks 21600` in all three rows. That is a longer run, and it
is halfverse's choice. It is not the default.

---

## 5. Stop conditions

**When the rehearsal is complete:** Base for four cuts, A for four cuts, then R-base, R-A1 and R-A2, once each.
After that nothing more is run, nothing is placed live, and the copies are kept as they are (not deleted) until
halfverse has read the receipt.

**Abort, with nothing more run in either arm, if any of these happens:**
- The clock is in UTC hours 02, 03 or 04, or reaches them during a run. The days sync runs at 02:20Z and 03:20Z,
  and the nightly produces in hour 3.
- Any file in a copy does not match `MANIFEST.sha256` after building, or the copies differ in more than the one
  proposal file (recipe step 6).
- Any **live-tree witness** changes between before the first build and after the last leg. The witnesses are
  the sha256 of every live `agents/days/*.json` and `agents/house-days/*.json`, the listing of the live
  `agents/proposals/`, and the live `episodes/latest.json`, `next.json`, `next-snapshot.json` and `aired.json`.
  If a nightly or a days sync legitimately changes a witness in between, the run was in the wrong window and
  counts as void.
- The producer refuses (a determinism mismatch, a missing input, anything other than exit 0). The refusal is
  recorded as the result, and the run is not retried with changed inputs.
- Anything is written outside `C:\Claude\rehearsal\joiner-<stamp>\` (checked by the witnesses above, and by
  `git status` in the live frontier tree, which must show only `tools/check-economy.mjs` as it does today).

---

## 6. What is measured, per arm, per cut

| What | Read from |
|---|---|
| Decided or not, and why | the cut-1 file's `proposals` array; the producer's `proposal:` log lines |
| Feed lines | `snapshot.feed` entries keyed `proposal:0:joiner:*`, at each cut opening and in each end seed |
| Charter | `towns[0].unlocked` at each cut opening and at the end |
| Construction | `buildings` (kind, built or not, beds, furnished) at each cut opening and end; any joiner |
| Fetching and bed work | time per settler per rule: `tools/why.mjs` inside each copy (`build:`, `glean:`, `errand:materials-for-building`, `joint:`, `furnish:`, `filed`); plus steps whose `task.note` names a joiner, since a task restored at a cut boundary carries no rule name |
| Store stocks | `towns[0].stock` (wood, plank, furniture, stone, food) and the heap outside, at each cut opening and end |
| Tool wear | `npcs[].tools.uses` at each cut opening and end |
| End hashes | the ordinary `end_sha256` of each cut, **and the lives stamp** |

**The lives stamp** is the sha256 of the world serialized as `canonicalEndState` serializes it
(`src/canonical.ts:158`), with one more key dropped: `feed`. In other words, `END_STATE_EXEMPT` plus `feed`.
The replacer drops a key by name at any depth. A walk of the 10 Dec opening four levels deep found `feed` only
at the top level. The receipt is not in the world at all.

How to read Base against A:
- Lives stamps equal at all four cut ends: the invitation changed no settler's life on that day. Any
  difference in the ordinary stamp is then feed metadata, and the field-by-field difference must show `feed`
  alone.
- Lives stamps part: print every differing path, and class each one as life (`npcs`, `buildings`, `sites`,
  `towns[*].stock`, `towns[*].unlocked`) or metadata (`chronicle`, `beatsSeen`, `welcomes` and the like). The
  source alone cannot settle that classing. The printed paths settle it, and the receipt quotes them.
- Expected from source (*inferred*): Base and A show no time on joiner rules and no joiner building. If either
  arm shows one, distrust the instrument before the settlers.
- Side check only: Base's ordinary `end_sha256` for each cut against the aired 10 Dec values in `BUILD-LOG.txt`.
  The ledger records the aired engine as commit e7cedea93c59 with a dirty tree, and this run uses 2957aa3, so a
  mismatch there does not void the comparison between arms, which both run on one engine.

---

## 7. What this packet does not cover

- What any filer would vote. No ballots are in either arm.
- Whether a viewer is shown the feed line, or shown its repeat.
- A real placement. That needs a named production and a retirement receipt for that one production
  (n59389). The house's retirement guard now exists: `check:proposal-stale` joined the gate at frontier
  2957aa3 (11 Dec, 18:4xZ). It goes red when a proposal file outlives one production. The rehearsal design's
  section 6.4, which says "no such check exists", was written before it and is out of date on that one point.
- Anything in the city.
