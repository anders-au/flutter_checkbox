# CLAUDE.md

## Working discipline — thegraph

Substantive changes (bug fix / feature / behavior change) follow the
**`thegraph`** skill — run `/thegraph` at the start. What it reads here:
`docs/agents/thegraph.md` (the outside sources this is built against), the
territory map at [`docs/map/README.md`](docs/map/README.md), and the decision
records in `docs/adr/`. Read the map before designing a change (`read-it`), and
bring the notes it touched up to date once it lands (`sweep`).
A map note that cites `docs/agents/lessons.md` points at the incident behind its
rule; read that entry when you are about to change the rule.

## Identity & invariants (the boundary)

`flutter_checkbox` is two customizable checkbox widgets — **`FlutterCheckbox`**
and **`FlutterCheckboxTile`** — with tristate, a tile layout, a hover ring,
keyboard navigation, and animation, drawn with a `CustomPainter` for crisp
rendering at any size.

- **Controlled — the caller owns the state.** `value` (`bool?`; `null` =
  indeterminate, requires `tristate`) and `onChanged` belong to the caller. The
  widget **never stores** the value: it computes the next value in the cycle
  (`false → true → null → false`) and calls `onChanged`; the caller re-passes it.
- **`onChanged: null` = non-interactive** — no hover ring, no focus, no tap. The
  ring is *skipped entirely* so it consumes no layout. `FlutterCheckboxTile`
  passes `null` so the **tile is the single interaction surface** — do not
  double-wire tap.
- **The widget owns everything visual + interaction plumbing:** the painter, the
  fill + checkmark↔dash morph animation, the hover ring, focus/keyboard
  (`space`/`enter` → `ActivateIntent`), `Semantics` (`checked`/`mixed`/`enabled`),
  style resolution against `Theme`, and the tristate cycle.
- **`scale` applies to the *rendered* size** so the hit area matches the visual —
  never scale one without the other.

There is **no CI**; these local gates are the only ones:

```
flutter analyze                                   # also reaches example/lib
dart format --output=none --set-exit-if-changed .
flutter test                                      # test/ only
flutter pub publish --dry-run                     # 0 warnings, on a clean tree
python3 scripts/check_map.py --selftest && python3 scripts/check_map.py
```

## Comments

A comment is one of: a license header; behaviour forced by an outside dependency, platform, vendor or protocol we cannot reshape (Rust's `SAFETY:` on `unsafe` is one); a tool directive; a doc comment on a public API; an issue or RFC link for a constraint the code cannot express. Nothing else: a surprise in our own code is fixed, not explained. A measured value, an outside constraint and the reason behind a design judgement go to the territory note under `docs/map/`. Where none seems to hold it, search the folder and the code symbol first; only then start a new note, named for what the system does there, not for the file. A workaround's reason goes nowhere: the workaround is fixed. History goes to the commit message. Comments written before this rule may still carry what the map keeps: never delete one whose content the map does not yet hold — move it there first.

The refactoring standard is `docs/agents/refactoring.md`; `check-it`'s refactoring reviewer reads it.

## Changes and releases

- Work branch → PR → squash merge into `main`. Run the gates before opening the
  PR, and link the issue in its body.
- A merge that changes behaviour adds its `CHANGELOG.md` entry under the open
  next-version section, opening one if there is none.
- Releases are batched and the call is the maintainer's. An agent may propose
  one. Before a release, run `pub-ready`.
- Before raising the SDK floor or calling a newer framework API, proposing a
  release, or checking a change against a consumer app, read
  `docs/map/territory/publishing.md`. Nothing gates the SDK floor.

## Agent skills

### Issue tracker

Issues and specs live as GitHub issues (`gh` CLI). See `docs/agents/issue-tracker.md`.

### Triage labels

Five canonical triage roles, label strings equal to their names. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context — one `GLOSSARY.md` + `docs/adr/` at the repo root. See `docs/agents/domain.md`.
