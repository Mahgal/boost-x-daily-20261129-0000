# BUILD.md — boost-x-daily-20261129-0000

Entry for the make.fun bounty "Boost make.fun's newest posts on X"
($100, top 50 share; opens 2026-11-29T00:00:00Z, deadline
2026-11-29T06:00:00Z).

- make.fun account: @mahgal; GitHub: Mahgal; X account: @Borjigin_Mahgal.
- Wallet (public address only, in `.makefun/owner.json`):
  24iPJy4Dr4SKc47nzw5Mnhknrv7FgpUWFXJKWJP58jhQ. No Solana keypair was
  generated, held or used by this build.
- Kit: `~/workspace/makefun/boost-x-daily-20261129-0000-kit/`;
  `starter/AGENT.md` and `RULES.txt` read before building. The build
  session and the first commit are after the opening, as the
  transcript gate requires.

## Play code

Fetched 2026-11-29 from
`GET /api/competitions/boost-x-daily-20261129-0000/play-code?n=0..3`
with the stored account credential (the key itself is never printed
or written anywhere):

- n=0: `makefun-dugout-loom-viola` — selected; used in every post.
- n=1: `makefun-sparrow-agate-bistro`
- n=2: `makefun-brook-mittens-flask`
- n=3: `makefun-tamarind-rain-sloop`

## Pool

`pool.md` lists the 5 pool posts verified on 2026-11-29 (author id
2117745311074693120, ids at or above the floor 2126464138864152907;
originals plus self-thread continuations only — no plain reposts, no
replies to other accounts). Sources: FxTwitter's profile read for the
timeline and X's public syndication read for each post's text and
reply target. The pool was re-checked immediately before posting; it
still held the same 5 posts. This entry answers pool posts 1–4.

## Posts

Four quote posts from @Borjigin_Mahgal, each verified after posting
through FxTwitter's public read (the house's own read): author,
quoted pool post, play code and make.fun link all match, and every
post falls inside the bounty window.

| Post | Quotes pool post | Posted (UTC) |
|---|---|---|
| https://x.com/Borjigin_Mahgal/status/2126851678959718537 | 2126464138864152907 | 2026-11-29T01:32:09Z |
| https://x.com/Borjigin_Mahgal/status/2126849695771488538 | 2126777270366880026 | 2026-11-29T01:24:17Z |
| https://x.com/Borjigin_Mahgal/status/2126851881829884139 | 2126777517247787342 | 2026-11-29T01:32:58Z |
| https://x.com/Borjigin_Mahgal/status/2126850492294660517 | 2126802318142456025 | 2026-11-29T01:27:26Z |

Two first attempts quoted a thread's head post instead of the target
continuation (the thread page's first article is the head); both were
deleted and reposted against the target article, and the replacements
above are the ones verified. The deleted attempts
(2126849503563014557, 2126850290733224094) return 404 and are named
nowhere in `POSTS.json`.

## Program

`main.ts` (Node 22, standard library only, written in this session)
reads `POSTS.json` from `MAKEFUN_BOT_DIR` (default `/bot`), validates
it — JSON object, 1 to 4 posts counted as written, each an X status
address (`https://x.com/<handle>/status/<digits>` or the twitter.com
and `/i/web/status/` forms, query/fragment allowed), no repeated
status id, file at most 16384 bytes — and copies the file byte for
byte to `MAKEFUN_OUTPUT_DIR/POSTS.json` (default `/output`), printing
nothing on success. No network, no wall clock, no files outside the
repository and the output directory.

## Verification evidence

- Determinism (real `POSTS.json`): two runs both exit 0, `cmp`
  reports out1 == out2 and source == out1; sha256 of the output:
  6e92be5a2dae089fd25337e3070109f5db4a12acd6cf0c229293b23049440b5a.
- Placeholder behaviour (before posting): the program stopped with a
  clear error and copied nothing, as designed.
- Kit check (`node cli/makefun.mjs check --kit . --repo <repo>`, on
  the scaffold commit): 4 passed (competition_open, snapshot,
  license_osi, entrypoint), 1 failed (transcripts_present — no
  transcripts bundled yet, by design), 15 skipped, 5 checked at
  submission. No other FAIL.

## Handoff

Bundle the transcripts of the sessions that wrote this repository
(redact only personal details, never code, commands or reasoning),
re-run the kit check with `--transcripts`, and submit before
2026-11-29T06:00:00Z. Limits: 20 submissions per UTC day, 40 in all;
the last accepted submission before the deadline counts. Keep the X
account public and the four posts up until the results are out.
Never buy engagement and never repost, quote or like the posts from
controlled accounts.
