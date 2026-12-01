# MTG2A01_L04_S02 — CHANGES (review 1 → build v2)

Source: `MTG2A01_L04_S02_review1.pptx` (20 deck slides). Base for flow / layout / buttons / animation / colours / type:
`MTG2A01_L04_S01 (File6 Maths)` (the subtraction-without-regrouping sibling), as instructed. v1 build archived in `_archive_v1/`.

Status vocabulary: ✅ DONE · ⚑ FLAGGED-BACK · ⏳ PENDING · N/C (deck slide asks nothing).

## Decisions taken with the user before building (2026-10-26)
| Question | Deck | Decided |
|---|---|---|
| Landing | "Keep the same blue landing layout … as S01"; mockup 23 − 15 = ?, text 42 − 17 = ? | S01's current castle cover, no equation |
| Pages 5–9: a second (right) table for the blocks left | yes | one table, as S01 (the taken blocks stay grey in it) |
| Table heads with counts ("1 दहाई / 15 इकाई") | mockups show counts | words only, as S01 |
| Who opens the ten on pages 6–9 (the VO does not say) | — | the child taps a rod; idle 7 s → "अब 1 दहाई को इकाई में लाइए।" |

## Checklist and status

Proof key: **play** = played in headless Chrome by a scripted child (real taps on the real page, VO playing), frames read
by eye; **wrong** = played with three wrong answers (every help layer); **full** = one unbroken run landing → end screen.

| # | Deck slide · page | Change (from the deck) | Status | Proof |
|---|---|---|---|---|
| 0 | user brief | Rebuild on S01's shell: everything as S01 | ✅ DONE | `index.html` / `app.js` / `style.css` / assets / tools from S01; v1 in `_archive_v1/` |
| 1 | S1 (cover notes) | Page 4's lines (30 − 17) — see #7 | ✅ DONE | built as T3 |
| 2 | S2 (overview of v1) | — | N/C | describes v1 |
| 3 | S3 · p1 landing | VO "नमस्ते दोस्त! मैं हूँ स्विफ्टी! आज हम दहाई खोलकर घटाना सीखेंगे।"; Text "दहाई खोलकर घटाइए"; S01's landing | ✅ DONE | title painted on the castle cover's wall (frame), `vo_landing`; the picture comes in on "आज हम" (2.69 s, measured). Equation: not shown (user) |
| 4 | S4 · p2 | Text "कितने बचे?"; VO "यहाँ एक संख्या वाक्य दिया हुआ है। पच्चीस घटा छः बराबर कितना?" + "आइए, ब्लॉक्स की सहायता से सीखते हैं कि 25 में से 6 घटाने पर कितने बचते हैं।"; sync 25, −, 6, =, ? with the VO | ✅ DONE | T1 (new `EQ_STORY`): each part comes in on its word (cue times from the clip); play |
| 5 | S5 · p3 | Only 25; VO1; table + buttons; VO2; Swiftee + ×2, + ×5; "यह हमने…पच्चीस बना ली।"; "अब 25 में से 6…"; "5 इकाई में से 6 इकाई नहीं…"; a rod moves into the ones on "हम 1 दहाई को यहाँ लाएँगे", breaks into 10; "अब यहाँ 15 इकाई हो गईं।"; 6 removed with "1…6"; "…बचीं, 9 इकाई।"; "…1 दहाई ही बची।"; "…1 दहाई और 9 इकाई बचीं।"; "…यानी 19", show 19 | ✅ DONE | T2: play (frames: build, the ten opened in the ring, 6 taken, "= 19") |
| 6 | S6 · p2 again | "Appear the first screen"; "यहाँ हमने पच्चीस में से छः घटाए हैं, तो बचे 19। अब इस डिब्बे में 19 आएगा।"; 19 into the box on "19 आएगा" | ✅ DONE | end of T2: the table goes, T1's screen returns, 19 fills the "?" on its word + confetti; play |
| 7 | S7 · p4 (lines in S1's notes) | "कितने बचे?" 30 − 17 = ?; the child builds 3 rods (+ inactive after 3); "यह आपने…30 बना ली।"; "…शून्य इकाई हैं, तो हम 1 दहाई को यहाँ लाएँगे…10 इकाई में हो गई।" (the rod moves on the VO); the child removes 7 ones, counted; "…बचीं, 3 इकाई।"; "अब आप दहाइयाँ घटाइए…" - the tens pulse, the child taps one (grey copy), 3 s idle → hand; "…बची, 1 दहाई।"; "…यानी 13", the 13 shown | ✅ DONE | T3: play (child build ×3, ten opened on the VO, 7 counted taps, 1 rod, "30 − 17 = 13") |
| 8 | S8 · p5 | "संख्याएँ घटाइए।" 42 − 27 = ?; the child builds 42; "…2 इकाई में से 7 इकाई नहीं…तो आप 1 दहाई को यहाँ लाइए" - the child brings it; "अब यहाँ 12 इकाई हो गईं।"; 7 removed one by one "1…7"; "…बचीं, 5 इकाई।"; "3 दहाई में से 2 दहाई हटाइए।"; "अब कितने बचे? सही संख्या चुनिए।" 15 / 6 / 105; right: "शाबाश!…यानी 15." + "इसलिए 42 घटा 27 बराबर 15" in sync; wrong: reveal, 15 glows + hand, others locked | ✅ DONE | G1: play + wrong (frames: the ten opened, 15 flies into the "?"). Ladder: see "Contradictions" |
| 9 | S9 · p6 | 53 − 14 = ?; build (buttons go inactive when built); "और अब इसमें से 14 घटाइए।"; "इसमें से 4 इकाई को हटाइए, 1…4"; "अब दहाइयाँ घटाइए।" 1 ten; 39 / 12 / 93; "शाबाश! 53 घटा 14 बराबर 39" in sync; reveal 39 + hand | ✅ DONE | G2: play + wrong; the child opens the ten (reminder checked: `vo_idle_open` 7 s after the step, again every 7 s) |
| 10 | S10 · p7 | 46 − 28 = ?; build; "…इसमें से 28 घटाइए।"; "…8 इकाई को हटाइए, 1…8"; "अब दहाइयाँ हटाइए।"; 18 / 9 / 81; "शाबाश! 46 घटा 28 बराबर 18" in sync; reveal 18 + hand | ✅ DONE | G3: play + wrong |
| 11 | S11 · p8 | 74 − 58 = ?; build; "और अब इसमें से 58 घटाते हैं"; "14 इकाई में से 8 इकाई हटाइए।"; "अब दहाइयाँ घटाइए।" 5 tens; "…नीचे डिब्बे पर टैप करके सही संख्या लिखिए।" keypad on tapping the box; "शाबाश! 74 में से 58 घटाने पर हमें मिला 16।"; wrong → reveal, 1 then 6 glow, other keys locked | ✅ DONE | P1: play + wrong (S01's keypad page; typed into the "?") |
| 12 | S12 · p9 | 61 − 35 = ?; build; "…35 घटाते हैं"; "इकाई हटाइए।"; "अब दहाइयाँ हटाइए।" 3 tens; keypad; "…हमें मिला 26।"; reveal 2 then 6 | ✅ DONE | P2: play + wrong (frame: only "2" live, the rest off) |
| 13 | S13 · p10 | Replace with 84 − 46 = ? and 38 / 42 / 83; "84 में से 46 घटाइए और सही संख्या चुनिए।"; "शाबाश! आपने सही संख्या चुन ली। 84 घटा 46 बराबर 38।" in sync; reveal 38, others locked | ✅ DONE | P3 (`MENTAL_SUB`): play + wrong; the 2nd help's blocks open a ten first (as the deck's tables under the mockup: "7 दहाई / 14 इकाई" → "3 दहाई / 8 इकाई") |
| 14 | S14 · p11 | 91 − 14 = ?, 77 / 83 / 87; same pattern | ✅ DONE | P4: play + wrong |
| 15–19 | S15–S19 · p12–p16 | delete | ✅ DONE | card has 11 slides; no COUNT_DRAG_MATCH / MAKE_SET / COUNT_ACTION / PICK_SET / SEQUENCE_COMPLETE |
| 20 | S20 · p17 | VO "शाबाश! आपने दहाई खोलकर घटाना सीख लिया!" | ✅ DONE | `vo_cel`; S01's celebration, its lip-sync re-measured from this line |

**full** (2026-10-26): landing → T1 … P4 → celebration → end screen in one run (539 s), the three phase screens, 0 console
errors; signals: slide_entered ×11, slide_completed ×10, pv_build_done ×7, pv_ten_opened ×7, pv_remove_done ×7,
mcq_correct ×5, numpad_correct ×2, phase_transition ×3, mastery_score, lesson_completed. Every slide also played alone
with three wrong answers (0 console errors). Not click-tested by a person yet — please play it once on a device.

## Where the deck contradicts itself — resolved as below (please confirm)
| Where | Deck says | Built as | Why |
|---|---|---|---|
| S1 notes (page 4) VO1 | "…सहायता से **25** बनाते हैं" | 30 | the page is 30 − 17; the next line is "30 में 3 दहाई…" |
| S5 (page 3) | "तो यहाँ 1 **इकाई** ही बची।" | 1 **दहाई** ही बची | 25 − 6 leaves 1 ten (the sentence is about the tens) |
| S5 (page 3) | Text "पहले 25 बनाते है।" | no heading | it sat on the 25 card; S01's same page had it taken out for the same reason (S01 user 2026-10-17) |
| S9 (page 6) | "Replace … with the Equation: **42 − 27** = ?", "the child builds **42** and removes **27**" | 53 − 14 | copy-paste from page 5; mockup + every VO line say 53 − 14 |
| S10 (page 7) | "Child will tap and remove the **1** tens rods" | 2 tens | 46 − 28: after one ten is opened 3 are left and 2 are taken |
| S8–S14 wrong answers | wrong 1 "फिर से सोचिए, कितने बचे।" / "फिर से घटाइए।", wrong 2 the reveal | ⚑ S01's ladder: wrong 1 recount ("बची हुई दहाई और इकाई को दोबारा गिनिए।") / P3–P4 the order line; wrong 2 "a में से b घटाने पर, x दहाई और y इकाई बचती हैं।" (P3–P4: with the blocks); wrong 3 the deck's reveal line + glow (+ hand on G1–G3) | S01 had the same two-step text in its deck and the user changed it to this three-step ladder there; you asked for S01's flow. **Say if you want the deck's two steps instead** — it is one place in `app.js` |
| Spelling | ब्लॉकस, मे, ओर, लाएंगे, बनाली, यानि, है (plural) | ब्लॉक्स, में, और, लाएँगे, बना ली, यानी, हैं | spelling and agreement only |

## Changed beyond the deck (consequences, not extras)
- New mechanic code (`app.js` `[pv regroup]`): open a ten, the child's open step, the count on each take, the equation sync
  from measured times; one kit fix — a cue the card has no time for no longer holds back the cues after it.
- New VO not written in the deck: the S01 ladder's lines for this lesson's numbers (`vo_*_h2` ×7), the open-step reminder
  `vo_idle_open`, the count words `vo_num_4…8`. Re-used from S01 unchanged: phase lines, removal ladder, recount / order,
  build / remove reminders, `vo_num_1…3`, `vo_p1_ask`, T2's first four lines (the same 25).
- P1 / P2 are built by the child (the deck asks for it; S01's keypad pages come pre-built).
- `vercel.json`'s cache rule names `MTG2A01_L04_S02.html`.

## Observations — noticed, NOT decided by the deck (please confirm)
- Pages 6–9: the VO never says that a ten has to be opened; the child has to see it. The rods pulse and the reminder
  comes after 7 s — the deck may want a line like page 5's ("…तो आप 1 दहाई को यहाँ लाइए") on G2 at least.
- G2 / G3 end on the short "शाबाश! 53 घटा 14 बराबर 39।" — G1 also says "…मिलीं 1 दहाई और 5 इकाई"; fine if intended.
- The answer 105 (page 5) is far from the others — an easy rule-out.
- On P1 / P2 (keypad pages) the + box under the table ends ~25 px above the bottom edge — it fits, but it is close.
- The celebration shows no text (S01's); the deck's page-17 picture shows a title and a line — only its VO was asked for.

## EAR-CHECK (a human must listen before children hear it)
All 87 new clips are Gemini TTS (voice Kore, S01's finish). Each was transcribed back by Gemini; the ones that did not
say their line were re-rendered (`vo_num_5/6/7`, `vo_t3_build`, `vo_t3_rm_ones`, `vo_p2_rm_ones`, `vo_p2_rm_tens`,
`vo_t2_ones_now`, `vo_t2_cant`, `vo_t2_tens_note`). Still to confirm by ear:
- `vo_num_8` ("आठ।") — the transcriber hears every single-word count as "एक" (it does so for S01's approved "तीन" too), so it could not be confirmed
- `vo_t2_cant` — the transcriber hears "क्योंकि" where the line says "चूँकि"
- every count word `vo_num_4…8`

## Sync with MTG2A01_L04_S01 — 2026-10-27 (its commits 7a4e2db + a29b606, after this build was copied from it)
Merged three-way (S01 7a4e2db = the version this build was copied from, as the base): S01's changes came in as written, no conflicts.
| S01 change | Here |
|---|---|
| QA BUG_01: no Google Translate offer (`translate="no"`, `notranslate`) | ✅ |
| QA BUG_09 / 04 / 07: the speaker takes a tap only while the page waits for the child or has ended; steady pulse while the page talks; none once answered | ✅ + the open-a-ten step registers as "waiting for the child" (measured on G2: speaker off while Swiftee talks, on while the rods wait) |
| No taps while a voice line plays (`body.vo-busy`) | ✅ |
| QA BUG_06: Swiftee stays sad through the whole wrong-answer help | ✅ |
| The VO manifest `lesson_vo_manifest.xlsx` (`tools/gen_vo_manifest.py`) | ✅ ported with this lesson's pages (the regroup demo, the open-a-ten step and its reminder, the counts): 170 rows, 107 recordings, none missing |
| Cache stamps | `?v=20261027a` |
Verified: both games played landing → end side by side (frames compared page by page), 0 console errors in either.

## User changes — 2026-10-27
| # | Asked | Status | How it is built |
|---|---|---|---|
| 1 | Page 1 like File6 (user's choice: File6's story with 25 − 6) | ✅ | `STORY_SUB` (File6's module): Meera with her 25 blocks, Aman with none, 25 − 6 = ? under them, the portrait lights on its name. VO: "मीरा के पास कुल पच्चीस ब्लॉक्स हैं," + "चलिए, पता करते हैं, मीरा के पास अब कितने ब्लॉक्स बचे हैं?" (File6's own clips), new "उनमें से छः ब्लॉक्स मीरा ने अमन को दिए हैं।", and the deck's "आइए, ब्लॉक्स की सहायता से सीखते हैं कि 25 में से 6 घटाने पर कितने बचते हैं।" (25, 6, ? light on their words). The equation-only page is removed |
| 2a | Page 2: "5 इकाई में से 6 इकाई नहीं…" - highlight 5 and 6 in the equation | ✅ | the 5 of 25 lights on «5 इकाई», the 6 on «6 इकाई»; both stay lit through the line (times from the clip) |
| 2b | The border round the opened ten: no animation | ✅ | an even dotted line that stands still: no travelling gap, no pop, no pulsing dots (`dashBox(..., still)`, `.pv-ring` CSS) - measured: 0 animations on it |
| 2c | Page 2's end like File6's | ✅ | the story row comes back; on «छः» one of Meera's rods opens into ten cubes (she has only five ones), 6 of them fly into Aman's picture and hers turn grey; her 19 beat on «बचे 19»; «19 आएगा» fills the "?"; new closing line "यानी मीरा के पास कुल 19 ब्लॉक्स बचे।" (File6's) |
| 3a | Page 3: the 30 flashed as the page opened | ✅ | the 30 card is hidden from its first frame when the page opens on the question - measured: 0 of 178 frames show it |
| 3b | Page 3: no "कितने बचे?", laid out as page 2 | ✅ | heading removed; the equation, the 30 card, the table and the + box stand exactly where page 2's do |
New VO: `vo_t1_b6`, `vo_t2_story_c` (Gemini, Kore), both checked by transcription. Manifest regenerated (110 recordings). Cache stamp `?v=20261027c`.
Verified: pages 1-3 played through (every line in order, 0 console errors), frames checked.

## User changes — 2026-10-27 (2)
| # | Asked | Status | How it is built |
|---|---|---|---|
| 1 | The characters' names: Raju, Vaani (user's choice: Raju gives on both story pages) | ✅ | page 1: Raju (the boy's picture, left) has 25 and gives 6 to Vaani (the girl's picture, right): "राजू के पास कुल पच्चीस ब्लॉक्स हैं," / "उनमें से छः ब्लॉक्स राजू ने वाणी को दिए हैं।" / "चलिए, पता करते हैं, राजू के पास अब कितने ब्लॉक्स बचे हैं?"; page 2's ending: Raju's rod opens, 6 go into Vaani's picture, "यानी राजू के पास कुल 19 ब्लॉक्स बचे।". Each picture lights on its name |
| 2 | A copy of page 1 after T2: "आइए, एक और उदाहरण करते हैं। राजू के पास कुल 30 ब्लॉक्स थे। उनमें से 17 मीरा को दे दिए। चलिए, पता करते हैं, राजू के पास अब कितने ब्लॉक्स बचे?" — Raju, Meera | ✅ | new T3 (`STORY_SUB`, 30 − 17): Raju with his 30 (3 rods), Meera (the girl's picture), the equation under them coming in with the lines; the 30 − 17 demo is now T4. Spelling only: है → हैं, ब्लॉकस → ब्लॉक्स, उनमे → उनमें |
New VO (Gemini, Kore, each checked by transcription; two re-rendered once): `vo_t1_a_raju`, `vo_t1_b6_raju`, `vo_t1_ask_raju`, `vo_t2_story_c_raju`, `vo_t3s_a`, `vo_t3s_b`, `vo_t3s_ask`; the four old Meera/Aman clips removed. The lesson is now 12 slides (tutorial 4). Manifest regenerated (113 recordings). Cache stamp `?v=20261027d`.
Note: Vaani (page 1) and Meera (page 3) share the girl's picture - the game has one boy and one girl picture.
Verified: one unbroken run landing → end (12 pages, the 3 phase screens, 0 console errors); story frames checked.

## User changes — 2026-10-27 (3)
| # | Asked | Status | How it is built |
|---|---|---|---|
| 1 | T3 (the second story page): no "कितने बचे?" | ✅ | heading removed |
| 2 | New pictures for Raju, Vaani, Meera (from the user's three character pictures) | ✅ | for each: a head-and-shoulders picture drawn by Gemini (gemini-2.5-flash-image) from the user's picture as the reference, and an eyes-shut copy of it; cut out and made into the story portrait the way the old ones are (400px: white ring, coloured disc - Raju blue, Vaani peach, Meera pink): `char_raju`, `char_vaani`, `char_meera` (+ `_blink` each - the characters blink, as before). Page 1: Raju + Vaani; page 2's ending: Raju + Vaani; page 3: Raju + Meera. The old portraits `char_aman` / `_blink` removed (no longer used); the old Meera portrait replaced |
Tools kept for redoing the pictures: `tools/gen_char_art.py` (Gemini, the reference picture + a prompt; GEMINI_KEY) and `tools/make_portrait.py` (the cut-out and the round portrait; the eyes-shut copy placed exactly as the open one - measured overlap ≥ 0.995).
Not changed: the first screen's two children (the castle cover) are still the old art - their animation needs whole-figure poses (standing, cheering, holding the block), not a portrait.
Verified: pages 1-3 played (0 console errors); the blinks seen on page 1 (Raju, Vaani); frames checked. Cache stamp `?v=20261027e`.

## User changes — 2026-10-27 (4)
| # | Asked | Status | How it is built |
|---|---|---|---|
| 1 | The same characters on the cover page | ✅ | the castle cover's two children are now Raju (left) and Vaani (right) - the story's page-1 pair (the cover has two places). Their whole-figure poses, made like the old ones: standing (`char_<who>_full`, drawn by Gemini from the user's picture - Raju hands in pockets, Vaani hands together) and cheering with both arms up (`char_<who>_cheer`, an edit of the standing picture so the size and the feet stay put), each with its eyes-shut copy (`_blink`, overlap ≥ 0.97 with the open one). Cut out with `tools/make_poses.py` (the standing child 640px tall, the cheer at the same scale; it also finds the raised palms → `PVLanding.HANDS.raju / vaani`, where the red top they lift is held). The cover's animation itself is unchanged (glide in, lift the red tops off the castle, cheer, blink). The old cover art (`char_aman_*`, `char_meera_full*` / `_cheer*`) removed |
Verified: the cover played through (frames checked: the glide in, the tops lifted into the raised hands, the cheer), both children blink, 0 console errors. Cache stamp `?v=20261027f`.


## User changes — 2026-10-27 (5)
| # | Asked | Status | How it is built |
|---|---|---|---|
| 1 | Page 4's ending: the same animation as page 2's | ✅ | after "…यानी 13" the table and the equation go and the second story row comes back (Madhav with his 30, Pari, 30 − 17 = ?): "यहाँ हमने तीस में से सत्रह घटाए हैं, तो बचे 13।" - his 30 beat; on «सत्रह» one of his rods opens into ten cubes (he has no ones), then 1 rod + 7 cubes fly into Pari's picture and his turn grey; his 13 beat; "अब इस डिब्बे में 13 आएगा।" - the "?" becomes 13, confetti; "यानी माधव के पास कुल 13 ब्लॉक्स बचे।" - Madhav's picture lights. Page 2's own words, with this page's numbers. (The confetti that came on "यानी 13" now waits for the "?") |
| 2 | Names: Madhav, Aanya, Pari (the VO too) | ✅ | Raju → Madhav (माधव), Vaani → Aanya (आन्या), Meera → Pari (परी), in every line, the pictures' files (`char_madhav*`, `char_aanya*`, `char_pari*` - the same art) and the cover. Re-recorded: `vo_t1_a_madhav`, `vo_t1_b6_madhav`, `vo_t1_ask_madhav`, `vo_t2_story_c_madhav`, `vo_t3s_a_madhav`, `vo_t3s_b_pari`, `vo_t3s_ask_madhav`; new for page 4: `vo_t4_story_a`, `vo_t4_story_b`, `vo_t4_story_c_madhav`. Each checked by transcription (three re-rendered until right: one had dropped its first sentence, one said "दे दो", one slurred "आन्या"). The old Raju clips removed |
| 3 | The cover: a new, better animation that fits this lesson | ✅ | the castle is replaced by the lesson's own blocks (`PVLanding.ART.tens`, same stage, title and play button): three green rods and two orange cubes drop in one by one (a squash and a knock each); Madhav and Aanya glide in; Madhav leans in and the rod beside the cubes rises, wobbles, glows and sparkles - and breaks into its ten cubes ("दहाई खोलकर"), which hop off it one by one, top first, in tumbling arcs, and stack with the two into a 5-4-3 pyramid; each child takes a top cube off and holds it up ("घटाइए"); a burst, the chime, the cheer, then the play button. The old castle art (`castle_*.webp`) removed |
Verified: the cover played through (frames checked: drop in, glide, the rod opening, the cubes stacking, the cubes held up, the play button; 0 console errors); page 4 played to its new ending (0 errors); a full run landing → end. Cache stamp `?v=20261027g`.


## SME feedback — 2026-10-28
| # | Asked | Status | How it is built |
|---|---|---|---|
| 1 | Landing screen: "The VO is not synchronized with the interaction. Please align the visuals and interactions with the narration." | ✅ | the cover's animation now runs WITH the greeting, each beat on its word (it used to start on «आज हम» and run ~15 s past the line). The words' times were measured in `vo_landing.ogg` (its loudness) and are in the card (`landing_hero.beats`); each beat waits for the clip to reach its word (or, if the clip is not playing, for the clock - a second late at most): «नमस्ते दोस्त» (0.28 s) - Madhav and Aanya glide in; «मैं हूँ स्विफ्टी» (1.32 s) - the three rods and two cubes drop in; «आज हम» (2.6 s) - Madhav leans in; «दहाई» (2.92 s) - the rod beside the cubes rises, glows and wobbles; «खोलकर» (3.7 s) - it breaks into its ten cubes, eight of which hop off into a 4-3-2-1 pyramid with the two; «घटाना» (4.2 s) - the last two fly into the children's hands, held up; «सीखेंगे» (4.66 s) - the burst, the chime, the cheer; the play button about a second after the line ends. Measured in the browser: glide 0.39 s, drop 1.42 s, rise 2.95 s, open 3.74 s, cheer 4.71 s |
| 2 | T3: change the name Pari to Myra | ✅ | Pari → Myra (मायरा): "उनमें से 17 मायरा को दे दिए।" re-recorded (`vo_t3s_b_myra`, checked by transcription; one re-render - the first said "दे दो"); her picture's files renamed `char_myra` / `_blink` (the same art); page 4's ending gives the 17 to Myra. `vo_t3s_b_pari` removed |
| 3 | G1 / G2 / G3: no counting VO while removing blocks - the child taps, the block goes; Swiftee does not count aloud | ✅ | the count is off on G1-G3 (`data.count` false): each tap takes its block at once, no "एक, दो, तीन…" (the tutorial pages T2 / T4, where Swiftee shows it, keep their count - not in this feedback) |
| 4 | G3 to P2: no adding blocks - start with the table holding the blocks, then the activity | ✅ | G3, P1, P2 (`data.build` false): the page opens with the table already holding 46 / 74 / 61, then the take-away as before (open a ten, ones, tens, the answer). Their build lines are out of the card (`vo_g3_build`, `vo_p1_build`, `vo_p2_build` removed); G1 and G2 still build. The count clip "आठ" (`vo_num_8`, used only by G3's count) removed |
Verified: the cover's beats logged against the clip (above), frames checked; G1, G3, P1, P2 played (no count clips heard; G3 / P1 / P2 open on the filled table; 0 console errors); a full run landing → end. Cache stamp `?v=20261028a`.

## User fix — 2026-10-28: the cover's VO did not play on the live site
Cause: a browser refuses sound until the visitor's first tap (its autoplay policy; the app's webview and the dev test browser allow it). On the live site the greeting was refused, the cover's animation ran silently on its own clock, the play button stayed hidden, and the greeting only came after a tap - out of step with an animation that had already ended. (A tap in the first second after the refusal was also lost: the "first tap starts it" listener ran once.)
Fix (`app.js`, `style.css`):
- `play()`: a clip the browser refuses says so (`vo-blocked`) and ends at once.
- The tens cover now starts only when the greeting is really playing, its clock set from the clip - so its beats stay on their words however late the greeting starts. Refused: nothing moves yet, and the cover's speaker asks for a tap (a strong pulse with a gold ring, `.sg-tapme`); the child's first tap anywhere starts the greeting and the picture with it. A clip that cannot play at all (a missing file): the picture runs on its own after 4 s.
- Any tap on the cover starts a refused greeting, until it has really been heard (was: only the very first tap).
Verified under the real autoplay policy (headless Chrome without the autoplay flag): before a tap nothing moves and the speaker pulses; after a tap the greeting plays and the beats land on its words (glide 0.39 s, drop 1.36 s, rise 2.95 s, open 3.73 s, cheer 4.69-4.72 s), then the play button. With autoplay allowed (the app): the same beats; a full run landing → end, 0 console errors. Cache stamp `?v=20261028b`.


## User fix — 2026-10-28 (2): the loader back, no gold glow, the greeting without a tap on the cover
Asked: "bring back the loader, also why there is yellow glow around the speaker button in the cover page and when I click on the page then VO plays - fix all these".
Cause: the loader was never removed, but the tens cover's files are small, so it lifted after ~0.4 s and was not seen. The gold ring was the previous fix's "tap me" signal for a refused greeting; a browser refuses ALL sound until the visitor's first tap (no page can get round it), so on the live site the greeting could only start on a tap on the cover.
Fix (`index.html`, `app.js`, `style.css`):
- The boot loader shows at least 1.5 s.
- A silent probe asks the browser whether sound may play. Allowed (the app): the loader lifts by itself, as before. Refused (the live site): once the cover's files are in, the loader's animation gives way to the round play button (it pops in and beats gently; the whole white screen is the tap target). That tap lifts the loader and starts the greeting inside the tap itself, so the cover's voice and its animation begin together as the cover appears - no tap on the cover needed.
- The gold ring / pulse on the cover's speaker (`.sg-tapme`) is removed.
- `style.css` back to LF line endings (the previous fix had rewritten it as CRLF; no content change).
Verified, muted (headless Chrome `--mute-audio`): real autoplay policy - the loader's play button at 1.4 s, its tap → the greeting and the cover in step (glide 0.41 s, drop 1.36 s, cheer 4.70 s on the clip), then the play button; autoplay allowed - the loader lifts at 1.5 s, the same beats; no glow anywhere; a full run landing → `lesson_completed`, 0 console errors. Cache stamp `?v=20261028c`.


## User changes — 2026-10-28 (3)
| # | Asked | Status | How it is built |
|---|---|---|---|
| 1 | "Why did you place a play button after loaded, we don't need it, after loader it should normally display cover page and I have to click anywhere to play the VO that's ok but I don't need 2 play buttons" | ✅ | the loader's play button is gone (`index.html`, `style.css`, the sound probe in `app.js`): the loader shows at least 1.5 s, then lifts into the cover by itself. Where the browser refuses sound before a tap (the live site), the cover waits - no glow - and a tap anywhere on it starts the greeting with the animation in step. That tap is now a `click` (was `pointerdown`: on a phone a finger's pointerdown does not count as the tap that lets sound play) |
| 2 | "From G1 - P4, when user choose correct option or type correct answer in first try then only VO will play with 'Shabash.....' otherwise remove 'Shabash...' word from VO" | ✅ | each of G1 - P4 has a second correct line without «शाबाश!» (`correct_late`, `vo_g1…p4_correct_late`); the card's `correct` line plays only when the first answer was right, `correct_late` after 1, 2 or 3 wrong answers (the option cards / the number pad; mistakes while taking blocks away do not count). Six clips are the original take with «शाबाश!» cut off (same voice; 0.28 s lead like the rest); G2's was re-recorded (Kore) - its cut "14" transcribed as «चौला». All seven checked by transcription. The equation still lights part by part in step (`eqs.correct_late`) |
Verified, muted (`--mute-audio`): G1 (2 wrong) → `vo_g1_correct_late` then `vo_g1_eq`; G2 first try → `vo_g2_correct`, 1 wrong → `vo_g2_correct_late`; P1 first try / 1 wrong; P3 1 wrong → late; P4 first try → `vo_p4_correct`; 0 console errors. Cover, sound refused: loader → cover at 1.3 s, still, no glow; a tap on the cover → greeting + beats (glide 0.34 s, drop 1.36 s, cheer 4.68 s on the clip). Sound allowed: lifts at 1.4 s, the same beats. Cache stamp `?v=20261028d`.


## User VO — 2026-10-29
| # | Asked | Status | How it is built |
|---|---|---|---|
| 1 | "I've added the new & updated VOs so use those VOs" (119 WAVs in `assets/voiceover/voiceovers/`) | ✅ | 118 of them are the game's clips now: each finished as every clip in this lesson (`tools/build_vo.py` `finish`: pauses pulled in to ~0.4 s, ×1.028, 0.28 s lead / 0.36 s tail, −18.5 LUFS, Ogg/Opus 48 kHz mono 32 kbps). The number words `vo_num_1`, `_2`, `_4` are too short for the loudness meter - same chain with a plain gain matched to the old clip's level. The WAVs moved to `_vo_source/` (git-ignored; under `assets/` they would be preloaded behind the loading bar, ~25 MB). All 119 checked by transcription |
| 2 | (the recordings' wording) | ✅ | five lines are worded differently in the recordings - the card's text follows them (`tools/lessons.py`, the manifest): `vo_t2_both_left` «अब यहाँ 1 दहाई और 9 इकाई बचीं।» (no «तो,»); `vo_t2_story_c_madhav` / `vo_t4_story_c_madhav` «यानी माधव के पास 19 / 13 ब्लॉक्स बचे।» (no «कुल»); `vo_t3_rm_ones` «अब इसमें से 7 इकाई को आप हटाइए।»; `vo_t3_rm_tens` «अब आप दहाई घटाइए। 2 दहाई में से 1 दहाई हटाइए।». Every cue time (the equation lit part by part, the tens / ones highlights, the end screen's lip-sync) re-measured from the new clips |
| 3 | (the cover) | ✅ | the cover's beats re-measured in the new `vo_landing` (`landing_hero.beats`): glide 0.28, drop 1.42, lean 2.81, rise 3.06, open 3.86, take 4.32, cheer 4.76, end 5.23 s |
Not used: `vo_t2_tens_note.wav` - 1.2 s, says only «तो» (the line is «चूँकि इसमें दहाइयाँ नहीं थीं, तो यहाँ 1 दहाई ही बची।», 4.4 s): the old clip is kept. Not in the delivery (old clips kept): `vo_rm_ones_less`, `vo_rm_ones_more`. The replaced clips are backed up outside the repo.
Verified, muted (`--mute-audio`): the cover's beats on the new greeting (drop 1.45 s, rise 3.09 s, open 3.89 s, cheer 4.77 s on the clip); a full run landing → `lesson_completed`, every clip played, 0 console errors. Cache stamp `?v=20261029a`.


## User change — 2026-10-29 (2)
| # | Asked | Status | How it is built |
|---|---|---|---|
| 1 | "reduce the speed of animation in the cover page, currently its too fast" | ✅ | the tens cover's block moves run at half speed (`app.js`, `TT = 2`): the five blocks drop in over ~1.9 s (was ~1 s), the eight cubes hop off into the pyramid over ~1.5 s (was ~0.75 s), the two cubes fly into the children's hands in 0.72 s (was 0.36 s). Each move still starts on its word in the greeting; the cheer now waits for the last block to land (~0.5 s after the line ends, was on «सीखेंगे»). The children's glide / leans / hops were already slowed (`T = 2.2`, 2026-10-15) and are unchanged |
Verified, muted (`--mute-audio`), seconds from the greeting's start: glide 0.35, drop 1.47, rise 3.10, open 3.90, take landed 5.11, cheer 5.74, play button 6.8 (was ~5.9); 0 console errors. Cache stamp `?v=20261029b`.

## Answer box, closing-line lights, keypad box — 2026-11-10 (same round as File6 MTG2A01_L04_S01)
| Asked | Status | How it is built |
|---|---|---|
| T2: the answer in the equation, not beside the table | ✅ | The "= 19" card beside the table is gone; on "19" (of "…यानी 19") the 19 goes into the equation's "?". T2 and T4: a, −, b light on their words, off while the line says "हमें मिलीं, 1 दहाई…", = on "यानी", the answer goes in green on its number |
| The answer goes green as it lands, then back to a plain number box | ✅ | `settle` (as MTG2A01_L03_S01): 1.2 s after `E.fill` the box takes `.settled` - the white number box, the green fading out. Also the story "?" (T2 / T4) |
| The closing line "X − Y = Z" lit in sync with the VO | ✅ | `lightCues` / `eqSyncAt`: one part lit at a time (gold rim + warm fill on a box, a gold sign), left to right, all off at the end - replaces the short bounce. Word times measured on the clips (`MEASURED` in `tools/lessons.py`: every correct / correct_late line, G1's eq line, T2 / T4's total). New: G1's correct line ("42 में से 27 घटाने पर … यानी 15") and P1 / P2's ("74 में से 58 घटाने पर हमें मिला 16" - = on "मिला") light too |
| Keypad + answer box design from MTG2A01_L03_S01 (not its logic) | ✅ | Keypad already her `pv-pad-3` (⌫ and ✓ kept for our logic). P1 / P2's "?" is her दहाई box (green) + इकाई box (peach); digits go in left to right, the box to fill glows blue with the "|"; right: both light green and melt into one number |
Verified (scripted child, Chrome): T1-P4 + CEL play through, right and wrong paths (G2 / P2 / P3 wrong); 0 console errors. Re-measure `MEASURED` if any of those lines is re-recorded.

## Celebration line from File4 — 2026-11-17 (same as File6)
| Asked | Status | How it is built |
|---|---|---|
| The end celebration screen says the same line as File4 (MTG204_L01_S01) | ✅ | File4's own recording (`assets/Audio/vo_cel_prompt.ogg`, "बहुत बढ़िया, दोस्त! तुमने कमाल कर दिया!") saved as `_vo_source/vo_cel.wav` and finished like every clip here (`tools/build_vo.py` `finish`: pauses pulled in, 0.28 s lead / 0.36 s tail, −18.5 LUFS, Opus) → `assets/voiceover/vo_cel.ogg`; script text updated in `tools/lessons.py`; Swiftee's lip-sync re-measured on the build; manifest row "Copied (File4…)". Was "शाबाश! आपने दहाई खोलकर घटाना सीख लिया!" - the old WAV and clip kept in `_vo_source/_old/` |
Verified: the celebration slide plays the new line, 0 console errors.

## Keypad: the ones digit first — 2026-11-17
| Asked | Status | How it is built |
|---|---|---|
| "we write numbers from ones to tens" - typing on the keypad should fill the इकाई box first | ✅ | `numpad` (place boxes): the first digit typed goes into the इकाई box (the "|" starts there), the second into the दहाई box; the answer is read tens-first for the check; ⌫ takes back the last digit typed. Third wrong attempt: the keys light the ones digit, then the tens digit, then ✓ |
Verified: P1 / P2 right and wrong paths (45: 5 then 4; 50: hints 0, 5, ✓), the digits land in the right boxes; 0 console errors.

## Dev menu: mute / unmute — 2026-11-17
| Asked | Status | How it is built |
|---|---|---|
| "add mute and unmute button in the dev menu so that I can test it better" | ✅ | A 🔊 / 🔇 button at the end of the dev nav bar (`?dev=1` / `?nav=1` only; children never see it). Muting silences the VO, the SFX, the music and the WebAudio tones (confetti, sky burst). The clips still play muted, so the VO-driven flow, the cues and the lip-sync keep their timing. The choice is remembered across reloads (localStorage `devMute`) |
Verified: mute, next slide, reload (stays muted), unmute; 0 console errors.

## File6's lead-review changes, where they fit this lesson — 2026-11-18
| From File6 | Here | How it is built |
|---|---|---|
| The table's ones further apart, a bigger tap area; only the दहाई / इकाई word lights (not the head strip) | ✅ | `table`, `headCount`, `beatCol` / `beatHead` are File6's (identical code before) |
| The + box only when blocks are to be added; the hand on the + to press (and on inactivity) | ✅ | T2 / T4: after the digits line; G1 / G2: after the build line. `childBuild`, `sources` are File6's |
| The hand on inactivity on every take-away step (and on opening a ten); on T2 / T4 the hand on the blocks as soon as «… हटाइए» ends | ✅ | `removeChild` is File6's (with this lesson's counting kept); `openChild`'s idle hand on every page; `handNow` on T4's ones / ten |
| The numbers light with the blocks | ✅ | `<role>_dg` cues (lessons.py): «इन 15 इकाई में से 6 इकाई …» lights 6's digit, «2 दहाई में से 1 दहाई» 17's 1 … (rm_ones, ones_left, rm_tens, tens_left) |
| The दहाई / इकाई words pulse with «… में X दहाई और Y इकाई» | ✅ | T2 («6 में सिर्फ 6 इकाई»), G1 («27 में 2 दहाई और 7 इकाई») - word times measured (`WT`); G2 / G3 / T4's take-away lines name no columns |
| T1 / T3 as File6's reference picture: no heading, the equation built with the VO, centred | ✅ | `pvStoryScene` and the STORY page are File6's - **without** the fading blocks (lead review: that is for File6 only) |
| T2 / T4: «25 − 6» centred; «= ?» joins on «हमें मिलीं» and the row glides left, still centred | ✅ | `eqIn` / `growEq`; the page-4 question (sub0) keeps its «= ?» |
| T2 / T4: «अब इस डिब्बे में 19 आएगा» removed - 19 fills the box on «…तो बचे 19» | ✅ | `story_b` gone (vo_t2_story_b / vo_t4_story_b unused); measured 3.93s / 4.33s |
| The options' idle pulse (soft, slow); MTG2A01_L03_S01's keypad with its hand | ✅ | `mcq` / `numpad` are File6's (this lesson's «शाबाश»-less line after a wrong answer kept); P1 / P2 `split: true` |
| A bigger table where nothing is built (G3, P1-P4) | ✅ | `PV_LAY.big`; the keypad pages' table as wide as its tens |
| Parts already on screen never pop again when the line changes | ✅ | `show()` |
| Not brought here (File6 only) | — | T3 / T4 made from G1, G1 deleted, the guided pages renamed, Rohan / Moni, Edge TTS lines, T4 built by the child (here it already is), the bundle opening on «एक बंडल में 10 …» (no such line here), the fading blocks |
Verified: every page (T1-T4, G1-G3, P1-P4) run through, right and wrong paths; 0 console errors.


## User fix — 2026-11-18 (2)
| # | Asked | Status | How it is built |
|---|---|---|---|
| 1 | "when we break the rod the group border made is smaller than actual group so fix it" | ✅ | the dashed ring round the opened ten (`app.js` `ring`) was sized with the old gap between cubes (`g`); the ones now stand further apart (`og`, from File6's 2026-11-17 change), so the ring held only 4 of each row's 5. It is sized with `og` now (the table keeps `og` beside `g`) |
Verified, muted (`--mute-audio`): T3's opened ten - all 10 cubes inside the ring, an even ~5.6 px margin on every side; 0 console errors. Cache stamp `?v=20261118b`.

## The ones digit lit too long — 2026-11-18
| Asked | Status | How it is built |
|---|---|---|
| «… X दहाई और Y इकाई …»: the ones digit stayed highlighted for seconds (the tens digit was fine) | ✅ | The tens digit went off as the ones digit lit, but the ones digit stayed on to the end of the line (and 0.7s after a step line). `lightDigit(card, which, on, ms)`: the ones digit (and each digit a step line lights) is now on for 1.1s - as long as the tens digit is. Measured on T2: tens 1.13s, ones 1.10s |
«5 इकाई में से 6 इकाई नहीं घटाई जा सकती» too (user 2026-11-18): the 5 lights 1.1s on «5 इकाई», then the 6 for 1.1s on «6 इकाई» (they stayed lit through the whole line).

## As File6's fixes of 2026-11-18 (the numbers said as words, the question's numbers)
| From File6 | Here | How it is built |
|---|---|---|
| P4 / P5: the question's numbers light as it is said, only at the start | ✅ | P3 / P4 here: «84 में से 46 घटाइए …» lights 84 then 46 (each 1.1s; measured 0.28s / 1.36s), «91 में से 14 …» 91 then 14 (0.28s / 1.44s); the 7s reminder says it without lights (`PROMPT_AT`) |
| A digit said as a word («शून्य इकाई») lights too | ✅ | T4 «यहाँ शून्य इकाई हैं …»: 30's 0 lights (1.1s) as the ones column beats. The other step lines here say their digits as numerals, so they already light |
Verified in the browser (on/off logged): P3 84 → 46, P4 91 → 14, T4 0 at «शून्य इकाई»; 0 console errors.

## Checklist fixes — 2026-11-18
| Checklist pointer | Status | How it is built |
|---|---|---|
| Title screen: the standard speaker button, 70 px | ✅ | `.sg-vo` 70 x 70 (was 58), its centre where it was |
| Title screen: the speaker is disabled (slightly greyish) while the VO is spoken, enabled again when it is over | ✅ | `.sg-vo.playing`: greyed, takes no tap; blue and live once the greeting ends. If autoplay is blocked nothing plays, so it stays live (its tap starts the greeting). Replaces the 2026-10-05 "never disabled" rule |
| Options come one by one accompanied with some SFX | ✅ | `mcq` `open()`: a soft pop with each card as it pops in (0, 0.12s, 0.24s - the cards' own stagger) |
Verified in the browser: 70x70 at the same place; greyed + untappable during the greeting, blue after; autoplay-blocked: live, greys on its tap; three pops 0.12s apart as the cards come in.

## The speakers are not tappable while a voice plays (File4's logic) — 2026-11-18
| Asked | Status | How it is built |
|---|---|---|
| "The speaker button should not be tappable while VO is playing" - as File4 (MTG204_L01_S01) | ✅ | File4's rule (its rounds 19 / 20): `body.spk-busy` - on while any clip plays (setPlaying), off 0.7s after it stops - greys every speaker (the cover's, the header chip, the teaching card's: opacity .45, greyscale) and takes its taps away; the gap between two lines never flashes it blue. A page that is still talking between its lines, or is solved, keeps it grey too (.chip-wait). Blue - and a tap replays the line - only while the page waits for the child. The page counts as talking from its first frame (no blue blink before its first line). The cover's earlier "grey while playing" rule is replaced by this |
Verified (speaker state traced every 40ms against the voice): cover - grey through the greeting, blue 0.7s after; G1 - grey through every line, blue only at the build / take-away / answer steps, grey once answered; no blink as a page opens.

## The play button greys while the greeting is replayed (File4's logic) — 2026-11-18
| Asked | Status | How it is built |
|---|---|---|
| As File4 (MTG204_L01_S01): once the greeting has ended the play button is there; tapping the speaker greys the play button until the line ends | ✅ | File4's round 26: the play button still appears for the first time when the greeting is over; after that a replay from the speaker turns it into the grey disabled disc (btn-play-round-waiting.svg - on screen, no tap, no pulse) together with the grey speaker; when the line ends it is live again (pop + pulse). `playLanding` + `.sg-btn.sg-shown.sg-waiting` |
Verified: live and pulsing → speaker tapped: grey disc, a tap on it does nothing → line over: live and pulsing again (both files).


## New recordings — 2026-11-18
| Asked | Status | How it is built |
|---|---|---|
| "replace the current VOs with the newer one" - keep the text as it is, as in File6 | ✅ | All 117 new takes (`assets/voiceover/voiceovers/*.mp3`) moved to `vo_source/recorded/` and put in with File6's `tools/import_vo.py`: each take keeps its own pace and pauses, only its ends are the lesson's (silence trimmed, 0.28 s lead / 0.36 s tail, -18.5 LUFS, Ogg/Opus). The old clips are kept in `vo_source/_old_2026-11-18/ogg/`; the 2026-10-29 WAVs (were `_vo_source/`) in `vo_source/_old_2026-10-29/` (git-ignored, 24 MB). `vo_rm_ones_less` / `_more` (never heard) keep their old clips. The text is unchanged (`tools/lessons.py`, the manifest) |
| The sync | ✅ | Every cue is now the time its word is said in the new take: `tools/vo_words.py` measures each clip's words (faster-whisper, word times snapped to where the voice comes in after a pause) into `tools/vo_words.json`; `frac()` lines the line's words up with them (a number as its Hindi word; one word heard as two, two as one; words a take leaves out skipped - e.g. P3 / P4's late lines no longer say «आपने सही संख्या चुन ली»). The hand-measured tables for the old takes (`MEASURED`, `WT`, `PROMPT_AT`) are gone; the cover's beats are measured too (glide 0.30, drop 1.80, lean 3.34, rise 3.88, open 4.48, take 4.94, cheer 5.50, end 6.02 s); the three transition headlines re-timed to the new clips (`PHASE_GATE_CUE_MS` 3310 / 3780 / 1100 ms); the end screen's lip-sync re-measured from the new `vo_cel` |

## Cover title: a little more space between the words — 2026-11-19

- User: "in the cover page increase little space between the words of title". The gap between the title's words is now the font's own space plus 0.12em (about 8px at the 64px title), in `app.js` (the arched title's `fit()`, `sp`). The arch and the title's place on the page are unchanged.
- Cache version `?v=20261119a`.

## SME feedback — 2026-11-19
| # | Page | Asked (SME) | Status | How it is built |
|---|---|---|---|---|
| 1 | Global · G1, G2, G3 | "When VO says «1 दहाई को यहाँ लाइए / लाते हैं», show the ghost animation of a tens rod, and when it says «तोड़ते हैं» break it into 10 unit blocks, with the same ghost animation" | ✅ | `PVK.ghostTen` (`app.js`, flag `data.ghost_ten` on G1–G3): a see-through copy of the last rod glides into the इकाई column (the cubes there make room), breaks into ten see-through cubes, fades; the real rods stay and the child then taps one. G1: on «1 दहाई» of `vo_g1_regroup` (4.9 s). G1–G3: also with every 7 s reminder `vo_idle_open`, on its «1 दहाई» (`cues.idle_open`, s) — in G2 / G3 that reminder is the only line that says it. No G recording says «तोड़», so the ghost breaks as soon as it lands. A tap on a rod clears the ghost at once. |
| 2 | T2 | "When VO plays «5 इकाइयों में से 6 इकाइयाँ नहीं घटाई जा सकती, चूँकि संख्या 6 बड़ी है और 5 छोटी।» number should highlight" | ✅ | 5 (of 25) on «5 इकाई», 6 on «6 इकाई» (as before), and now also the 6 on «6 बड़ी» and the 5 on «5 छोटी» (`cues.cant.big / small`, measured) |
| 3 | T3 | "Madhav's image and blocks should not come first; they come in sync when VO says «माधव के पास 30 blocks हैं…»" | ✅ | the portrait and the blocks come in on «माधव» of `vo_t3s_a_madhav` (`cues.build.who`, 2.98 s), not with «आइए, एक और उदाहरण…». T1 unchanged (its line starts with the name) |
| 4 | G1 | "Remove audio vo_g1_eq and update the audio vo_g1_correct" | ✅ | `vo_g1_eq` gone (card, clip, recording). New `vo_g1_correct` take: «शाबाश! 42 घटा 27 बराबर 15।» — its line text now says that, so 42, −, 27, =, 15 light on their words (as G2 / G3). `vo_g1_correct_late` (after a wrong answer) cut from the same new take, after «शाबाश!» |
| 5 | G2 | "When VO plays «पहले 53 बनाइए।», 3 and इकाई are highlighting — remove it" | ✅ | the build cue keeps only the tens light on «53»; the 3 and the इकाई column no longer light |
| 6 | P1 | "Update the audio vo_p1_sub" | ✅ | new take «इसमें से 58 घटाइए।» (line text matched) |
| 7 | P2 | "Update the audio vo_p2_sub" | ✅ | new take «इसमें से 35 घटाइए।» (line text matched) |

- New recordings from `assets/voiceover/new/` are in `vo_source/recorded/` (imported with `tools/import_vo.py`, as the rest); the replaced ones (mp3 + ogg) kept in `vo_source/_old_2026-11-19/`. Word times re-measured (`tools/vo_words.py`) for the four changed clips.
- VO manifest regenerated (155 rows, 116 recordings); asset sizes regenerated; cache version `?v=20261119b`.

## SME feedback (checked on a phone) — 2026-11-20
| Page | Asked (SME) | Status | How it is built |
|---|---|---|---|
| T4 | "«शून्य इकाई में से 7 इकाइयाँ घटाइए» pe numbers highlight nahi ho rahe" | ✅ | the take of `vo_t3_sub` says «…तो शून्य में से 7 घटाने हैं।» (the script said «तो पहले हम इकाई से घटाएँगे।» - its text now says what is heard): 30's 0 lights on «शून्य», 17's 7 on «7» (`cues.sub.z / o`) |
| G1 | "«2 में से 7 इकाइयाँ…» bolti hain tab bhi number highlight nahi ho rahe" | ✅ | `vo_g1_regroup` «2 इकाई में से 7 इकाई नहीं घटाई जा सकती…»: 42's 2 lights on «2 इकाई», 27's 7 on «7 इकाई» (`cues.regroup_dg`, as the other step lines) |
| G2 | "«पहले 53 बनाइए।» pe 5 aur दहाई dono highlight ho rahe hain - remove" | ✅ | that line lights nothing now (no digit, no column) |

- Cache version `?v=20261120a`; VO manifest regenerated (the `vo_t3_sub` text).

## QA bug sheet fixes (as File6's, 2026-12-01) — the inactivity ladder, the reveal, the speaker
| Bug (File6's sheet) | Status | How it is built |
|---|---|---|
| BUG_01 / 04 / 05 - irregular reminders, a chime all the time | ✅ | One inactivity ladder for every step (`idleLadder`), as agreed with the SME and the lead: 7s no action → the visual only (the hand / the pulse); 14s → the step's line; 21s → the line with the visual; then both every 7s; any action starts it again. One nudge chime per reminder (it was one per pulsing block, every 3s on T4). The + build, the take-away, opening a ten («अब 1 दहाई को इकाई में लाइए।» - the ghost ten still comes on its words), the cards and the keypad |
| BUG_02 - a speaker tap sometimes gave the reminder | ✅ | The chime (7s) and the line (14s) are apart; a speaker tap replays the page's own line and starts the reminders again from 0 |
| BUG_03 / 06 - the question kept coming after the reveal; no hand | ✅ | The reveal stops the reminders for good and puts the hand on the right card on every card page (G1 - G3, P3, P4); the speaker replays «सही संख्या … है» |
| BUG_07 - the speaker played an old line | ✅ | A reminder is no longer the page's line: the speaker replays the page's own last line (the question, a hint, the reveal) |
Verified in the browser (every sound, the hand and the pulses logged): T4 build - hand 7s, line 14s, both from 21s, one chime each; G1 opening a ten - the same, the ghost ten with the line; G1, P3 cards - pulse / question / both, after the reveal 25s of silence with the hand on the right card and the speaker → the reveal line; P1 keypad - 7s / 14s / 21s; T4 speaker tapped just after the chime → its own line, the visual 7s later; P3 after a hint and a reminder, the speaker → the hint; 0 console errors. Cache version `?v=20261201a`.
