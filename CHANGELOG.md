# Changelog

What has been released at [highexplosive.net](https://www.highexplosive.net),
newest first.

**Why this file exists.** Several releases were published by uploading the built
page through GitHub's web interface, from a phone, because the page is one
self-contained file and that route does not need a laptop. It works, but it
replaces the commit message with whatever the web form was given — so the repo
history reads `TacSim v1.2`, `TacSim 1.31`, and nothing else. This file is the
record those commits do not carry.

**Conventions.**

1. The second digit is functionality; the third digit is fixes.
2. Every simulator and comparator release is one HTML file copied verbatim to
   `static/tools/…/index.html`. It was fully self-contained through v1.44;
   **from v1.5 the simulator fetches one sidecar at runtime**, the order-of-battle
   database on `archive.highexplosive.net`, and degrades to its former order of
   battle when that is unreachable.
3. `md5` is of that file as it sits in the repo and as it is served.
4. Sources are named where a claim was measured rather than asserted. **Verified
   live** means checked from a browser against the running site after the push;
   **measured** means checked against the byte-identical file before it.

---

## v1.87 — Focht War College: Historical Exercises · 31 Dec 2026

4,421,511 bytes · `29c15bf472c471a97eb61cfb0b8bb064`
Rollback: v1.86c, `ffd0ebf4d1fb8d316521d25dc4d7c675`, with v1.86c's
`world-db.json` and `units-db.json`.

1. **The page heading reads "Historical Exercises".**
2. **Temperature** changes gradually with latitude and moves with the ground
   and the weather in force; steady through polar night and midnight sun.
3. **Who is drawn**: a command is not drawn in the years print says it was
   gone; equipment from print's own rating first.
4. **Orders of battle**: a Core's own print formation seated with the Core;
   pirate bands named; twin formation names take their leaders' surnames;
   ranks follow the side's size; surname particles kept.
5. **Records mended from print**, among them Capra 3025, the Kungsarme's 3rd
   Hussars, Coventry 3058's raid, Icar 3017 and Outreach 3077.

**Data.** Two new databases on R2: `world-db-v1.87-4b5f0d54.json.gz`
(1,688,052 bytes) and `units-db-v1.87-6ee1208d.json.gz` (2,612,681 bytes), each
named by its manifest. The order of battle is v1.84's.

**What this does to old links.** With the year pinned, 40 sheets against
v1.86c kept their world, year and sides on 21 of 40.

*Measured on the byte-identical file, with the data files served beside it:*
no further data requests after five sheets; 459 crews on 40 sheets, none empty;
0 page errors; deterministic; no overflow at 390, 768 and 1,180 px. Every mix of
old and new world and record data draws; the v1.86c page runs on v1.87's data
(MMMC measured one record it refuses, Kelenfold 3042). No data gives "The
archive is closed to you."

---

## v1.86c — Focht War College: Historical Exercises · 28 Dec 2026

4,364,323 bytes · `ffd0ebf4d1fb8d316521d25dc4d7c675`
Rollback: v1.86b, `bb34e26401a4a7c16d5d65cbdd3ef556`, with v1.86b's
`world-db.json` and `units-db.json`.

1. **Records that name no command are released**: 1,237 records held back now
   draw, the Archivist's note saying what the exercise assumes.
2. **Forces print only describes** take print's own description as their name.
3. **Commands**: names by year (the Twelfth FedCom RCT to 3057, then the 4th
   Alliance Guards); the Steel Wolves as faction and as hired Cluster; commands
   filed twice made one.
4. **Records**: Smithson's Chinese Bandits, Electra 3068, Waldorff 3050 .1,
   Fanardir 3143, and Vignettes one Scale lower where their larger side fills it.
5. **Worlds and boards**: populations grow between known figures; the lean
   weighs the whole field.
6. **Notes**: Land-Air 'Mechs point to Interstellar Operations; page numbers
   without leading zeros; source titles in italics.
7. **The homepage link** reads "Historical Exercises" (Mario, 26 Dec).

**Data.** Two new databases on R2: `world-db-v1.86c-6e3d63ac.json.gz`
(1,651,344 bytes) and `units-db-v1.86c-7f989375.json.gz` (2,579,038 bytes),
each named by its manifest. The order of battle is v1.84's.

**What this does to old links.** With the year pinned, 40 sheets against
v1.86b kept their world, year and sides on 17 of 40: 1,237 released records
join the pool.

*Measured on the byte-identical file, with the data files served beside it:*
no further data requests after five sheets; 452 crews on 40 sheets, none empty;
0 page errors; deterministic; no overflow at 390, 768 and 1,180 px. Every mix of
old and new world and record data draws, and the v1.86b page runs on v1.86c's.
No data gives "The archive is closed to you."

---

## v1.86b — Focht War College: Historical Exercises · 26 Dec 2026

4,347,948 bytes · `bb34e26401a4a7c16d5d65cbdd3ef556`
Rollback: v1.86a, `7921034563bc878aead739a0082f5496`, with v1.86a's
`units-db.json`.

1. **The briefing names the lance the order of battle states**; "a command
   lance" only where that type is Command.
2. **Copy for Discord quotes the briefing as the sheet prints it.**
3. **Twycross 3057 .1**: Echo Nova with the Falcon Guards.
4. **A site's own map comes first** when it is on the shelf, print's maps when
   it is not.

**Data.** One new record on R2, `units-db-v1.86b-58bf058c.json.gz` (2,565,218
bytes), named by a new `units-db.json`. World data and the order of battle are
unchanged.

**What this does to old links.** With the year pinned, 40 sheets against
v1.86a kept their world, year and sides on 40 of 40.

*Measured on the byte-identical file, with the data files served beside it:*
no further data requests after five sheets; 444 crews on 40 sheets, none empty;
0 page errors; deterministic; no overflow at 390, 768 and 1,180 px. The v1.86a
page runs on v1.86b's record and the v1.86b page on v1.86a's. No data gives
"The archive is closed to you."

---

## v1.86a — Focht War College: Historical Exercises · 26 Dec 2026

4,344,570 bytes · `7921034563bc878aead739a0082f5496`
Rollback: v1.86, `2078567ca3e412ca166e2a0cff5304f5`, with v1.86's
`world-db.json` and `units-db.json`.

1. **Each command keeps its own people and machines**; lead seats only for a
   lead of the right rung; every drawn seat takes its own rank.
2. **Unnamed formations named by type**; machine seats print names are kept.
3. **Presets keep their shape**: a Record keeps its Scale, a drawn side its
   formations at print size.
4. **Records**: Twycross 3057 split into the duel and the battle; Coromodir
   3025's Record and a new Vignette; Capra 3017 and 3025 new; others corrected;
   duplicates merged.
5. **Sources**: every book glyph names a library or approved book, each under
   one title.

**Data.** Two new databases on R2: `world-db-v1.86a-43af9a40.json.gz`
(1,651,229 bytes) and `units-db-v1.86a-3c883eaf.json.gz` (2,565,130 bytes, 4,857
records), each named by its manifest. The order of battle is v1.84's.

**What this does to old links.** With the year pinned, 40 sheets against v1.86
kept their world, year and sides on 32 of 40, most changes in 3025, where new
and corrected records join the pool.

*Measured on the byte-identical file, with the data files served beside it:*
no further data requests after five sheets; 444 crews on 40 sheets, none empty;
0 page errors; deterministic; no overflow at 390, 768 and 1,180 px. Every mix of
old and new world and record data draws, and the v1.86 page runs on v1.86a's.
No data gives "The archive is closed to you."

---

## v1.86 — Focht War College: Historical Exercises · 24 Dec 2026

4,320,411 bytes · `2078567ca3e412ca166e2a0cff5304f5`
Rollback: v1.85a2, `17feeb57caf82b7d72500653fa3da9f3`, with v1.85a2's
`world-db.json` and `units-db.json`.

1. **One seat list per record side**: each recorded person paired with his
   machine once; record machines from print.
2. **The Core follows the hero formation** where print makes another formation
   the heart of the fight.
3. **Labels, ranks and names**: print's ancestry on formation labels; one name
   per command, nicknames by year; members sorted by the ladder.
4. **Scale**: the ceiling from the record's structure; capped at 100.
5. **The Archivist** on old postings and long routes; sheets with no war line
   print the kind of hire.
6. **Records**: about 200 new fights from the Field Manuals, Field Reports and
   Era Reports; one id per unit; duplicates out; corrected records; Elite
   ratings for the Royal Divisions, Keshiks and House Guards.

**Data.** Two new databases on R2: `world-db-v1.86-a7b4aa40.json.gz`
(1,651,057 bytes) and `units-db-v1.86-90477f52.json.gz` (2,563,701 bytes, 4,858
records), each named by its manifest. The order of battle is v1.84's.

**What this does to old links.** With the year pinned, 40 sheets against
v1.85a2 kept their world, year and sides on 23 of 40: about 200 fights are new
and many sides now carry print's commands.

*Measured on the byte-identical file, with the data files served beside it:*
no further data requests after five sheets; 427 crews on 40 sheets, none empty;
0 page errors; deterministic; no overflow at 390, 768 and 1,180 px. Every mix of
old and new world and record data draws, and the v1.85a2 page runs on v1.86's.
No data gives "The archive is closed to you."

---

## v1.85a2 — Focht War College: Historical Exercises · 16 Dec 2026

4,222,640 bytes · `17feeb57caf82b7d72500653fa3da9f3`
Rollback: v1.85a1, `773d74c6b5ed05d167a6586f91029470`, with v1.85a1's
`world-db.json` and `units-db.json`.

1. **The book glyph on every machine print lists**, even where its pilot is
   unnamed.
2. **The Scale slider reaches the larger side** where both sides are as print
   has them; 29 records that had a single Scale now have a range.
3. **A cut keeps the Core's recorded people.**
4. **Records**: Somerset 3049; Van Zandt 3050 under Operation REVIVAL, on the
   Cocytus River; Phelan's Wolfhound IIC.

**Data.** Two new databases on R2: `world-db-v1.85a2-d1966558.json.gz`
(1,646,063 bytes) and `units-db-v1.85a2-55c24747.json.gz` (2,131,097 bytes, 4,642
battles), each named by its manifest. The order of battle is v1.84's.

**What this does to old links.** With the year pinned, 40 sheets against
v1.85a1 kept their world, year and sides on 40 of 40.

*Measured on the byte-identical file, with the data files served beside it:*
no further data requests after five sheets; 441 crews on 40 sheets, none empty;
0 page errors; deterministic; no overflow at 390, 768 and 1,180 px. Every mix of
old and new world and record data draws, and the v1.85a1 page runs on v1.85a2's.
No data gives "The archive is closed to you."

---

## v1.85a1 — Focht War College: Historical Exercises · 16 Dec 2026

4,215,998 bytes · `773d74c6b5ed05d167a6586f91029470`
Replaces v1.85a, which was cut but never published. Rollback: v1.85 (the recut),
`e748881f4543d8d1ac24a067ffaac922`, with v1.85's `world-db.json` and
`units-db.json`.

1. **Record sides built from print's formations**: a side's size follows its
   commander's rank; print's formations are filled first, the Core before
   anything else; uneven sides stay uneven.
2. **Fewer broken formations**; drawn 'Mechs suit their formation's type and
   weight; print's listed machines take their seats first.
3. **Invented formations named in their sisters' scheme**; members in order of
   rank; Cadets below the line ranks.
4. **Records**: about 140 more ranks from print; 24 merged fights split into
   their own records; missions and sides matched to print; summaries in the
   record's voice; Van Zandt and others corrected or added.

**Data.** Two new databases on R2: `world-db-v1.85a1-4b079a33.json.gz`
(1,645,962 bytes) and `units-db-v1.85a1-6c4d1fc7.json.gz` (2,119,564 bytes, 4,642
battles), each named by its manifest. The order of battle is v1.84's.

**What this does to old links.** With the year pinned, 40 sheets against v1.85
kept their world, year and sides on 39 of 40 (one is now a split record).

*Measured on the byte-identical file, with the data files served beside it:*
no further data requests after five sheets; 441 crews on 40 sheets, none empty;
0 page errors; deterministic; no overflow at 390, 768 and 1,180 px. Every mix of
old and new world and record data draws, and the v1.85 page runs on v1.85a1's.
No data gives "The archive is closed to you."

---

## v1.85 (recut) — Focht War College: Historical Exercises · 13 Dec 2026

4,135,414 bytes · `e748881f4543d8d1ac24a067ffaac922`
Same version number, recut at Mario's word. Rollback: the first v1.85 cut,
`1bc7d260f14c332df709d26100abf74a`, with its `units-db.json` (record
`units-db-v1.85-99db8516.json.gz`, kept on R2).

1. **Kittery 3026**: the Training Battalion's lances are led by Corporals and
   filled with Privates.
2. **ComStar and Word of Blake ranks**: formation leads keep their seniority
   numerals (Adept IV, Adept VIII), and a record formation's numerals follow
   its final crews.

**Data.** One new record on R2, `units-db-v1.85-8c1ed5ea.json.gz` (2,105,651
bytes), named by a new `units-db.json`. World data, order of battle and the card
are unchanged.

*Measured on the byte-identical file, with the data files served beside it:*
no further data requests after five sheets; 441 crews on 40 sheets, none empty;
0 page errors; deterministic; no overflow at 390, 768 and 1,180 px. Against the
first cut, 26 of 30 year-pinned sheets are identical and the other 4 differ only
in ComStar and Word of Blake numerals. The first cut's page and v1.84b's run on
the recut's record, and the recut's page on the first cut's.

---

## v1.85 — Focht War College: Historical Exercises · 13 Dec 2026

4,133,400 bytes · `1bc7d260f14c332df709d26100abf74a`
Rollback: v1.84b, `15f52690bcf88c778fee90928a28f422`, with v1.84b's `world-db.json`
and `units-db.json`.

1. **The page's new name and card**: the title and share tags read "Focht War
   College: Historical Exercises", each sheet's tab "Focht War College -
   EXERCISE [name] - [code]"; a new social card,
   `social-card-tacgen-wars-years-battles-2026-12-11.png` (232,780 bytes, md5
   `7cc45ad62e85b6340aeb0109e55d52a0`), beside the page. The old card stays,
   unreferenced.
2. **Record presets**: the Record as print fought it, and named Vignettes, on
   the record card's slider.
3. **Print's order of battle**: where print gives a side's lances or Stars, the
   sheet fields them under print's labels; famous fights shaped from print;
   printed maps drawn first.
4. **About 150 new recorded fights**; Perrot is now Shaula (old Perrot links no
   longer open).
5. **Lopsided exercises say so**, with what the College recommends.

**Data.** Two new databases on R2: `world-db-v1.85-00a3ef4f.json.gz`
(1,645,516 bytes) and `units-db-v1.85-99db8516.json.gz` (2,105,590 bytes, 4,653
battles), each named by its manifest. The order of battle is v1.84's.

**What this does to old links.** With the year pinned, 40 sheets against v1.84b
kept their world, year and sides on 21 of 40: famous fights are now shaped from
print and about 150 fights are new.

*Measured on the byte-identical file, with the data files served beside it:*
no further data requests after five sheets; 441 crews on 40 sheets, none empty;
0 page errors. Every mix of old and new world and record data draws, and the
v1.84b page runs on v1.85's. The tab title and the share tags read as ruled.
Same seed twice from cold is identical, and no horizontal scroll at 1180, 768
and 390px.

---

## v1.84b — Tactical Scenario Simulator · 7 Dec 2026

3,906,622 bytes · `15f52690bcf88c778fee90928a28f422`
Rollback: v1.84a, `a1e4c9ef0d528dbdea2a9d648cbc0b63`, with v1.84a's `world-db.json`
and `units-db.json`.

1. **A Scale slider in the record card**, from the record's floor to its
   ceiling (+ carries it on to 24); moving it redraws the same exercise at the
   new Scale, and the track marks where the record's own people end.
2. **The sheet**: a side's machines settle to the budget in both directions;
   print's formation labels split from the commands they name; ordinals as
   numerals; more ranks read by their place.
3. **The record**: 42 more records from 16 new books; duplicate commands merged;
   2,813 sites on 616 worlds.

**Data.** Two new databases on R2: `world-db-v1.84b-0b93cbd5.json.gz`
(1,642,126 bytes) and `units-db-v1.84b-49ee23f7.json.gz` (1,953,243 bytes, 4,578
battles), each named by its manifest. The order of battle is v1.84's.

**What this does to old links.** With the year pinned, 40 sheets against v1.84a
kept their world, year and sides on 34 of 40.

*Measured on the byte-identical file, with the data files served beside it:*
no further data requests after five sheets; 432 crews on 40 sheets, none empty;
0 page errors. Every mix of old and new world and record data draws, and the
v1.84a page runs on v1.84b's. The slider moves the Scale and redraws at 1180px
and on a 390px touch screen, with no horizontal scroll. Same seed twice from
cold is identical.

---

## v1.84a — Tactical Scenario Simulator · 5 Dec 2026

3,851,467 bytes · `a1e4c9ef0d528dbdea2a9d648cbc0b63`
Rollback: v1.84, `eee77e7233886b8156220475ef5309fe`, with v1.84's `units-db.json`.
A letter suffix marks a page patch; a `.1` suffix is kept for data-only updates.

1. **The archive request slip**: while the data arrives, a slip stands where the
   search box and the form will be, and turns over into the form as the first
   sheet is drawn; with no data it says "The archive is closed to you." and
   offers Retry.
2. **The three files are asked for at once**; a request with no answer is given
   up after 8 seconds and tried again.
3. **A side topped up to its budget** adds its extra 'Mechs as a formation of
   their own, at the ordinary rank.
4. St. Ives 3026: Charlotte Chan flies in her lance; she does not lead it.

**Data.** One new record database on R2, `units-db-v1.84a-a26b2649.json.gz`
(1,897,947 bytes, 4,536 battles), named by a new `units-db.json`. The world data
and the order of battle are v1.84's, unchanged.

**What this does to old links.** With the year pinned, 40 sheets against v1.84
kept their world, year and sides on 40 of 40.

*Measured on the byte-identical file, with the data files served beside it:*
no further data requests after five sheets; 444 crews on 40 sheets, none empty;
0 page errors. The v1.84a page runs on v1.84's data and the v1.84 page on
v1.84a's. Same seed twice from cold is identical, and no horizontal scroll at
1180, 768 and 390px.

---

## v1.84 — Tactical Scenario Simulator · 5 Dec 2026

3,841,029 bytes · `eee77e7233886b8156220475ef5309fe`
Rollback: v1.83, `546c733dc732ddccc0963b5d4ac99561`, with the 1.83.1 data's
manifests (world and record) and v1.83's order of battle. The 1.83.1 data went
up on R2 on 1 Dec without a page push.

1. **The order of battle**: each command on a side has its own Core, led by the
   commander of record's formation; whole formations; late arrivals from print
   come on two turns later; ranks on the side's own ladder for the year.
2. **Settings**: CamOps formation types, with rules reference and glyph.
3. **The text**: neutral sides of the FedCom Civil War named as such; "under
   contract to" throughout; a refused GRADE says what was asked, with one
   remedy; the Bounty Hunter is one person under many names.
4. **The record**: field-manual postings, scenario and unit-book rosters; about
   150 new fights from the new books; corrections from print.

**Data.** Three new databases on R2: `world-db-v1.84-70f53ef6.json.gz`
(1,616,977 bytes), `units-db-v1.84-789224fe.json.gz` (1,897,948 bytes, 4,536
battles) and `oob-db-v1.84-d1de8505.json.gz` (5,546,481 bytes, the same content
as v1.83's under its v1.84 name), each named by its manifest. The 1.83.1 data
stays on R2 for the rollback.

**What this does to old links.** With the year pinned, 40 sheets against the
live 1.83.1 data kept their world, year and sides on 32 of 40.

*Measured on the byte-identical file, with the data files served beside it:*
six data requests on a cold load and still six after five sheets; 444 crews on
40 sheets, none empty; 0 page errors. The v1.84 page runs on the 1.83.1 data and
the v1.83 page on v1.84's, so the order of push and manifests is safe either
way; with no world data it says *"The world records did not arrive, so there is
nothing to draw on."* Same seed twice from cold is identical, and no horizontal
scroll at 1180, 768 and 390px.

---

## v1.83 — Tactical Scenario Simulator · 30 Nov 2026

3,733,586 bytes · `546c733dc732ddccc0963b5d4ac99561`
Rollback: v1.82, `1723963ec0f56a5fd9b7bc2af405b48a`, with v1.82's three manifests
(record `units-db-v1.82-7bc0ddb4`, the one live; the 25 Nov data update
`4e6ca355` was never uploaded).

1. **The order of battle from the record**: only people the record puts in the
   fight are seated; what the record says must be on the table is always
   fielded; the commander of record leads; 'Mechs only.
2. **The record**: about 330 people recorded as fighting in person, about 100
   printed 'Mechs added to their riders; missions from print on about 350
   records; a firm month range or part of the year in the head.
3. **Worlds**: printed populations; leanings toward the weather and ground
   print describes; a sentence from print on 84 worlds.
4. **The page**: Settings hide sections of the sheet, dismiss or recall the
   staff, and switch the stamps on; Copy for Discord.

**Data.** Three new databases on R2: `world-db-v1.83-4a6d08f1.json.gz`
(1,614,552 bytes), `units-db-v1.83-b6998b06.json.gz` (1,686,450 bytes, 4,444
battles) and `oob-db-v1.83-d1de8505.json.gz` (5,546,481 bytes, the same content
as v1.82's under its v1.83 name), each named by its manifest. v1.82's three
stay on R2 for the rollback.

**What this does to old links.** With the year pinned, 40 sheets against v1.82
kept their world, year and sides on 19 of 40.

*Measured on the byte-identical file, with the data files served beside it:*
six data requests on a cold load and still six after five sheets; 420 crews on
40 sheets, none empty; 0 page errors. With v1.82's three databases the page
runs, and the v1.82 page runs on v1.83's, so the order of push and manifests is
safe either way; with no world data it says *"The world records did not arrive,
so there is nothing to draw on."* Same seed twice from cold is identical, and no
horizontal scroll at 1180, 768 and 390px.

---

## v1.82 — Tactical Scenario Simulator · 23 Nov 2026

3,557,025 bytes · `1723963ec0f56a5fd9b7bc2af405b48a`
Rollback: v1.80, `5e53615085d9eadd8dcd0f5c3efbe235`, with v1.80's `units-db.json`
and `oob-db.json`. v1.81 (20 Nov, `48f6aa8bdf7c4eab7b4f5378f9d9eb95`) was cut but
never published; its changes go out here.

1. **The page and its data are separate files.** The world data, the record and
   the order of battle are three databases on R2, each named by its own
   manifest (`world-db.json`, `units-db.json`, `oob-db.json`) and each carrying
   its version. The page is a third of v1.80's size. The Notes and the Share
   menu show the page version and the data's date.
2. **The record box** (v1.81): search the records by world, year or command;
   pick one and the sheet is built from it.
3. **Worlds and time** (v1.81): who holds a world is read month by month; a free
   sheet draws its month.
4. **The record**: about 1,500 records name their commands (v1.81); 810
   duplicates merged (v1.81); 167 engagements from the Technical Readouts' unit
   histories and 150 from novel fights; fights inside one realm; 37 duels.
5. **Forces**: hired commands fight for an employer their postings name
   (v1.81); every record sheet is fitted to its Scale; a named person's skill
   from print, then his command's rating, then his rank.
6. **MegaMek 0.51.01.8's units and availability**: 11,254 units.
7. **The sheet**: no middle dots (v1.81); sides told apart where their headings
   would read the same.

**Data.** Three new databases on R2: `world-db-v1.82-e42012b7.json.gz`
(1,594,017 bytes, new), `units-db-v1.82-7bc0ddb4.json.gz` (1,619,219 bytes,
4,455 battles) and `oob-db-v1.82-d1de8505.json.gz` (5,546,481 bytes, 11,254
units), each named by its manifest. `units-db-v1.80-2435c293.json.gz` and
`oob-db-15314060cf29.json.gz` stay on R2 for the v1.80 rollback.

**What this does to old links.** v1.80 links draw differently: with the year
pinned, 9 of 40 sheets kept their world, year and sides, and 18 of 40 their
sides. The record grew from 3,613 battles to 4,455 and was rebuilt across two
releases.

*Measured on the byte-identical file, with the data files served beside it:*
six data requests on a cold load (three manifests, three databases) and still
six after five sheets; 439 crews on 40 sheets, none empty; 0 page errors. With
v1.80's record and order of battle and v1.82's world data the page runs (the
window between the push and the last two manifests); with no world data it says
*"The world records did not arrive, so there is nothing to draw on."* and draws
nothing. The v1.80 page runs on v1.82's record and order of battle, so a
page-only rollback is safe. Same seed twice from cold is identical, and no
horizontal scroll at 1180, 768 and 390px.

---

## v1.80 — Tactical Scenario Simulator · 16 Nov 2026

8,895,886 bytes · `5e53615085d9eadd8dcd0f5c3efbe235`
Rollback: v1.79, `61920cabea919aab1f216fe70cc51744`, with v1.79's `units-db.json`

1. **Battles told as several fights** have one record per fight, each with its
   own link; the battle's link still works.
2. **The record's people** fight in their own formations; a senior officer
   leads his side's Command formation.
3. **Every side has a shape**: a company, Trinary, Level III or maniple, or
   "Elements of" the formation above it; formations named in each realm's own
   style.
4. **Crews lean to their command's printed experience.**
5. **The Stand-up Fight**: duels and Scale 1 sheets are fought on one map to the
   last machine standing; Clan against Clan may be a Trial in the Circle of
   Equals.
6. **The record**: corrected from print; about 1,250 printed force names tied
   to the right command.
7. **The sheet**: the Instructor's notes show at every clearance; straight
   quotation marks throughout.

**Data.** One new units database on R2, `units-db-v1.80-2435c293.json.gz`
(1,473,784 bytes, 3,613 battles), named by a new `units-db.json`. The
order-of-battle database is unchanged. `units-db-v1.79-071a86d9.json.gz` stays
on R2 for the v1.79 rollback.

**What this does to old links.** With the year pinned, 40 sheets against v1.79
kept their world, year and sides on 38 of 40; the other two now land on new
records. The line under the heading is reworded on some sheets.

*Measured on the byte-identical file, with the data files served beside it:*
four data requests on a cold load and still four after five sheets; 418 crews on
40 sheets, none empty; 0 page errors. With v1.79's manifest the page runs on
v1.79's data; with none, the export reads *"Cannot export: database did not
load"*. Same seed twice from cold is identical, and the button row holds at
1180, 768 and 390px.

---

## v1.79 — Tactical Scenario Simulator · 9 Nov 2026

8,651,056 bytes · `61920cabea919aab1f216fe70cc51744`
Rollback: v1.78, `cd5ae89c0db194a51def9c0c79eb0db5`, with v1.78's `units-db.json`

1. **The order of battle is built from the record first**: the record's people
   in their own machines, then its machines, before anything is drawn; each
   side is one command.
2. **The Scale fits the record**: a record sheet is fought at a Scale its forces
   can fill; a pinned Scale outside that range is refused, with "Align to the
   record".
3. **The record**: people and machines from the newer Technical Readouts;
   Wei 3081, Lum 3065, Kobe 2835 and Elnath 2832 follow print; Glengarry 3056 is
   the Second Skye Rebellion; the Combine's Clan Invasion begins in 3050.
4. **The sheet**: independent and local forces named as such; a line under the
   heading ("A local incident.", "A realm divided."); successor states
   "renamed", not "formed".

**Data.** One new units database on R2, `units-db-v1.79-071a86d9.json.gz`
(1,385,297 bytes, 3,438 battles), named by a new `units-db.json`. The
order-of-battle database is unchanged. `units-db-v1.78-aa70d202.json.gz` stays
on R2 for the v1.78 rollback.

**What this does to old links.** With the year pinned, 40 sheets against v1.78
kept their war on 38 of 40.

*Measured on the byte-identical file, with the data files served beside it:*
four data requests on a cold load and still four after five sheets; 432 crews on
40 sheets, none empty; 0 page errors. With v1.78's manifest the page runs on
v1.78's data; with none, the export reads *"Cannot export: database did not
load"*. Same seed twice from cold is identical, and the button row holds at
1180, 768 and 390px.

---

## v1.78 — Tactical Scenario Simulator · 5 Nov 2026

8,532,464 bytes · `cd5ae89c0db194a51def9c0c79eb0db5`
Rollback: v1.77, `0777b473dc32c37a5854764645f79714`, with v1.77's `units-db.json`
Published through GitHub's web interface from a phone.

1. **The record**: Atria 2859 split in two; Goodna, Cammal, Somerset 3050 and
   Cavanaugh II 2952 put right; Operation KILLING STROKE is a campaign; records
   of atrocities are graded sombrely.
2. **A record's own month** shows in the head and in the note.
3. **The FedCom Civil War**: worlds one camp held keep their realm as holder,
   and the card says who held them and when.
4. **Gravity** on the World card in bands, "Earth-normal" within 0.15 g of 1 g.
5. **The Archivist**: more stock lines, sharper on D and E sheets; with him
   dismissed, a record sheet is set from the record's world, year and sides.
6. **Forces**: a legend's side stays within about 2% of its budget; hired
   commands draw mercenary formations.
7. **A link whose record cannot be set** says so and sets a free sheet instead.

**Data.** One new units database on R2, `units-db-v1.78-aa70d202.json.gz`
(1,327,430 bytes, 3,439 battles), named by a new `units-db.json`. The
order-of-battle database is unchanged. `units-db-v1.77-825d3d0a.json.gz` stays
on R2 for the v1.77 rollback.

**What this does to old links.** With the year pinned, 40 sheets against v1.77
kept their war on 36 of 40.

*Measured on the byte-identical file, with the data files served beside it:*
four data requests on a cold load and still four after five sheets; 442 crews on
40 sheets, none empty; 0 page errors. With v1.77's manifest the page runs on
v1.77's data; with none, the export reads *"Cannot export: database did not
load"*. Same seed twice from cold is identical, and the button row holds at
1180, 768 and 390px.

---

## v1.77 — Tactical Scenario Simulator · 2 Nov 2026

8,487,485 bytes · `0777b473dc32c37a5854764645f79714`
Rollback: v1.76, `4d95ad97654082efa1c19df28ddc3dc5`, with v1.76's `units-db.json`
Published through GitHub's web interface from a phone.

1. **Missions checked against their pages**: 731 records re-read, 178
   corrected; a world taken with no fight described draws Control the Field,
   Focal Point or Sensor Check.
2. **Duplicates merged**: about 190 commands filed twice under different
   spellings.
3. **Legends and the Bounty Hunter**: the Archivist has lines for them; a
   legend's own 'Mech is never drawn for anyone else.
4. **Forces**: a command's printed equipment rating chooses its machines; rules
   and weight leanings from the Force Manuals; the Combine's Horde.
5. **Records whose whole force is printed** are set at their own Scale, with
   the record's people seated.
6. **A record's own extreme heat or cold stands** on its sheet, and the Now
   line says why.
7. **Align to records** on more sheets, with up to three tries.

**Data.** One new units database on R2, `units-db-v1.77-825d3d0a.json.gz`
(1,330,754 bytes, 3,439 battles), named by a new `units-db.json`. The
order-of-battle database is unchanged. `units-db-v1.76-99015507.json.gz` stays
on R2 for the v1.76 rollback.

**What this does to old links.** With the year pinned, 40 sheets against v1.76
kept their war on 36 of 40.

*Measured on the byte-identical file, with the data files served beside it:*
four data requests on a cold load and still four after five sheets; 447 crews on
40 sheets, none empty; 0 page errors. With v1.76's manifest the page runs on
v1.76's data; with none, the export reads *"Cannot export: database did not
load"*. Same seed twice from cold is identical, and the button row holds at
1180, 768 and 390px.

---

## v1.76 — Tactical Scenario Simulator · 1 Nov 2026

8,345,799 bytes · `4d95ad97654082efa1c19df28ddc3dc5`
Rollback: v1.75, `ae4775a2ba6031c5782a057623d773e2`, with v1.75's `units-db.json`

1. **The Archivist and the Instructor** can be dismissed and recalled; without
   the Archivist an exercise is off the record, with no grade and no notes.
2. **The Archivist speaks**: at most one remark in his own voice under his
   note; his refusals add what he would tell the cadet, remedy first.
3. **The record**: MMR's research since v1.75, several hundred records
   corrected and a confidence grade on every record; Operations as campaigns
   under their wars; new forces and worlds, among them the Minnesota Tribe and
   Charlie Zone on Port Arthur (Operation BIRD DOG).
4. **Unheld ground** is a theoretical exercise, graded D or E.
5. **The form**: command families ("Free Worlds Guards" finds every numbered
   regiment); powers that never field a force are off the list; every map
   product on by default.
6. **The Precentor Martial's Notes** gain a Clearance section.

**Data.** One new units database on R2, the first with a version label in its
name: `units-db-v1.76-99015507.json.gz` (1,323,549 bytes, 3,420 battles), named
by a new `units-db.json`. The order-of-battle database is unchanged.
`units-db-7f1b1f542c39.json.gz` stays on R2 for the v1.75 rollback.

**What this does to old links.** With the year pinned, 40 sheets against v1.75
kept their war on 33 of 40; all 24 from 3060 on held.

*Measured on the byte-identical file, with the data files served beside it:*
four data requests on a cold load and still four after five sheets; 414 crews on
40 sheets, none empty; 0 page errors. With v1.75's manifest the page runs on
v1.75's data; with none, the export reads *"Cannot export: database did not
load"*. Same seed twice from cold is identical, and the button row holds at
1180, 768 and 390px.

---

## v1.75 — Tactical Scenario Simulator · 29 Oct 2026

7,620,780 bytes · `ae4775a2ba6031c5782a057623d773e2`
Rollback: v1.74, `6fab1fa6f9158f1dfd122526df4eda54`, with v1.74's `units-db.json`

1. **A bigger record**: 3,425 recorded battles (3,016 in v1.74), across every
   era; mutinies, risings and friendly fire recorded as such.
2. **The worlds**: cards for Terra and the key worlds, capitals by year,
   landmasses, places and their ground; the moons the record fights on.
3. **The ground**: the Glacier and Volcanic map packs, on by default; recorded
   fights lean toward maps with their feature; fewer deserts.
4. **The Locale box**: name a landmass, a place or a recorded battle site.
5. **Serials** on every sheet; "Enter a serial…" opens any of them.
6. **Operations**: a pinned operation names the banner; the notes flag
   coalition partners set against each other, forced incidents, and Clan
   worlds the Inner Sphere could not have known.
7. **Forces**: successor states, sides without worlds, outposts, occupation
   garrisons; formations print the rating they were drawn at.

**Data.** One new units database on R2, `units-db-7f1b1f542c39.json.gz`
(1,317,180 bytes, 3,425 battles), named by a new `units-db.json`. The
order-of-battle database is unchanged. `units-db-604edc968e3c.json.gz` stays on
R2 for the v1.74 rollback.

**What this does to old links.** With the year pinned, a v1.74 link drawn on
v1.74's data keeps its war and sides; on v1.75's data some draws land on the
new battles. Measured on 40 sheets against v1.74: the same war on 25 of 40.

*Measured on the byte-identical file, with the data files served beside it:*
four data requests on a cold load and still four after five sheets; 450 crews on
40 sheets, none empty; 0 page errors. With v1.74's manifest the page runs on
v1.74's data; with none, the export reads *"Cannot export: database did not
load"*. Same seed twice from cold is identical, and the button row holds at
1180, 768 and 390px.

---

## v1.74 — Tactical Scenario Simulator · 22 Oct 2026

7,058,127 bytes · `6fab1fa6f9158f1dfd122526df4eda54`
Rollback: v1.73, `222820e7ac7ff080c430a3088b6afb9e`, with v1.73's `units-db.json`

1. **The record's own commands can be pinned** in the force boxes: about 4,750
   regiments, Galaxies and companies, by their full names.
2. **Both pinned commands take the field**, and a pinned year stays pinned.
3. **Precentor clearance has command boxes**, and you can field a mercenary
   command of your own.
4. **Record fixes**: the Nova Cats in the Combine, the ComStar lists, the Kathil
   militia, Operation BULLDOG and the Tamar Pact.
5. **A power with no worlds in a year still fights its recorded battles.**

**Data.** One new units database on R2, `units-db-604edc968e3c.json.gz`
(1,209,037 bytes, 3,016 battles), named by a new `units-db.json`. The
order-of-battle database is unchanged. `units-db-e405f43d1233.json.gz` stays on
R2 for the v1.73 rollback.

**What this does to old links.** Nothing visible: with the year pinned, 40
sheets against v1.73 kept their belligerents and machines on 40 of 40.

*Measured on the byte-identical file, with the data files served beside it:*
four data requests on a cold load and still four after five sheets; 454 crews on
40 sheets, none empty; 0 page errors. With v1.73's manifest the page runs on
v1.73's data; with none, the export reads *"Cannot export: database did not
load"*. Same seed twice from cold is identical, and the button row holds at
1180, 768 and 390px.

---

## v1.73 — Tactical Scenario Simulator · 20 Oct 2026

7,022,818 bytes · `222820e7ac7ff080c430a3088b6afb9e`
Rollback: v1.72, `78e88af2d6d11bf3a2363154c24a3587`, with v1.72's `units-db.json`

1. **Every era of the record researched and re-checked**, Age of War to ilClan.
2. **Leaders**: a senior officer the record gives no 'Mech is fielded only where
   the book has them fighting in person.
3. **Fewer built-up boards.**
4. **Large forces**: company blocks, each with its own command formation; sides
   named by their formations; command 'Mechs.
5. **The League's Hammer and Anvil lances**, in pairs.
6. **The Era box** takes an era, a year, a war or a campaign.
7. **Precentor clearance.**
8. **The Exodus road**, and Regulus after the Night of Fire.

**Data.** One new units database on R2, `units-db-e405f43d1233.json.gz`
(1,209,435 bytes, 3,015 battles), named by a new `units-db.json`. The
order-of-battle database is unchanged. `units-db-22af1e39a91c.json.gz` stays on
R2 for the v1.72 rollback.

**What this does to old links.** The record changed (532 records out, 422 new),
so most links draw differently. With the year pinned, 40 sheets against v1.72:
mission identical on 40, belligerents on 23, machines on 1.

*Measured on the byte-identical file, with the data files served beside it:*
four data requests on a cold load and still four after five sheets; 454 crews on
40 sheets, none empty; 0 page errors; free draws graded A on 20 of 20. With
v1.72's manifest the page runs on v1.72's data; with none, the export reads
*"Cannot export: database did not load"*. Same seed twice from cold is
identical, and the button row holds at 1180, 768 and 390px.

---

## v1.72 — Tactical Scenario Simulator · 11 Oct 2026

6,847,678 bytes · `78e88af2d6d11bf3a2363154c24a3587`
Rollback: v1.71, `7e6b9d1dcaa627707d4acbfb77046091`, with v1.71's `units-db.json`

1. **The page title** names the exercise and its FWCX code.
2. **The Aurigan Civil War**, with Mario's summaries.
3. **Battle corrections** from the Battle Studio: some 200 records re-tagged,
   duplicates merged, sites, worlds, years and sides corrected.
4. **Recorded Keshiks** field at their record rating, with Bloodnames.
5. **34 named campaigns and battles** in the war line, and Operation CLARITY.
6. **Elite-rated warriors** have Elite skills.
7. **Rank and command**: rulers and Khans lead at the size of their recorded
   command.
8. **Sub-units are named sub-unit first**, and duplicates are merged.
9. **Exclusive and long-term mercenary contracts** print as such.
10. **One-sided records are drawn**, graded A−, and Stein's Folly carries both
    sides.
11. **Grade A splits** into "an alternative version" and "loosely based", with
    an Align to records button in Adept mode.
12. **False flags** draw the 'Mechs of the power they copy.
13. **Time of day and gravity** follow the record.
14. **73 more named people** fielded.

**Data.** One new units database on R2, `units-db-22af1e39a91c.json.gz`
(1,084,495 bytes), named by a new `units-db.json`. The order-of-battle database
is unchanged. `units-db-11e63ab2cb78.json.gz` stays on R2 for the v1.71 rollback.

**What this does to old links.** With the year pinned, 32 sheets against v1.71
in 3052–3075: title and mission identical on 32, belligerents on 26, machines on
19. **In 3025 the Aurigan Civil War takes 13 of 24 free draws** (v1.71: none),
by Mario's ruling A25.

*Measured on the byte-identical file, with the data files served beside it:*
four data requests on a cold load and still four after five sheets; 470 crews on
40 sheets, none empty; 0 page errors. With v1.71's manifest the page runs on
v1.71's data; with none, the export reads *"Cannot export: database did not
load"*. Same seed twice from cold is identical on four seeds, and the button row
holds at 1180, 768 and 390px.

---

## v1.71 — Tactical Scenario Simulator · 7 Oct 2026

6,785,554 bytes · `7e6b9d1dcaa627707d4acbfb77046091`
Rollback: v1.7, `15fb61897324556e5007e0df9007eeae`, with v1.7's `units-db.json`

1. **Pinned commands are fielded or refused**, never swapped for another;
   brigades are known by their regiments.
2. **The FedCom civil war**: neutral regiments are named in the briefing; three
   Allied defenders corrected.
3. **The ground and weather clauses** no longer repeat each other.
4. **Recorded battles favour the closer matches** — more A+ and A, fewer A−.
5. **Ranks, ratings and names**: named people take their seats more cleanly,
   quality words follow the crews as seated, Star League-in-Exile Royal
   divisions fight Elite, and the Knights of the Inner Sphere carry their record
   ratings.
6. **Uprisings name the power they rise against**, unless the record names a
   specific garrison.
7. **Small fixes**: the re-roll buttons, the year and era boxes, and the export
   label when the databases did not load.

**Data.** One new units database on R2, `units-db-11e63ab2cb78.json.gz`
(1,068,386 bytes), named by a new `units-db.json`. The order-of-battle database
is unchanged. `units-db-12320e8e45ee.json.gz` stays on R2 for the v1.7 rollback.

**What this does to old links.** Links from v1.7 draw a different sheet on most
recorded-battle seeds. With the year pinned, 40 sheets against v1.7: title and
mission identical on 40, belligerents on 31, the machines on 22.

*Measured on the byte-identical file, with the data files served beside it:*
four data requests on a cold load and still four after five sheets; 468 crews on
40 sheets, none empty; 0 page errors. The Kell Hounds sheet
(`blue=PIR&seed=932093679`) now lists Lieutenant Colonel Patrick Kell first, as
CO. Without the databases the exports now read *"Cannot export: database did
not load"*; with v1.7's units manifest the page runs on v1.7's data. Same seed
twice from cold is identical on four seeds, and the button row holds at 1180,
768 and 390px.

---

## v1.7 — Tactical Scenario Simulator · 7 Oct 2026

6,736,917 bytes · `15fb61897324556e5007e0df9007eeae`
Rollback: v1.65, `840c78b3b50ef8275f294fbb0ef9383f`

**The historical record, named units and the sky.**

1. **Every exercise is matched to the record.** The Archivist's notes grade how
   closely a free roll follows a recorded battle, A+ to E, citing the sourcebook
   and page.
2. **Named units and people from the record** take the field with their
   commanders, ranks, rides and ratings.
3. **More kinds of war**: hired commands and their employers, false flags,
   pirates, independents and militias, the Ronin and uprisings.
4. **Refusals.** When the pins cannot be met, an F note says why and what to
   unpin.
5. **A new button bar** — New, All, Acolyte and Adept, Share, Settings — and the
   Precentor Martial's Notes.
6. **Climate and light**: fights favour settled ground, and the sun follows
   latitude, tilt and season.
7. **Names**: Clan Bloodnames by rank and holdings, and people under the name
   they bore that year.

**Data now updates independently of the page.** The simulator reads two
manifests on `archive.highexplosive.net` — `units-db.json` and `oob-db.json` —
and takes each database's file name, length and hash from them:
`units-db-12320e8e45ee.json.gz` (1,068,406 bytes) and
`oob-db-15314060cf29.json.gz` (4,329,709 bytes). `oob-db-v1.json.gz` stays on
the archive for the v1.65 rollback.

**What this does to old links.** Links from v1.65 and earlier draw different
sheets: with the year pinned, belligerents and ground matched on 0 of 40.

*Measured on the byte-identical file, with the four data files served beside it:*
four data requests on a cold load and still four after five sheets; the builder
ran on every force, 465 crews and none empty; 0 page errors on 40 sheets; the
Archivist's notes print on every sheet sampled (A+, A, A−). The same seed twice
from cold is identical, the button row holds at 1180, 768 and 390px with no
horizontal scroll, and entry-edge agreement holds. **Without the data files the
page still generates, with no page errors, but the MegaMek `.mms` and `.mul`
exports are disabled** — so the databases go up before the page.

---

## v1.65 — Tactical Scenario Simulator · 25 Sep 2026

4,998,064 bytes · `840c78b3b50ef8275f294fbb0ef9383f`
Rollback: v1.64, `709c92a7ce641841ec59e330288e9097`

**Ranks that tell a story, the seam fixes, and the command element in the
blurb.** Nine rounds.

1. **The commanding officer is found by rank, then level**, and listed first.
2. **Seam half-hexes keep their hand-set elevation**, a padding dash in a road
   string no longer blanks the hex, and a half-road joins across the seam.
3. **Draconis Combine ranks** follow his rulings: *Sho-ko* at rung 1 from 3031,
   *Sergeant Major* before it, and every non-command lance of three or more is
   2-1-0-0. The Alliance of Border Worlds follows.
4. **ComStar and Word of Blake** line seats draw a career from their own skill,
   and formation leaders take a flat numeral. A Command Level II heads a Level
   III, IV or V.
5. **Military Base #1 and #2 are un-crossed** to match the physical Map Set 7
   sheets.
6. **The command element reaches the blurb** at battalion level and above, in
   gender-neutral prose — *"The Kuritan regiment's commander, Tai-sa Aldi
   Bajrami, has come forward in person, with their command lance and a ranger
   lance."*

**What this does to old links.** With the year pinned, the opening, ground,
belligerents, mission and title are identical on 40 of 40 against v1.64, and
the machines on 30 of 40. Sheets with a ComStar, Word of Blake or Combine side
draw differently, and any sheet on a Military Base board shows the other board.

*Measured on the byte-identical file, against v1.64:* the data diff is the new
HQ blurb table, the Combine and ComStar rank tables, and exactly the two
Military Base face rows. The builder ran on every force, 368 crews and none
empty, and no briefing in 136 uses a gendered pronoun. The handover says the
command element stays off mercenary sheets; one hired side measured carries it
(`year=3030&scale=6&seed=586658`). **The Annex B plate changes on
23 of 40 sheets, and every changed element sits on a board's north half-row,
bar one on the row below it** — consistent with the seam rounds.

Entry-edge agreement holds, sticky row 67px at 1180, 768 and 390px, no
horizontal scroll, no page errors, and the same seed twice from cold is
identical. The sidecar is unchanged — one request on a cold load, still one
after five sheets.

---

## v1.64 — Tactical Scenario Simulator · 24 Sep 2026

4,965,882 bytes · `709c92a7ce641841ec59e330288e9097`
Rollback: v1.63, `057887bb46770d9968a30e7154c4b917`

**The Periphery, the rank ladders, and the century.** Seven rounds.

1. **Officers' ranks are rebuilt on six rulings** rather than read off the
   echelon's English name. A command element climbs, a group short of its own
   nominal drops, a bid-down Star is not an attrited one, and the force's
   commander is the most senior officer present. Every ladder runs to five rungs,
   the Capellan ladder splits at Xin Sheng in 3060, and forty-four factions carry a
   rank culture of their own. *MechWarrior* as the commander of an Inner Sphere
   force all but disappears, and a Colonel is reachable for the first time.
2. **The Marian Hegemony** takes its ladder from *Field Manual: Periphery* —
   *Legionnaire, Legionnaire, Centurion, Principes, Legatus, Prefect*, with no NCO
   rung — and builds in **centuries of five**.
3. **The briefing names the echelon that is actually present.** Three full-ish
   lances are *a company*, two Stars *a Binary*, two centuries *a maniple*; 4+3+3 is
   *an understrength company*, and 5+5 is *two lances*, because nothing in the
   Inner Sphere ladder is eight machines. The order of battle still names every
   formation separately. Capitalisation follows nine sourcebooks: *lance, company,
   century, maniple* in lower case, *Star, Binary, Trinary, Cluster, Galaxy*
   capitalised.
4. **The Rim Worlds theatre reaches the sheet**, as the Amaris Empire, after a
   liveness gate that MekHQ does not apply was removed and the Republic's end date
   corrected to 2779. The venue note no longer contradicts the belligerents.
5. **Paved half-hexes stay paved.** A half-hex with no hand-set data was being
   given clear ground even on paved boards.

**What this does to old links.** A link that draws its own year produces a
different exercise. **A link with the year pinned keeps its world, its
belligerents, its mission, its ground and its name — measured identical on 20 of
20 — but its forces change: the machines were identical on only 3 of 20**, as the
new rank draws move everything after them in the stream.

*Measured on the byte-identical file, against v1.63:* the Marian ladder is
exactly as ruled; the echelon nouns appear as specified — *"Star Captain Elidah's
bid-down Binary"*, *"Chu-i Laney Ito's understrength company"*; the builder ran on
every force, 316 crews and none empty. With the year pinned, the battlefield-layout
diagram is untouched on 22 of 22 and the Annex B plate changes on one, where a
single north half-hex goes from sand to pavement and nothing else moves.

Entry-edge agreement holds, sticky row 67px at 1180, 768 and 390px, no horizontal
scroll, no page errors, and the same seed twice from cold is identical. The
sidecar is unchanged — one request on a cold load, still one after five sheets.

---

## v1.63 — Tactical Scenario Simulator · 23 Sep 2026

4,936,146 bytes · `057887bb46770d9968a30e7154c4b917`
Rollback: v1.62, `633e1b9e2547677b6697db5350dec95d`

**Two prose rounds and one renderer fix.**

1. **The world card says whose flag it is.** A new token resolves to the holder's
   adjective where the naming system has one — *"It has flown the Kuritan flag"* —
   and falls back to *"their"* where it does not. Two qualifiers now follow the
   objective they qualify instead of preceding it, the Objective Raid night
   override is cut to one sentence, and *"No other flag has ever flown over it"*
   no longer repeats the line above it. The holding clause is rewritten to *"Since
   it was settled, it has been held by …"*.
2. **The seam half-hex takes the right ink.** Where two mapsheets meet, the shared
   north half-hex was drawn as **one unclipped hex in the left sheet's colour**
   whenever both halves carried the same ground — so a grassland sheet's green ran
   across the seam onto a desert one. The gate now tests the ink as well as the
   data. A road-exit inference at the same half-hex could also point into the
   neighbouring sheet.

*Measured on the byte-identical file, against v1.62 on the same seeds:* the world
card moves on **30 of 40** sheets, *"their flag"* goes **3 to 0** and *"has flown
the <adjective> flag"* **0 to 3**, *"No other flag has ever flown over it"* **6 to
0**, and the new holding clause appears on 4. The exercise paragraph is untouched
on all 40.

**The seam fix, isolated:** the Annex B deployment plate changes on **4 of 22**
sheets, and on each the node count rises by exactly one or two — one seam half-hex
that had been a single unclipped hex is now the two clipped halves it should
always have been. The battlefield-layout diagram is untouched on **34 of 34**,
single-sheet and multi-sheet alike.

Entry-edge agreement 0 of 10. Sticky row 67px resting and held at 1180, 768 and
390px, no horizontal scroll, no page errors. Same seed twice from cold:
identical. The sidecar is unchanged — one request on a cold load, still one after
five sheets; no fallback note; both annexes drawing. The export files are
byte-identical to v1.62.

---

## v1.62 — Tactical Scenario Simulator · 22 Sep 2026

4,930,306 bytes · `633e1b9e2547677b6697db5350dec95d`
Rollback: v1.61, `ee7e77db881949d940c5fdab74cb02ec`

**One change: how a force is divided into formations.** Twelve Kurita machines
were coming out as two reinforced lances where they should have been three full
ones.

One rule generates every row and there are no exceptions: of the ways a total can
be split, take the one whose groups sit closest to nominal strength in total,
breaking ties on the most full formations and then the fewest groups. Three
consequences worth naming:

1. **Twelve lance machines are 4+4+4**, and the reinforced size is reserved for a
   lone formation.
2. **The parity set carries the role** — Ambush the attacker, Extraction and Steel
   Rain the defender — which a mission-only list could not, and it reaches the
   Waves complication, which it could not at all.
3. **Waves deploys half the formations, rounding down.** It had been deploying the
   first group and withholding every other, which was right at two and three and
   wrong from four up.

The table is data, in `data/oob/shape.json`, every row generated and none typed.

**What this does to old links: a v1.61 link keeps its world, its year, its
mission and its ground, and its forces change.** Measured on 39 sheets carried
across, the ground sentence is **identical on 39 of 39** and the world card on
**39 of 39** — the board draw sits earlier in the random stream than the force
draw — while the crews differ on almost all of them. Twelve-machine lance forces
came out **4+4+4** on every instance in the sample.

**The diagram is not touched:** 20 battlefield plates compared with generated ids
normalised — **0 differ**, which is the same fact their battery measures as an
unchanged plate hash.

**One known residual, theirs and documented rather than found:** seed `1266222`
builds a lance force of ten that reads 6+4, which the table forbids. The table
governs the plan; that sheet planned a larger force, the budget bought ten, and
the first group arrived at its planned six. It reproduces exactly as described.
Re-slicing once the delivered count is known is a round of its own.

Entry-edge agreement 0 of 10. Sticky row 67px resting and held at 1180, 768 and
390px, no horizontal scroll, no page errors. Same seed twice from cold:
identical. The sidecar is unchanged — one request on a cold load, still one after
five sheets; no fallback note; both annexes drawing.

---

## v1.61 — Tactical Scenario Simulator · 21 Sep 2026

4,919,078 bytes · `ee7e77db881949d940c5fdab74cb02ec`
Rollback: v1.6, `fd59eb6b13281af90e455caed0915a63`

**Two prose fixes. Nothing about the page, the exports, the plates or the draw
changes.**

1. **The Clan size word reaches the prose.** A sheet could print **Bid-down** in
   the order of battle three inches under *"an understrength assault Star"* — the
   label was corrected in the band on 16 September and the paragraph takes its
   size words from a different string. One string now feeds the fielding
   sentence, the meeting sentence, the pay clause and the deployment line alike.
   Inner Sphere and ComStar forces keep *understrength*: neither bids.
2. **The tail ladder had a second caller it never knew about.** Where exactly one
   side is a hired command the sentence a reader sees is the pay clause, not the
   meeting sentence — the same shape, the same claim, and no slot for the tail, so
   the tail never printed there at all. The ladder is one function with two
   callers now, and the pay clause gains the whole ladder rather than one rung: a
   hired sheet can say a side has older machines or came off a garrison posting,
   which was always true of it and never said.

*Measured on the byte-identical file, against v1.6 on the same seeds:* of 46
sheets, **8 paragraphs differ and every one is classified** — 4 are the size-word
substitution and 4 are a tail insertion, with nothing unexplained. The
substitution is exact: *understrength* before a Clan formation goes **4 to 0**,
*bid-down* **0 to 4**, and 11 occurrences of *understrength* before a Lance or
Level II are untouched. The tail changes are **pure insertion on 4 of 4** — no
word of the v1.6 paragraph removed.

**Nothing outside the paragraph moved, checked rather than taken:** across 34
sheets the order of battle, the formation lines and the world card are identical
on **34 of 34**, and 20 battlefield plates compared with generated ids normalised
**0 differ**. The export chain still produces the same three files with the same
names.

Entry-edge agreement 0 of 10. Sticky row 67px resting and held at 1180, 768 and
390px, no horizontal scroll, no page errors. Same seed twice from cold:
identical. The sidecar is unchanged — one request on a cold load, still one after
five sheets; no fallback note; both annexes drawing.

---

## v1.6 — Tactical Scenario Simulator · 21 Sep 2026

4,917,213 bytes · `fd59eb6b13281af90e455caed0915a63`
Rollback: v1.55, `bbd62061c0593029354a6339fe70691e`

**The second digit. An exercise can now leave the page, and the prose has learned
what to call people.**

1. **Import and export.** An exercise leaves as a MegaMek V2 scenario and either
   force leaves as a unit list. A force can be imported from a `.mul` and is then
   locked, with a padlock on its own heading. The download control on the
   designator row does one thing — it downloads the scenario — and each force
   carries its own control on its heading, offering export, import and release.
   The files name themselves after what they hold:
   `FWCX-929114142 COMMANDO GREY.mms`, and
   `FWCX-929114142 - Clan Jade Falcon (Recon Star).mul`.
2. **A faction naming system.** A faction carries an ordered list of short forms
   per printed name and a resolver answers each slot's ask, so a paragraph that
   has already said *Clan Wolf* can later say *the Wolves*. First naming is
   measured rather than assumed: a faction whose full name is not yet in the
   paragraph gets the full name.
3. **A notable line per era**, the narrowest window winning, and a **two-formation
   plan tail** — where a side fields two formations the sentence says what the two
   are for together.
4. **Five smaller rulings**, including the Volcanic and Glacier map packs and the
   Fire and Ice battlemats now off by default, being the only default-on products
   with no board file behind any design.

*Measured on the byte-identical file:* the export binding holds end to end — the
Blue heading's control yields a `.mul` whose commander is the Blue force's own
lead machine and crew, the Red heading's the Red force's, and the scenario file
carries the serial and the exercise name. No new external dependency: one
`fetch` (the sidecar), five external URLs, none added; export and import are
`Blob` and `FileReader`, entirely local.

**Two things about this release are worth knowing before you share a link.**
The terrain clause moved: on 18 sheets carried over from v1.55, the world and the
opening sentence are identical on **18**, and the ground sentence differs on
**17**. On free draws the order of battle follows it on 5 of those 18. On a fully
pinned sheet — same faction, era, scale and map library — the forces are
**identical** and only the ground differs. So a v1.55 exercise link reproduces its
forces under v1.6 but not always its ground.

The `NAMING` switch restores **full names**, which is what its own code comment
says; it does not restore v1.55 prose, because the forces clause was rewritten
alongside it.

Sticky row 67px resting and held at 1180, 768 and 390px, no horizontal scroll, no
page errors. Entry-edge agreement 0 of 10. Same seed twice from cold: identical.
The sidecar is unchanged — one request on a cold load, still one after five
sheets; no fallback note; both annexes drawing.

---

## v1.55 — Tactical Scenario Simulator · 18 Sep 2026

4,766,346 bytes · `bbd62061c0593029354a6339fe70691e`
Rollback: v1.54, `706c889e8c475acbf9134f32c3976878`

**Three changes, all in the order of battle: how a force is sliced into
formations, what order those formations print in, and the Clans.**

1. **The split is drawn from the count actually delivered.** The shape was chosen
   before the machines were, and then overwritten twice — by the scorer and by
   delivery, where only 42.3% of forces arrived as the shape had planned. The
   slice is now re-cut once the real count is known, and each changed group draws
   its type from the machines actually in it. **Six machines splitting into two
   threes: 24% before, 71% after**, on identical seeds.
2. **A Command formation prints first and a Support formation last.** Display
   only — the builder is not told, and nothing about the force changes. Matching
   is on the exact formation name, because a substring test demoted every *Fire
   Support* lance, which is a combat role.
3. **The Keshik, and the availability rung becomes a per-formation fact.** A
   front-line Clan force's Command Formation is appointed Keshik on a 1-in-6; the
   appointment forces that formation to elite and draws its machines from the
   Keshik table, which is now reached only by appointment rather than by 8.2% of
   Clan forces. Four tags print on the formation line after the quality — KESHIK,
   SOLAHMA and PROVISIONAL GARRISON per formation, GARRISON per force:
   `Command Star · ELITE · KESHIK`.

*Measured on the byte-identical file, against v1.54 on identical seeds:* the
six-machine split goes **2 of 8 to 5 of 7**; **49 of 49** multi-formation bands
print in the specified order.

**The Clan change is contained, and this was checked against the cut it was made
on rather than taken:** of 38 non-Clan forces on sheets with no Clan force,
**0 differ**. The only non-Clan forces that move are on sheets that have a Clan
force, which share one random stream with it. 5 of 11 Clan forces differ.

**The builder ran on every force, checked directly.** The order-of-battle builder
falls back to a legacy roster that carries no designation and no skill pair, and
that fallback is caught, so a zero page-error count does not prove the builder
ran. Across 52 forces and 230 crews: **0 crews with an empty designation or skill
pair, 0 forces on the legacy roster**, Clan forces included.

**The diagram is not touched:** 20 battlefield plates compared between the builds
with generated ids normalised — **0 differ**. Entry-edge agreement holds at 0 of
10. The button row is 67px resting and held at 1280, 768 and 390px with no
horizontal scroll and no page errors. Same seed twice from cold: identical.

The sidecar is unchanged — same URL, same expected length and hash. One request
on a cold load, still one after five sheets; no fallback note; both annexes
drawing; no JavaScript errors.

---

## v1.54 — Tactical Scenario Simulator · 18 Sep 2026

4,737,978 bytes · `706c889e8c475acbf9134f32c3976878`
Rollback: v1.53, `dedd739537ab71a63809c974dcd4fbf9`

**The quality label was being read off the wrong table, and the order of battle
now looks like two forces rather than four lances.**

1. **The formation rating is derived correctly.** Lances of 4/4s and 4/5s were
   reading VETERAN and lances of 3/3s and 3/4s were reading ELITE: the formation's
   average was compared against the round-110 *aiming* medians, which sit between
   the rungs by construction, rather than against the four bands' own BV
   multipliers. The rule is now thresholds rather than nearest rung — worse than a
   4/5 average reads green, better than a 3/4 average reads elite, the middle
   splits at the midpoint, and the average is the mean. **The employer's liaison
   officer is out of that average**: he carries no gunnery and no piloting, so he
   was contributing a fallback of 1 and dragging every hired command down.
2. **Every exception note speaks in the College's voice.** Twenty-three strings.
   His own example, *"complication pin kept, condition pin dropped"*, now reads
   *"the exercise keeps the complication and drops the condition"*. Two notes lost
   a second line that only echoed the first.
3. **The button row holds at the top of the window.** A sentinel and an
   IntersectionObserver give it a rule and a soft shadow when it holds; both are
   paint-only, because changing a sticky element's height would reflow the page
   under a reader mid-scroll.
4. **The order of battle reads as two forces.** Force-to-force was no further
   apart than formation-to-formation, so the band read as a flat list. Each force
   name now carries a hairline rule, and the gap above it is wider than the gap
   between its own formations.
5. **The rating tag moved into the roster grid** and lost its box. Four badges
   used to sit at four different horizontal positions in three different widths;
   the tag now shares a column with the skill pairs, so it aligns to them by
   construction at every width and in print. All one grey.

*Measured on the byte-identical file, against v1.53 on 30 seeds including pinned
era, scale, mission and condition:* **the briefing paragraph differs on 0, and the
order of battle — every formation, every roster, every crew's gunnery and
piloting — differs on 0** once the rating word is set aside. The builder is
untouched; only the label and the layout moved. The rating changed on 20 of those
30 sheets.

**The new rating rule, checked against the page's own table rather than taken:**
the two cuts are read off `quality.levels` — regular 4/5 at 1.00, veteran 3/4 at
1.32, midpoint 1.16 — and across 36 formations the printed band matches the rule
on **36 of 36**. Both squeezed bands are back: green and elite both appear.

Measured layout: the button row is **67px resting and held** at 1280, 768 and
390px, holds at the top of the window, with no horizontal scroll and no page
errors at any width. Force-to-force spacing is **20px** against **9px** between
formations, with a 1px rule under each force name. The four rating tags' right
edges span **8px**, against **134px** on v1.53, in one grey with no border.

**The diagram is not touched:** 20 battlefield plates compared between the builds
with generated ids normalised — **0 differ**. Entry-edge agreement holds at 0 of
10. Same seed twice from cold: identical.

The sidecar is unchanged — same URL, same expected length and hash. One request
on a cold load, still one after five sheets; no fallback note; both annexes
drawing; no JavaScript errors.

---

## v1.53 — Tactical Scenario Simulator · 17 Sep 2026

4,716,548 bytes · `dedd739537ab71a63809c974dcd4fbf9`
Rollback: v1.52, `ad0c3bb44dee21fc7de288ba528b4094`

**Six of the day's rulings, and four of them are the order of battle learning to
speak per formation rather than per side.**

1. **The deployment line sits under its formation heading.** It used to be
   hoisted to the side and printed once wherever every formation entered the same
   way. Its position now carries meaning, and on a contracted side it no longer
   lands between the command's heading and the liaison's.
2. **Steel Rain splits by formation.** A side of two lances printed *"two on turn
   one and two on turn two"* twice, each lance halving itself. One lance now drops
   on turn one and the other on turn two. Ambush and Extraction have worked this
   way since rounds 41e and 48D.
3. **Waves splits between formations too** — one formation *"from the [edge],
   turn one"*, the other *"from the [edge], withheld"*. A lone formation is
   unchanged and still withholds half of itself, which is round 39b and stands.
4. **Focal Point's sentence pluralises where the diagram draws two objective
   markers**: *"Two positions in the centre decide it."*
5. **The liaison line breathes.** 9px under it, the sheet's own block-boundary
   gap, so the command's heading ends before its first formation begins.
6. **Both "no detailed records" notes move to the Instructor's notes**, numbered,
   with their tags on the things they are about — `[1]` on the Order of battle
   heading and `[2]` after the independent-command line. They were loose
   paragraphs inside the Order of Battle band.

*Measured on the byte-identical file, against v1.52 on the same seeds:* **12 of
14 sheets are identical**, and the two that differ do so only by the note
relocation and one hoisted deployment line. Before and after, same seed each
time: Steel Rain at scale 4 seed `1373210` goes from the halving line printed
twice to *"on turn one"* / *"on turn two"*; Waves at scale 4 seed `2369094` from
four *"two … on turn one, two to follow"* lines to *"turn one"* / *"withheld"*
per formation, while a lone formation at scale 1 is untouched; seed `14129077`
from *"One position in the centre decides it."* to *"Two positions…"*; the
liaison line's measured gap from 1px to 9px.

**The diagram is not touched, checked rather than taken:** 20 battlefield plates
compared between the two builds with generated ids normalised — **0 differ**.
Entry-edge agreement carried from v1.51 at 0 disagreements of 10. Same seed twice
from cold: identical.

The sidecar is unchanged — same URL, same expected length and hash. One request
on a cold load, still one after five sheets; no fallback note; both annexes
drawing; no JavaScript errors.

---

## v1.52 — Tactical Scenario Simulator · 17 Sep 2026

4,707,669 bytes · `ad0c3bb44dee21fc7de288ba528b4094`
Rollback: v1.51, `60490df28029747c887250c9082cfac2`

**Three rulings from 17 Sep, and one of them reverses an older one.**

1. **The Setup card prints the temperature the dice gave.** Where the roll asks
   for a level the ground cannot reach, the card used to print the local maximum;
   it now prints the rolled level, and the footnote carries the reconciliation.
   This reverses an earlier ruling, on the grounds that substituting the local
   maximum contradicted the *respect the rolled exercise* principle. The level
   the ground can actually show is still what every temperature claim downstream
   is built from — the tool still does not assert a reading it cannot produce.
2. **That footnote is one sentence.** It read *"No ground here reaches Extreme
   Heat 3. The exercise is played at Extreme Heat 2."* and now reads *"The
   exercise requires Extreme Heat 3; the most this ground can reach is Extreme
   Heat 2."*
3. **The employer's liaison officer is named on the sheet.** He has been attached
   to every contracted sheet since round 38, carrying the employer's rank and the
   employer's faction rather than the mercenary's, and round 40 took him off the
   roster. A diegetic line under the independent-command line now puts him where
   the roster is not: *Liaison officer recorded as [rank] [name]*.

*Measured on the byte-identical file, against v1.51 on the same seeds:* **19 of
20 sheets are identical**, and the twentieth differs by exactly the new liaison
line. On the two divergent-temperature sheets, v1.51 printed `Extreme Heat 1`
with a two-sentence footnote and v1.52 prints `Extreme Heat 3` with the single
sentence. The same seed generated twice from cold is identical.

v1.51's fix is carried: **0 disagreements of 10 sheets** between the plate's
home-edge strips and the order of battle's entry line, matching v1.51 exactly.

The sidecar is untouched — same URL, same expected length and hash. One request
on a cold load, still one after five sheets; no fallback note on any of them;
both annexes drawing; no JavaScript errors.

---

## v1.51 — Tactical Scenario Simulator · 17 Sep 2026

4,703,951 bytes · `60490df28029747c887250c9082cfac2`
Rollback: v1.5, `a3ec6de94259d2caeb81a05550beda71`

**One fault. The entry edge now follows the slot, not the tactical role.**

The rule has been settled since round 47Z — the role follows `roleInvert`, the
edge stays with the slot — and the battlefield plate always implemented it. The
order of battle's entry line and the briefing paragraph both derived the edge
from the role letter instead, so on every sheet where the attacker sat in the
second box, the picture and the prose disagreed: the diagram showed a force
entering from the south while the text sent it in from the north. One function
now, read by all three.

*Measured on both builds, reading the home-edge strip colours out of the diagram
and the entry line out of the order of battle:* **the live v1.5 disagrees with
its own plate on 5 of 10 sheets; v1.51 on 0 of 10.** The reported case, seed
`72756687`, is one of the five — the plate marks north for side one, and v1.5's
order of battle sends the Federated Suns in from the south.

The sidecar is unchanged and the page's expected length and hash still match the
file on R2. One request on a cold load, still one after five sheets; no fallback
note on any of them; both annexes drawing; no JavaScript errors.

---

## v1.5 — Tactical Scenario Simulator · 16 Sep 2026

4,702,523 bytes · `a3ec6de94259d2caeb81a05550beda71`
Rollback: v1.44, `85b7ae2532912285d65485b9a763eda0`

**The order of battle is drawn from real machines.** This is the first release
that fetches anything at runtime: `oob-db-v1.json.gz` on
`archive.highexplosive.net` — 4,187,958 bytes, sha256 `e4ba1b45…7fbd59`, 10,988
units and 145 availability slices. The page carries the expected length and hash
and treats a mismatch as unreachable.

1. **A full pre-release review** — 48 items answered, 21 built. Focus restored to
   the button, the failure card offering only pins actually set, the year capped
   at 3200, achieved BV beside each side, `aria-labelledby` on the form, a gold
   focus ring, West/Centre/East on the battlefield caption, the exercise title as
   an `h2`, and the order of battle reading blue then red on every sheet.
2. **Per-formation quality skew.** Each formation draws its own quality from the
   side's table, so a command lance leans veteran and a support lance the other
   way: a green command lance is 0.8% against 5.0% for an ordinary battle lance,
   over 2,600 front-line forces.
3. **The crew quality band is derived from the crews**, per formation, rather
   than from the draw — a lance of 3/4s and 4/3s no longer reads as Regular.
4. **The even split**, rank floors, a Level II being six machines and labelled
   Understrength when short, and R9's spend relief for a Clan force that cannot
   spend 90% of its ceiling.
5. **The LosTech era is fixed** — it dated every exercise 3014 and never came up
   on a free draw; it now spans 2904–3018.
6. **Printing from dark mode** no longer puts pale tints on white paper.

**The fallback is real, and measured rather than asserted.** Served from an
origin the archive's CORS policy does not allow, the sidecar fetch fails and the
page degrades exactly as designed: six sheets generated, the order of battle
present, both annexes drawing (Annex B 2,468 nodes, Annex C 1,964), and the
diegetic note — *"Detailed strength records could not be reconstructed for this
engagement"* — on the sheet. No JavaScript errors; the only console output is the
failed request itself.

---

## v1.44 — Tactical Scenario Simulator · 13 Sep 2026

4,224,211 bytes · `85b7ae2532912285d65485b9a763eda0`
Rollback: v1.43, `6160b472619c833aae8af728b3c64fd1`

**The Third Succession War is on the sheet, the sentence that hid it is fixed,
and Annex C gained a hover reach.**

1. **149 years with no war on the sheet.** Between the Second Succession War
   ending 2864 and the Fourth beginning 3028 the war table carried no
   House-vs-House entry at all, so every Succession-era exercise told a reader
   there was no war — while the tool's own planet record carried 936 changes of
   ownership across the same span.
2. **The missing rows were not a bug in the source.** The table is built from
   MekHQ's `factionhints.xml`, which exists to compute *probabilities of
   conflict*: `<war>` marks **limited periods of intense fighting**. It is a rate
   modifier for a contract generator, not a chronicle. The Third Succession War
   is 159 years of low-intensity border raiding — MekHQ's baseline — so marking
   it would double a rate already normal.
3. **So the sentence was fixed as well as the rows**, and that half matters more:
   *"No recorded war between them in 3059"* asserted something the source cannot
   support in any year. It now reads *"No war between them is named in the record
   for 3059."* *Verified on live sheets:* the retired wording renders on none of
   120 seeds.
4. **Ten data corrections, nine of them upstream faults in MekHQ's file** — the
   Fourth Succession War dated 3026 against canon's 3028, a Capellan war with no
   Capellan in it, and two `Combine-Ghost Bear War` rows that are really the
   Hell's Horses raids wearing a borrowed label.
5. **Annex C: hovering a system draws its one-jump reach** — a dashed 30 ly
   circle and faint lines to every system inside it — and a route stop's ring now
   always contains a dot in the colour that system would carry off the route, so
   the ring says whose journey it is and the dot says whose ground it stopped on.
6. **Nothing the plate draws leaves the plate.** A system whose coordinates fall
   on the window's own edge used to straddle the frame, and a 30 ly circle
   centred near an edge spilled much further. One clip rect per panel now wraps
   everything inside the frame and nothing outside it. *Verified by rendered
   pixels, not by inspection:* with a hover circle active on a star sitting
   **0 px** from the frame, the 12 px bands immediately outside all four edges
   contain **zero** non-background pixels.
7. **A pre-existing fault, older than the hover:** `<text>` labels are painted
   after the marks, so a label crossing a star took the pointer and the star
   answered nothing. Labels now give up the pointer — this affected Annex B too.

**The exercise moves on some seeds, and only where it was sitting on a wrong date
or a wrong belligerent.** *Measured over 120 free seeds against the live v1.43:*
world, year, mission and boards identical on **113 of 120 (94%)**, matching the
283 of 300 measured upstream. **Pinned** draws move further: narrowing the year
window to the intersection of both sides' lifespans reshuffles the pick even
where the old year was legal.

*Cut five times under this number.* The figures above are the round-94 cut, the
only one that shipped; four superseded cuts sit beside it in `Release/` and were
never live.

---

## v1.43 — Tactical Scenario Simulator · 12 Sep 2026

4,205,481 bytes · `6160b472619c833aae8af728b3c64fd1`
Rollback: v1.41, `bfbe7ff42675dc19f95f011abeaef3bc`

A **Print** button in the form's button row, and three fixes. **v1.42 carries the
same first two fixes and was withdrawn before it shipped** — its print built an
annex only if that annex's dialogue happened to be open, so printing a freshly
generated sheet produced no plates at all. Nothing carrying `v1.42` was ever
live.

1. **Both annexes now print, always.** They are built at print time from the
   exercise itself, through the same two builders the dialogues use, with no
   dialogue involved. *Verified through a real print rather than by calling the
   builder:* with **no dialogue ever opened**, `beforeprint` fires once and the
   `#printannex` container holds exactly two plates — Annex B at 1,198 SVG nodes
   and Annex C at 2,359 — and is removed afterwards. With a dialogue **open** at
   print time it still holds exactly two, and the document has **zero duplicate
   ids**, because each build stamps its patterns and clip paths with its own
   random suffix. Under print media `.actions` is `display:none`, so the button
   cannot print itself.
2. **The annex plates were destroyed below about 520px.** The 520px floor stays
   wherever it can be delivered; below that the centring box put the overflow
   where `scrollLeft` cannot reach. *Measured on both builds:* on the live v1.41
   the plate is 520px wide with its left edge at **−80px at 360, −65px at 390 and
   −20px at 480**, and the scroller reaches only 119, 105 and 61px — less than
   the overflow, so the cut part is genuinely unreachable. On v1.43 the plate
   fits: 282, 310 and 397px wide, left edge at 39–42px, nothing cut.
3. **Steel Rain was losing half the dropping side.** Identical arrival lines were
   collapsed by string identity, which is right for a direction and wrong for a
   count: two lances of four printed one line and four machines had no arrival
   turn. A line carrying a count is never collapsed now.

**The draw is untouched.** *Measured over 60 seeds against the live v1.41:*
battlefield row identical on **60 of 60**, world identical on **60 of 60**, and
exactly **one** Order of Battle changed — a Steel Rain sheet, which is fix 3
doing its work. The only other text that moves is the new Print button.

---

## v1.41 — Tactical Scenario Simulator · 12 Sep 2026

4,196,979 bytes · `bfbe7ff42675dc19f95f011abeaef3bc`
Rollback: v1.4, `3e80316c6d81daadbc6928d8ed7985bb`

Three fixes, no features.

1. **The battlefield caption was being cut off on phones.** The position word
   hangs out of the card on a negative left margin; the narrow-width query drops
   the gutter column that margin exists for, but the margin stayed — so the list
   sat 27px off the left edge of the page, where the document does not scroll and
   the overhang is destroyed rather than merely offscreen. `Map Pack: City`
   printed as `Pack: City`. *Measured on both builds, twelve sheets at each of
   320, 360, 390, 430 and 479px:* **v1.4 clipped 12 of 12 at every width, worst
   −27px; v1.41 clips 0 of 12 at every width.** The one item a reader would have
   noticed.
2. **One idiom per kind of absence in the World card.** HPG class printed `None`
   on some sheets and a bare em dash on others for what looked like the same
   absence. It now says **`None on record`** where there is no record and `None`
   where the fact is a known nil. No lone em-dash field values remain; every em
   dash still on a sheet is inside real prose.
3. **The third-party note named one holder where the record carries several.** On
   a jointly held world the note credited the first and dropped the rest, while
   the World card a hand's width below named them all. Both lines now come from
   the same two helpers.

**The draw is untouched** — a bookmark still resolves to the same exercise on the
same ground. *Measured over 60 seeds against the live v1.4:* battlefield row
identical on **60 of 60**, world identical on **60 of 60**. Twenty-two sheets
changed text, and every change is item 2 or item 3.

---

## v1.4 — Tactical Scenario Simulator · 11 Sep 2026

4,193,112 bytes · `3e80316c6d81daadbc6928d8ed7985bb`
Rollback: v1.33, `15b56986e019692a848b2ce9300184fc`

**Annex C, the jump plate** — the route a force flew to reach the exercise, on
every exercise, with its stops, its recharge days and its uncharted stretches, an
index of the Inner Sphere with the plate's own window marked, and a one-line
approach strip in the masthead that says the shape of the journey without being
opened. *Verified:* it draws on all twelve missions and on 30 of 30 free draws,
alongside Annex B.

Also in this release:

1. **The aimed board draw.** Boards are drawn toward the seam they will make and
   the whole field's order *and* rotation are solved together rather than greedily
   left to right. Two-board fields go from 7.2% poor seams to 0.6%, three-board
   from 15.6% to 4.8%, drawing the same 155 boards.
2. **The instructor's notes band**, with every note on the sheet rewritten into
   one sentence in the instructor's voice.
3. Sublevel contours on the deployment plate, and roads that infer their exits
   only inside their own mapsheet.
4. **A jump graph without 172 islands in it.** Components a hair over the 30-light-year
   jump are joined at the cost their own distance implies, which puts the Marian
   Hegemony, Nueva Castile, the Hanseatic League and the Fronc Reaches back on the
   map.

**Shared links.** The new draw changes which boards some exercises get, so a link
shared before this release can render a different battlefield. *Measured over 60
seeds against the live v1.33:* the battlefield row is identical on 44 and changed
on 16 — ten two-board fields, three three-board, one one-board, and two that were
two boards and are now one. **The world is identical on all 60**, so the exercise
itself does not move; only the ground does. Second release to do this, after
v1.32.

*Cut four times under this number.* The figures above are the round-81 cut, the
only one that shipped; three superseded cuts sit beside it in `Release/` and were
never live.

---

## v1.33 — Tactical Scenario Simulator · 9 Sep 2026

4,022,745 bytes · `15b56986e019692a848b2ce9300184fc`
Rollback: v1.32, `36f119ec71240681bc5cb2c94df31b34`

**The plate draws the printed sheet edge to edge.** Everything is in the drawing;
*measured against the live v1.32 over 70 seeds, the exercise text is identical on
all 70* — so unlike v1.32, this release moves no shared link.

1. **A mapsheet is seventeen hexes tall.** MegaMek stores a whole hex where the
   paper prints only the top half of one, so the south edge is trimmed: one clip
   rectangle, the printed sheet, cuts every hex, contour, road and overlay.
   *Measured:* the plate's height falls from 372 to 364 units.
2. **The north half row is drawn** — the half hexes above a pushed-down column,
   which two stacked sheets share and MegaMek stores in neither. Four rules
   supply them (road connector, river connector, both flankers paved or both
   water, then clear level 0) and 59 boards carry a row set by hand. Over the
   shelf, 1,686 north half hexes: the rules settle 13.5% and the floor takes the
   rest. *Measured:* hex count per plate rises from 1,107 to 1,140.
3. **A turned sheet uses its own real data at both edges.** A 180° turn maps
   printed column `c` to `16-c` and row `r` to `17-r`, and both preserve parity,
   so a cut column maps to a cut column: a turned sheet's north half row is its
   own stored row 17, and its trimmed south edge is the hand-set row 00 mirrored.
   Turned Archipelago 1's row 17 now reads identically to the same sheet upright.
4. **Roads join across the sheet's edge.** The no-exits inference stopped at the
   playable field, so column 01 could not see column 00. Six boards affected.
5. **A half-hex road with no exits recorded draws its road** — mask 0 means "work
   it out from the neighbours" everywhere else in the file and now means it here.
6. **The seam corner takes each half from its own sheet** whichever way either
   sheet is laid, including a middle piece with a seam on both sides.

*Known and accepted:* nine hand-set north rows carry a dash where a code belongs
and fall back to the rule; `16x17 Business District`'s terrain string is shifted
one place, so its north edge draws as pavement throughout. Two road stubs on
Corporate Campus reach a hexside and meet nothing, because that is what the data
says.

---

## v1.32 — Tactical Scenario Simulator · 9 Sep 2026

3,997,507 bytes · `36f119ec71240681bc5cb2c94df31b34`
Rollback: v1.31, `bf383da46714ff81a90e3cc4250b2765`

**Two different files carry the string `v1.32`.** The one above is what was
built, pushed and served. A later cut of the same number,
`e97b1a6d9848be25e183e905e1eb93c9` (3,999,814 bytes), was made after this one had
already shipped and **was never live**. If a rollback to v1.32 is ever needed it
is the md5 above, which is in this repo at the v1.32 commit.

**The deployment plate now draws the mapsheet as it is printed**, which is a
functional addition rather than a fix.

1. **The turned-sheet mirror.** A mapsheet laid 180° round was drawn as its
   *mirror*: a pushed-down column moves one row further under the turn,
   `r' = (h-1) - r - (c & 1)`, where a plain double reverse is a reflection.
   Every turned sheet on every plate was wrong before this.
2. **Column 00 exists again.** MegaMek keeps 16 columns per sheet — the 15
   playable ones and the east half column as its column 16 — and throws the west
   half column away. All 162 have been rebuilt: 41 lifted out of larger boards
   that embed the same sheet, 4 from a printed partner, 29 set by hand, the rest
   by rule. The rules agree with the 41 real ones on 97.4% of hexes.
3. **The seam is drawn as two halves.** Two sheets share their touching half
   hexes as one hex, now painted twice — once in each sheet's ink — with
   terrain, features, elevation and roads each following the half they belong
   to. A road runs across only when both sheets bring one to it.
4. **The two outer half columns are drawn**, so the plate is the whole printed
   sheet rather than the playable rectangle. *Measured* on seed `938109900`: the
   plate widens from 446 to 455 units and its hex count rises from 563 to 1,107.
5. **The knife-fight cut runs to the paper's edge**, because the cut takes paper
   out of play rather than hexes. Objective areas and deployment zones stop at
   the last playable hex, which is the opposite case.
6. **A road strip down column 00 or 16** is stored with no exits and was drawn as
   a comb of diagonal stubs. It now works its exits out from its neighbours.
7. Contours run against every half hex; Urban Sweep carries its footnote on every
   exercise; roads and pavement are told apart on the plate.
8. **The seam nudge — and this one is in the draw, not the plate.** Ignoring solo
   and no-info boards: on a 5+, force a perfect join; otherwise draw normally but
   redraw the first *poor* once. Over 1,721 scoreable two-sheet fields: perfect
   3.6% → 16.7%, good 59.8% → 72.1%, poor 36.6% → 11.2%. It takes its own RNG
   stream, and the board draw still takes exactly one number from the main stream
   in every branch.

Riding with this release, in `push.sh`: **the script now fetches `origin` and
fast-forwards to it before applying the bundle.** A release uploaded through
GitHub's web interface lands on `origin/main` and never reaches the Mac, so the
next bundle is built on a base that clone does not have and the push fails with
*"Repository lacks these prerequisite commits"*. That happened twice. It
fast-forwards only, so real divergence still stops rather than being papered over
with a merge.

**Shared links.** This release changes which boards some exercises draw, so a
link shared before it can render a different battlefield. *Measured over 150
seeds against v1.31, masthead excluded:* 111 identical, 39 changed — 34 of them
two-sheet fields, and five not. Of those five, all Urban Sweep, three changed the
boards drawn, including a **one-sheet** field. The exercise, world, year,
belligerents and mission are unaffected.

---

## v1.31 — Tactical Scenario Simulator · 8 Sep 2026

`657b115` · 3,928,830 bytes · `bf383da46714ff81a90e3cc4250b2765`
Rollback: v1.3, `f3158b809095a23870e0409251e48669`

Three fixes, no features. All three came out of the first day of v1.3 being live.

1. **The arrangement chooser refused 50 legal board pairs.** A special connector
   stranded at a seam was always rejected; it may now be *out of play* at an
   outside edge instead. **50 unarrangeable pairs of 8,911 → 0.** HPG
   Engineering + Seaport now comes out right-to-right with the Seaport turned.
   All four genuine feature pairs still join on their feature.
2. **General Melee's deployment zones were a hex out and asymmetric** — rows 7-8
   against 11-12. Now 6-7 and 11-12. *Verified live:* v1.3 placed them 8.45 and
   14.15 from the board's centre; v1.31 places them 14.15 either side. The
   rulebook's own parenthetical (07-08) does not survive its own arithmetic.
3. **A three-piece field could be unarrangeable and fall back to every piece
   unturned** — a plate that looks settled and is not. `arrangeChain` now
   backtracks and `orderField` reorders only when the field cannot otherwise be
   laid. *Verified live* on seed `18660042`: v1.3 lays Large Lakes #2 / AeroBase
   #2 / Scattered Woods and cannot arrange it; v1.31 lays Large Lakes #2 /
   Scattered Woods / AeroBase #2 and does.

Unchanged: head strings, both social cards, the three external URLs, and the
draw engine — 299 of 300 seeds byte-identical, the one difference being fix 3
doing its job.

Published through the GitHub web route.

---

## v1.3 — Tactical Scenario Simulator · 7 Sep 2026

`42651c2` · 3,921,683 bytes · `f3158b809095a23870e0409251e48669`
Rollback: v1.22, `536942d33a223e2c8cb9b1179b0aa68c`

**The deployment plate** — the first functional addition since v1.2.

1. **A hex-accurate map of the drawn battlefield**, opened from an eye on the
   Battlefield row: which pieces, which way round, and where every zone of the
   mission falls. Drawn from real MegaMek board data, inlined, so the dialogue
   draws with no fetch. That is where most of the quarter-megabyte went.
2. **Deterministic from the exercise serial**, so a shared URL always shows the
   same plate. It chooses rotation only; the draw engine is untouched. *Verified
   live*: a cold reload of the same URL returns an identical plate.
3. **Two faults in the shipped plain diagram**, found only because the plate can
   be counted against hexes. A far-edge off-by-one in every mission zone; and
   **Control the Field drew no objective areas at all**, because `missions.json`
   had no entry for it. *Measured:* 0 of 10 Control the Field sheets drew
   objective zones on v1.22, 10 of 10 on v1.3.
4. **Ambush was drawing the wrong side's edges.** `roleInvert` swaps which slot
   holds the mission's first role, and both diagrams assumed the splitter is
   always side one. The paragraph and the Order of Battle were right; the
   pictures disagreed with them.
5. **The solo-board curation reaches the picker.** 29 boards curated as solo
   were being joined to mapsheets — 131 illegal fields in 6,000 exercises. Now
   zero.
6. **Colliding board names are gone.** No design name identifies two different
   pieces anywhere on the shelf, same-artwork reprints discounted.
7. **The exercise names are refilled** to a floor of 20 modifiers and 40 nouns
   per bucket. *The name a given serial produces has changed:* an old shared link
   still resolves, but its exercise carries a different name.
8. Smaller: a lone 'Mech is no longer split in half on Ambush, Extraction or
   under Waves; the Order of Battle tints each belligerent in its side's colour;
   two notes that reported a success as a shortfall are gone.

Also in this commit's parent, `6b7177b`: **the transfer bundle is renamed** from
`hx-racing.bundle` to `site-update.bundle`. The old name came from the first
thing it ever carried and made every later push look like it was touching the
racing page.

---

## v1.22 — Tactical Scenario Simulator · 6 Sep 2026

`c540fb4` · 3,675,359 bytes · `536942d33a223e2c8cb9b1179b0aa68c`
Rollback: v1.21, `be2b87d4c25747f07d43b9301e3fbe8e`

Two prose corrections and the masthead. **No code changed** — verified by diff:
12,898 lines in both builds, exactly two differ, and inside the 2.9 MB data blob
exactly two changed regions in 268,840 tokens.

1. The `edge_commanders + forced_withdrawal` pair rewritten. The old wording read
   as an objective raid but fired on eleven of the twelve missions.
2. "Rain coming sideways" cut from the `rain + wind` pair — all nineteen sheets
   that fired it also carried "in driving rain", so the sentence duplicated the
   weather clause. The effects sentence is kept.

Second release of the day.

---

## v1.21 — Tactical Scenario Simulator · 6 Sep 2026

`efd1443` · 3,675,386 bytes · `be2b87d4c25747f07d43b9301e3fbe8e`
Rollback: v1.2, `de24f5104b09481d59975806f2571dbc`

Third digit, with one recorded caveat: it carries two things that are not fixes —
the Discord control and the codenames — by explicit decision when the release was
scoped.

1. **The briefing paragraph re-ordered.** 52 phrases rewritten, 38 overrides
   re-slotted, one turn pair killed, and a structural bug fixed: Steel Rain was
   dragging its mission-line phrases up the paragraph.
2. **Exercise codenames.** Every sheet is now `EXERCISE BOMBER SPEAR` — two words
   harvested from around 820 real operation names, letter-bound so the first
   encodes the mission and the second the era group. Drawn off the serial, so a
   serial always carries the same name.
3. **The sheet head rebuilt** around the codename, with `FWCX-<serial>` as an
   anchor to its own exercise and a copy control.
4. **Share to Discord** — codename, subtitle, whole briefing and a link that
   suppresses the preview card. Longest of 1,500 measured: 892 characters against
   Discord's 2,000.
5. **Share links now carry the pins.** A bare `?seed=` reproduced a pinned sheet
   in only 7 of 399 cases — both the head link and the Discord card pointed at a
   different exercise. The most important fix in the release.
6. **The "cannot set this exercise" message** now gives exact spans, the last
   loss and to whom, the rename, and who holds the ground in the year asked.
7. **Nothing from our century on paper** — the print date is gone and the build
   number is hidden in print.
8. **A pinned era can no longer be dropped in silence.** It was consulted in four
   places in the solver and not in the branch that wins when a world is pinned.
   The sheet still generates; the era row is marked adjusted, with a note saying
   which year the pins do meet in.
9. Four wording fixes, including a data note that had been wrong since round 43S.

Two release candidates exist in the archive under this number and were never
live.

---

## v1.2 — Tactical Scenario Simulator · 4 Sep 2026

`8357776` · 3,640,716 bytes · `de24f5104b09481d59975806f2571dbc`
Rollback: v1.11, `4645af00700f20da7c0786288e7f20f7`

The climate model, the tag grammar, the ground clause and the weather clause —
functionality, hence the second digit.

1. **One temperature.** The picker and the ground clause read the same figure.
2. **Graded climate and hydrography gates.** `woods`, `water` and `river` step
   down by the world's water; `woods` also needs breathable air.
3. **The hydrography rule is on the draw too.** Dry-world sheets carrying a
   `woods:3`/`water:3`/`river:3` board fell from 12.8% to 0%.
4. **The ground clause is a tag pair** out of 91 phrases, with a separate variant
   set for airless ground.
5. **The weather clause fires on every sheet.** All eight battlefield conditions
   are spoken 100% of the time they are rolled.
6. **Fourteen hour bands**, four sub-bands per twilight, three temperature
   registers carried by the quality of the light.
7. **Night only where it is dark.** A world with a named moon can be fought on at
   night with no Night condition, and the card says *Moonlight*.
8. **No twilight without air.**
9. **Gravity is a battlefield condition**, reaching 100% of the sheets that roll
   it, up from 43%.
10. **Continentality**, calibrated on Terra, driving both the temperature swing
    and the map draw.
11. **A strategic clause** — where this ground sits between the two sides — on
    about half of all sheets.
12. **Bloodnames are earned**: the chance is the formation's quality, not a flat
    22% for everybody.

Measured: 2,600 of 2,600 exercises solved, zero page errors, zero silent ground
or weather clauses, 133 distinct weather clauses.

First release published through the GitHub web route.

---

## v1.11 — Tactical Scenario Simulator · 1 Sep 2026

`4a569d9` · 3,514,903 bytes · `4645af00700f20da7c0786288e7f20f7`
Rollback: v1.1, `7aab378d2595157dc121d5bcfcaa786a`

Eight things raised after v1.1 went live.

1. **One map had the wrong size.** `Trenches` was recorded as 16×17 and is a
   32×17 double sheet — on a piece whose other face was already 32×17, which is
   impossible and is now checked for.
2. **Map sets became Maps**, the dialog became Map Library, and the count became
   designs rather than products: *"172 of 237 maps enabled, across 56 published
   map products"*.
3. **The shelf survives a version change.** A shelf saved under one release is
   read correctly by the next, through an ordinal table rather than positions.
4. **The `sets=` parameter is a bitmask** — a three-product delta is four
   characters, and a whole share URL 71.

*Known and left:* the empty-shelf failure note still names the old button.

---

## v1.1 — Tactical Scenario Simulator · 1 Sep 2026

`1b2bcec` · 3,498,216 bytes · `7aab378d2595157dc121d5bcfcaa786a`
Rollback: v1.02, `15d79e6534d972b352c15e3e809a21b8`

**The map shelf is rebuilt on real purchasable products** rather than MegaMek
folders. The picker is now products and the pieces inside them, and the solver
draws from **237 designs across 34 products** rather than 199 MegaMek board rows.
A two-sided piece yields one face per game, which is the physical rule a player
already plays by.

Measured against v1.02 over 2,600 seeds: same world 100% of the time, same ground
area, **zero** cases of two faces of one piece in a field. 198 exercises pinned to
airless worlds laid zero pieces without an `airless` tag. 150 seeds with a
mercenary and a faction pinned together: v1.02 lost the pin on 67, this build
loses none.

Published through the GitHub web route — the first time, and the reason that
route exists.

---

## v1.02 — Tactical Scenario Simulator · 31 Aug 2026

`ed50450` · 3,383,420 bytes · `15d79e6534d972b352c15e3e809a21b8`

Five bugs reported by readers of the live v1.01, one found on the way, and four
corrections made reading the printed sheet. Among them: the standing sentence
dated a holding to the wrong year on 355 of 1,810 clause-bearing sheets, and
named the previous holder at that wrong year.

**`bodies.json` fires for the first time in this build** — the moon and
uninhabited-body feature was written, complete, and loaded by no released build
through v1.00 and v1.01.

---

## v1.01 — Tactical Scenario Simulator · 30 Aug 2026

`147948c` · 3,226,790 bytes · `a2f1f6f736e61ec0a75cd25e330d6c2b`

Mario's own social card and meta text, the ComStar mark in the masthead, a
favicon, map-set bulk controls, and a mercenary-declaration fix.

**The social card changed name**, from `social-card-simulator-3025.png` to
`social-card-simulator-3052.png`, because scrapers cache `og:image` by URL and
refetch lazily or never. **The 3025 card stays in the repo, unreferenced and
deliberately**, so previews scraped while v1.00 was live still resolve. The 3052
card has not changed since and must not be re-copied.

---

## v1.00 — Tactical Scenario Simulator · 30 Aug 2026

`c45d09d` · 3,204,740 bytes · `4fe12b4360b947246a1cf387504128a8`

**First release of the simulator**, at `/tools/simulator/`. One self-contained
HTML file; the display face is inlined as base64 and nothing is fetched at
runtime.

The same commit takes **the Weapon Package Comparator to v1.07**, whose only
change is the display-face alias: both tools declared `BTDisplay` and now declare
`HXDisplay`, which is what `/racing/` had used since August. The typeface is
unchanged — Anta by Sergej Lebedev under the SIL OFL, byte-identical everywhere.
`BTDisplay` is retired site-wide.

---

## The splash regrouping · 28 Aug 2026

`9fc81f8` — the homepage stops being a flat list of links and becomes two groups
under in-universe headings: **Focht War College** over the two tools, **ComStar
Entertainment Ltd** over the MechSports Division.

The rule behind the headings: a heading may only be the name of a body that could
plausibly have letterhead. Never a category, never a descriptor.

---

## The MechSports Division page · 20–22 Aug 2026

`81f53f2` through `0330fec` — `/racing/`, the BattleTech 'Mech racing rules,
issued in the voice of ComStar Entertainment Ltd.

Built over several passes: the display face and social card; the Crossfire and
Division cards with the navy palette and the masthead seal; division metadata and
the card lockup; a hanging indent on the memo; **straight quotes throughout**,
which is the house style and is why the Markdown build has smart quotes disabled
while keeping dashes and ellipses; and the back link in the display face, in
caps.

`e5833c1` and `de434e4` in the same window make `push.sh` read **one exact
bundle path** rather than the newest `.bundle` in a directory — so a second
bundle left nearby, the full-history backup say, can no longer quietly become the
thing that gets pushed.

---

## The comparator, and the site itself · 14 Aug 2026

`da80b6c` the initial site. `599c11c` the Weapon Package Comparator at v1.03,
`cc4b54a` alignment and default-movement fixes, `2daa7d0` v1.06 and the favicons.

The site is built by `scripts/build.py`, a hand-written static generator with two
dependencies, and deployed to GitHub Pages by a push to `main`.
