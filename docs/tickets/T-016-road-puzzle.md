# T-016 — Road puzzle ("Cari Teman / Find a Friend") as the second game

**Goal:** Port the legacy road puzzle into the new architecture as a second game module, proving that adding a game doesn't touch the shelf.
**Depends on:** T-009
**Source of truth for behaviour:** `index.html` functions `buildPuzzle`, `roadRoute`, `newPuzzle`, `armHint`, `drawRoad`, `turnTile`, `win` and the `ROAD_LEVELS` constant; design notes in README ("1 tile to turn growing slowly over 8 levels, no timer, no fail state").

## Scope
1. `src/games/road-puzzle/rules/`: pure puzzle generation and route checking, seeded RNG, 8 levels as data, tile rotation state, win detection, idle hint after ~9 s (hint timing is a rule with an injectable clock).
2. `RoadPuzzleScene`: tiles rendered with art (placeholder flagged), the girl avatar (`AlinaAvatar` with selected outfit if T-015 is merged, else placeholder) walks the route on win and meets a random animal friend from the Animals pack (art and `sfx` reused from the pack).
3. Home gets a third card (cover from a `road-puzzle` game manifest entry; data-driven list of games on Home: `src/games/registry.ts`).
4. Progress (level, wins) in SaveStore; correct tiles lock in levels 1–5 like the legacy game.
5. Spoken prompts via phrase clips (`roadGo`, `roadHint`, `roadWin` equivalents); both languages; placeholders flagged.

## Out of scope
New levels beyond the legacy 8, new art style decisions, parent features.

## Acceptance criteria
1. Rules: 100% line+branch coverage; property tests over ≥ 500 seeds × 8 levels prove every generated puzzle is solvable and the initial state is **not** already solved; a level's required turns equals its design value.
2. e2e solves levels 1–3 by tapping tiles per the solver, asserting win state and SaveStore; chaos-monkey 30 s no errors.
3. Idle hint appears after the configured delay using the injectable clock (unit test) and in e2e with the clock fast-forwarded.
4. Adding the game required changes only in `games/road-puzzle`, `games/registry.ts`, Home's data-driven list and pack/phrase data — PR shows the file list proving no change to `audio/`, `storage/` internals, or `content/` schema (or justifies each change).
5. 4-size screenshots: level 1, level 8, win moment.

## Prompt for Codex
```
Do ticket T-016 (docs/tickets/T-016-road-puzzle.md) following AGENTS.md: port the legacy road puzzle from index.html into src/games/road-puzzle with pure rules (seeded, solvable-by-construction, property tests), a scene, and a data-driven games registry on Home. Show the diff file list proving no shared-service changes unless justified.
```
