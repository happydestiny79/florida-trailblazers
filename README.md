# Florida Trailblazers

**Florida Trailblazers: The Stolen Founding Stone** (version 9) is a finished, self-contained HTML5 game for Florida 4th-grade Social Studies. Players travel early Florida, read maps, collect clues, and catch a fictional thief. The history is real; the case is made up.

Version 3 added painted character portraits with expressions, interviews, dossiers, warrants, a torn map, a magnifier, a villain map, a local leaderboard with share codes, team mode, ranks, and an avatar builder.

**Version 4 — Local Flavor:** At all seven stops, students explore **Local Flavor** scenes with 22 real, properly licensed photos (food, landmarks, wildlife, culture). They can tap vocabulary words, hear flavor clues from witnesses, browse a **photo album**, try an optional **Spot it** bonus, and open a **Photo Credits** screen. For photo attribution, use the in-game Photo Credits screen (also summarized in `game/CREDITS.md` and `game/photo-credits.json`).

**Version 5 — Painted detectives:** Students pick from **24 painted kid detectives** (about ages 8–10), each with **three expressions**. The **painted avatar picker** uses Florida-themed backdrops; progress shows on a **Detective ID card** with earned badges and a **case-complete stamp**. Saves that still use the old SVG avatars **auto-migrate** to the closest painted match (with SVG fallback if a portrait file is missing).

**Version 6 — Read-aloud:** Read-aloud uses the browser’s built-in speech synthesis (Web Speech API)—no audio files and no dependencies. **🔊** buttons appear on story text, questions, each answer choice, clues, and Local Flavor; words highlight as they are read (or the whole block if the device cannot track words). **Read to me** auto-reads each new screen, with **Slow** or **Normal** speed on the title screen, in-game **Menu**, and **Teacher** view (class default plus per-student). Tapping a vocabulary word still opens the meaning and also reads the word and definition aloud. Controls stay hidden when speech is not supported. On **iOS**, the first auto-read may need one extra tap before speech starts (a platform quirk).

**Version 7 — The Swamp Fox Heist:** A kid-safe comic storyline adds the **Swamp Fox**, a raccoon-masked thief, as an optional bonus chase. He leaves calling cards; a **Closing in** meter tracks the pursuit. When students corner him, a capture scene adds his **mugshot** to the **Detective ID card**. Henchmen **Gator Gil** and **Minnow** join the fun. Original **Web Audio** music and SFX are **off by default**, with **Music** and **Effects** sliders plus a teacher **Classroom quiet** switch.

**Version 8 — Florida Field Journal + mini-games:** Collect **9 painted journal cards** with kid-level read-aloud facts about Florida history and nature. Teachers get a **progress** view of journal collection. Two optional mini-games—**Marsh Canoe Dash** and **Place the Landmarks**—add movement and map skills practice.

**Version 9 — Painted title screen:** The home screen is redesigned for younger players. A **painted hero** shows Penny Pinch and kid detectives at the Castillo; **painted icons** replace emoji on the main controls. A large **New case** button leads the layout, with a **2×2 tile grid** for My Detective, Class & Leaderboard, Field Journal, and Swamp Fox. **Teacher**, **Read aloud**, and **Sound** move to a compact icon bar at the top. Styles live in `game/title.css`; art in `game/assets/img/title/`. Credits for the new title art are in [`game/CREDITS.md`](game/CREDITS.md).

**Version 10 — Read to me:** A single discreet floating **Read to me** button replaces per-item speaker buttons. Students tap a paragraph, clue, or question to hear it read aloud; **Read to me** still auto-reads each new screen when enabled.

**Version 11 — Case 2 (Tampa Bay):** A **painted case picker** on **New case** lets students start **Case 1: The Stolen Founding Stone** (fully playable) or **Case 2: The Cigar Box Code** (Tampa Bay and Ybor City). Case 2 chapters 1–2 are playable at **Weedon Island / Safety Harbor** and **Fort Brooke**, with a **painted Tampa Bay explorer map** (coastline from USGS; markers at real lat/long). Chapters 3–5 (Plant Hotel, Ybor City, Port of Tampa) end with a **Coming soon** cliffhanger after chapter 2. **Per-case saves**, **Field Journal**, and **Teacher** view track each case separately; older Case 1 saves auto-migrate.

**Version 12 — Grade 4 only:** The game now targets **Grade 4 only** (all Grade 3 Social Studies and ELA tags removed). Alignment uses **Florida 2026 Social Studies** standards and **B.E.S.T. ELA 2025** Grade 4 benchmarks. Two items were rewritten for Grade 4 (Fort Mose “Sum It Up” summary, treaty “Text Features”); two new items were added (**Who Are the Seminoles?**, **Word Parts** trans+port). The Tampa Bay map clue uses a **compass rose** and **scale bar**; the Fort Brooke print date is corrected to **1837**. **Teacher** view has unified Grade 4 SS and ELA benchmark tables with coverage counts. See [`game/STANDARDS_COVERAGE.md`](game/STANDARDS_COVERAGE.md) (**21 of 70** Grade 4 SS benchmarks; **8 of 14** Grade 4 Reading/Vocabulary ELA benchmarks).

**Version 13 — Case 2 Chapter 3:** **Case 2, Chapter 3: Henry Plant and the Tampa Bay Hotel** (“The Railroad and the Silver Towers”) is now playable—railroad history, the Tampa Bay Hotel, primary sources, and a bridge toward Ybor City. Chapters 4–5 remain **Coming soon…**. **Detective Field Journal Entry** (Chapter 3) gives guiding questions, sentence starters, and a saved writing area (shown in the Field Journal and Teacher view); a real entry earns one extra **Plant Express: Silver Minaret Run** bonus play. The canvas bonus unlocks after Chapter 3, with capped replays and personal-best tracking (`ftb_ch3_bonus_v13`). v12 Case 2 saves parked on the old Chapter 2 cliffhanger continue into Chapter 3. Six new public-domain historical photographs are documented in [`game/CREDITS.md`](game/CREDITS.md).

**Version 14 — Case 2 Chapter 4 (Ybor City):** **Case 2, Chapter 4: Ybor City** is now playable—12 scenes on cigar workers, immigrants, mutual-aid clubs, lectors, and brick-street culture, aligned to **Grade 4 Social Studies** and **B.E.S.T. ELA** benchmarks. Eight **local Wikimedia Commons** photographs support Ybor City flavor and journal cards. **Detective Field Journal Entry** (Chapter 4) adds guiding questions and sentence stems (`ftb_ch4_bonus_v14`). The illustrated canvas mini-game **Ybor Street Cart: Heritage Kitchen** unlocks after Chapter 4 (capped replays; journal entry earns one bonus play). **Teacher** view adds a Chapter 4 journal-entries table with **CSV export**. v13 Case 2 saves parked on the Chapter 3 cliffhanger (`c2ch3_end`) migrate forward with no wipe. Chapter 5 (Port of Tampa) remains **Coming soon…**. Verified: **40/40** Playwright checks, **0** console errors, **0** 404s.

Attribution and fact-review notes live in [`game/CREDITS.md`](game/CREDITS.md) and [`game/FACT_CHECK.md`](game/FACT_CHECK.md).

**Play it:** https://happydestiny79.github.io/florida-trailblazers/

The site is the [`game/`](game/) folder (`index.html`, stylesheets, `js/`, and `assets/img/`). There is no build step. Paths inside the game are relative, so it works at that GitHub Pages subpath. GitHub Actions publishes the `game/` folder on every push to `main`.

## Temporary debug: report a problem (teachers)

Append **`?debug`** to the game URL (for example `…/florida-trailblazers/?debug`) to show a small **🐞 Report** button. Use it on phones that block OS screenshots to capture the screen, add a short note, and save or share a PNG. This mode is temporary for field testing; students should use the normal URL without `debug`.

## If the site does not appear after the first merge

In this repository, open **Settings → Pages** and set **Source** to **GitHub Actions**. The deploy workflow cannot publish until Pages uses that source. After saving, re-run **Deploy static content to Pages** from the Actions tab, or push another commit to `main`.
