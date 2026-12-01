# omalocker

OmaLocker: each person's school life as Markdown in `~/Locker`, viewed in Obsidian. Part of
the school dev platform initiative (see `~/.claude/CLAUDE.md`). Siblings: `../omamastery`
(`~/Classes`), `../pacos`, `../pacterminus`, `../omacanvas`. **Not** connected to
`../formation-pathways`: OmaLocker has its own viewer app (seno, 2026-11-10).

- Obsidian is the app; this repo is the format (`docs/format.md`), `template/`, and a small
  `omalocker` CLI (`bin/omalocker`, Python stdlib, single file). No GUI until files prove insufficient.
- Imports write only inside their own `<!-- omalocker:<source> -->` block and the properties
  they own (`docs/format.md`).
- Fictional data only in this repo, fixtures and tests. Real lockers stay on their machine.
- Same agent rules as `~/Classes/AGENTS.md`: never open `roster.toml`, `mastery.csv`, or
  notes about real students. (Code may: `mastery` and `send-levels` read them; names stay in
  memory.)

- **Each person's device is the source of truth** (seno, 2026-11-10). Only views (filtered on
  the device, per audience) and the existing grades pipe leave it. See `docs/plan.md`.
- Mastery graph is built from structured files, no AI. Graphify only on curriculum files.

## Status
- 2026-11-09: repo created; plan, format v0 draft, template vault. No code.
- 2026-11-10: plan revised: device = truth, per-audience views (FP as viewer host,
  proposed), mastery graph, Obsidian kept.
- 2026-11-10: seno decided backup, parent access, custody, graduation; viewer is OmaLocker's
  own app, fully separate from FP.
- 2026-11-10: Phase 0 sample Locker (`fixtures/sample-locker`); format decisions in
  `docs/phase0.md` (joint type, milestones one note each, `share` always a list).
- 2026-11-10: Phase 1 CLI `bin/omalocker` (stdlib): `init [--role] [--move-classes]`,
  `import classes`, `doctor`. Tests: `make test`, `make test-connections`
  (fixture `fixtures/classes`, fictional). Import reads only class/ideas/plan.toml.
- 2026-11-10: `omalocker mastery`: per-class graph (counts per level, no names) as
  `Mastery/` notes + offline `graph.html`; idea/joint level = each student's lowest. It is
  the only command that reads `mastery.csv` (agents still never open it).
- 2026-11-10: `omalocker backup` / `restore` (restic, settings in
  `/etc/omalocker/backup.toml`, key passed as a file only); hourly `--if-due` systemd timer
  in `systemd/`; doctor warns when a backup is missing or late. Tests need restic
  (`OMALOCKER_RESTIC=...`; skipped without it). Tests clear XDG_* and OMALOCKER_* env.
- 2026-11-10: `omalocker views` (student Lockers only): per-audience views in
  `~/.local/state/omalocker/views/` with `view.json` (`as_of`); rebuilt from scratch each run;
  doctor fails on a view holding a note its audience can't see. Not pushed anywhere yet.
- 2026-11-10: viewer started: `viewer/omalocker-viewer` (stdlib, SQLite, staging takes test
  emails only), `omalocker push`; docs in `docs/viewer.md`. Sign-in = one-time links printed
  by admin; family/custody records by `grant`. Tests: `tests/test_viewer.py` + connections.
- 2026-11-10: graduation: `omalocker graduate --to DIR` (zip for the student, then no push or
  backup; `graduated.json` in state), `omalocker-viewer graduate EMAIL [--yes]` (deletes
  student, views, grants, token, family logins with no other student). IT deletes backups.
- 2026-11-10: viewer access log (`audit` table, `omalocker-viewer audit`): opens, refusals,
  sign-ins, pushes, admin commands. Graduation deletes the student's entries and blanks
  deleted people's emails (to confirm against FERPA 99.32).
- 2026-11-10: Mr. Eno: viewer on Vercel, parents sign in by emailed one-time link, phones
  first (decisions 9–11). Parent view reworked for phones (cards, plain titles, levels on the
  overview, one child = straight in, 30-day sessions). Demo for his wife:
  https://claude.ai/artifact/A7hdqunn4MX26qXwHgMUa9 (fictional; built from real pages).
- 2026-11-10: viewer ready for Vercel + Turso (seno chose Turso): stdlib Turso HTTP client,
  settings in the DB, `api/index.py` + `vercel.json` + `.vercelignore`; tests run local and
  through `tests/fake_turso.py`. Vercel CLI/plugin/MCP set up (account srsuchard).
- 2026-11-10: staging live: https://omalocker-viewer.vercel.app (Turso via Vercel Marketplace;
  fictional people; sign-in, role checks, push, audit verified live). Gotchas in docs/viewer.md.
- 2026-11-10: sign-in by email: form on the sign-in page, same reply for any address, 3/hour
  per address, 200/hour site; Resend API (stdlib); staging and test addresses go to the
  `outbox` table instead (`omalocker-viewer outbox`). Live on staging. Real sending needs
  Resend + verified school domain + DPA.
- 2026-11-10: big pushes go in parts (begin/part/commit, counts must add up, swapped in one
  transaction); tested live with an 8.8 MB fictional Locker. Run `init` after schema changes.
- 2026-11-10: packaging: `make package` -> `omalocker` + `omalocker-viewer` (pkgbuild/, like
  omamastery). User units on for everyone via preset: setup (init with role from
  /etc/omalocker/omalocker.toml), backup timer, hourly push timer (`push --if-set-up`).
  pacos side (package list, /etc files, locking .obsidian) is in docs/packaging.md, not done here.
- 2026-11-10: teacher -> student levels: `send-levels` (teacher; reads mastery.csv + roster
  ids in code, sends by Blackbaud/Canvas id, never names) -> viewer (`levels` table, only
  granted students) -> `pull-levels` (student; Mastery/<class>.md block). Hourly sync service
  runs pull-levels, push, send-levels. Agents still never open roster.toml/mastery.csv.
- 2026-11-10: OmaClass room: class.toml `room` (what OmaClass reads) -> teacher's class note
  (import) and student's class note (sent with levels; pull-levels updates room/block/day).
- 2026-11-10: Graphify experiment (experiments/graphify, fictional syllabi, claude-cli backend):
  found 4/4 planted joints (3 as hyperedges), 0 false; watch boilerplate links. Next: real
  syllabi on seno's machine, teachers judge (results.md).
- 2026-11-10: PacTerminus -> milestone: `omalocker import pacterminus` reads the game's
  marker (~/.local/share/omaterminus/complete, ISO time) -> Pathway/Milestones/<date> Finished
  PacTerminus.md, once; run by the hourly sync before push. No change to PacTerminus.
- 2026-11-10: Omacanvas turn-in (Omawrite = Omacanvas turn-in, seno): `omalocker submission`
  (just the writing: no frontmatter/comments/blocks/link brackets) and `turned-in` (status +
  canvas_assignment). Omacanvas changes listed in docs/omacanvas.md, not made (other repo).
- 2026-11-10: Canvas assignments -> Work/<class>/ notes: from plan.toml `canvas_assignment` +
  connect.toml `canvas_url` + class.toml `canvas_course`, sent with levels; stubs never
  overwrite the student's work (matched by link, then title). No Canvas token needed.
- 2026-11-11: security review fixes: text from the viewer or Canvas is one line before it
  reaches a property or note name (no injected properties); parent and teacher views show
  the teacher's own levels, not the student's editable copy; forms refuse other sites
  (Origin / Sec-Fetch-Site); anonymous refusals logged once per 10 s; staged pushes capped
  (20,000 notes, 128 MB); NUL bytes can't break a page; `share:` lists in any YAML style.
- 2026-11-11: Obsidian answered (plan decision 1): parent consent or an opt-out in the usual
  handouts meets the age line; the school keeps the record; opt-out students use another
  editor on the same files. Open (seno): consent vs opt-out, where the record lives, and
  whether to keep [[wikilinks]] (Obsidian suggests standard links for opt-out classes).
- 2026-11-11: IT director (Mr. Mulligan) answered the IT email (plan "Decisions still open"):
  use Blackbaud SKY API, Google Workspace mail/SSO and Google storage instead of Turso,
  Resend and an on-campus server; automate graduation by OU; Helpdesk key recovery.
  Reopens decisions 9–10. Meeting with him and seno the week of 2026-11-16.
  - Tested: restic with delete refused works (backups, restore OK; forget refused).
  - Blackbaud "parental access" is not custody.
  - Answers drafted in https://claude.ai/artifact/FMKFaXK2vKsAhhiDNtfV7i
- 2026-11-12: `install.sh` = the curl | bash install link. Omarchy: pacman (obsidian, restic),
  builds + installs the package, Obsidian vault + "Locker" launcher entry. Else ~/.local, no
  root. Tests stub pacman (OMALOCKER_PACMAN/BIN/OMARCHY); never run it with real XDG_* set. Optional
  `--viewer` with token + pasted CA, hourly user timer). Tested against a local https viewer.
- 2026-11-12: family test planned (`docs/family-test.md`): Mr. Eno's child as the student,
  Mr. Eno as parent/teacher (his permission). No cloud: production viewer on Samuel's laptop
  (local SQLite outside the repo) behind Caddy `tls internal`; viewer.toml `ca_file` trusts
  that CA for the push only. Agents never open the child's Locker, views or viewer data.
- 2026-11-30: `omalocker import students` (teacher Locker only): `People/<student>.md`
  (type person, role student, `share: [private]`, mode 600; block = per class: work on first
  (OmaMastery's rule: lowest, then earliest, 3 max; stretch when all Proficient), lowest level
  per Canvas group (else core idea), count taught-not-assessed; `## My notes` kept) and
  `People/Roster - <class>.md` (new type `roster`; doctor requires People/ + private).
  For seno's own Obsidian vault to start next semester. Tested on fixtures and OmaMastery's
  sample classes only; seno runs it on real classes (agents never open the output).
- Scope (seno, 2026-11-10): work only in this repo; don't change sibling repos.
- Next: seno opens `fixtures/sample-locker` in Obsidian (Phase 0); open decisions in
  `docs/plan.md` (backup key, where the viewer runs, parent sign-in, custody records);
  viewer: emailed links, records import (after Mr. Eno answers); then pacos packaging. Notes about classmates are in no view (seno, 2026-11-10).
