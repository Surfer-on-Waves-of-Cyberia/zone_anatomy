# STALKER Zone Anatomy 

[Ukrainian Version](PROJECT_PLAN.ua.md)

## 1. Project Essence

This project is an attempt to revive a past passion for the *S.T.A.L.K.E.R.* universe (early-year design documents, builds, sketches and references, lore theories, contest books, modifications, and personal `gamedata` tweaks) in a new artistic reinterpretation, while simultaneously applying media informatics knowledge to create a new artifact for a portfolio.

**Focus on "archaeology" and the game's evolution.** The project relies on an archive of early ideas, documentation, scenes, references, and the community *around the classic trilogy* and its origins.

**Personal story — entry point into the profession.** My introduction to the game dates back to ~2011–2012. Curiosity about how everything works under the hood, `gamedata` tweaks, and installing and studying modifications became my first practical experience working with files, logic, and code.

The main value of the website is not a "file dump," but information architecture, cataloging, search, comparative analysis, visual presentation, and convenient navigation across diverse media materials.

---

## 2. Website Architecture

1. **Manifesto and Starting Point**
   - What this project is, why it was created, and how it combines an archive, artistic reflection, and a media informatics portfolio.
   - Personal story: getting to know *S.T.A.L.K.E.R.* in 2011–2012, contest books, theories around the lore, mods/`gamedata`, first code, and transition into media informatics.
   - Stance on *S.T.A.L.K.E.R. 2* and vision for the archive's development.

2. **Chronology and Context of the Era**
   - *S.T.A.L.K.E.R.* timeline: key stages and artifacts from the archive (from early concepts to *Clear Sky* and *Call of Pripyat*).
   - Parallel layer: other studio developments, technological and genre trends, competitors, and the gaming context of the time.

3. **Atlas of the Zone and Scenes**
   - Navigation by locations and scenes.
   - Linking text scenes, maps/schemes, sketches, and real photo references (for example, Dytiatky, Jupiter, Kopachi, anomalies, and infrastructure).
   - Comparing concepts, scenes, and references with how locations and events appeared in the games or mods.

4. **Under the Hood (Systems, Design Docs, Spreadsheets)**
   - Design docs, presentations, and archival documents.
   - Balance, economy, upgrade, smart terrain, simulation/A-Life, dialogue, and localization spreadsheets.
   - Technical and reference materials.

5. **Lore, Theories, and Modding**
   - Contest books, lore theories, hypotheses, and unrealized/changed storylines.
   - Story modifications and comparisons of "concept / release / fan interpretation."

6. **Community Archive, Contributions, and Contact**
   - How users from forums and modding can join: what is already there, where the "blank spots" are, how to suggest materials, clarifications, or descriptions.
   - Acknowledgments section and communication format with developers and the community.
   - Clear legal and ethical disclaimer regarding the non-commercial, archival-research nature of the project.

---

## 3. Working with the Archive

To avoid holding thousands of files and conversions in memory and prevent chaos with duplicates, a unified storage and cataloging system is introduced.

- `00_raw_vault/` — **untouched original**. An exact copy of the found materials. Nothing inside this directory is renamed or edited.
- `01_working_converted/` — **working conversions and extracts**. Copies converted into convenient formats are placed here while preserving the link to the source file.
- `02_site_ready/` — **materials prepared for the website**. Cleaned, selected, and formatted entities for publication.

Each key object or file receives a stable identifier so links are not lost during conversion or transfer between sections:

- `STK-DOC-XXXX` — document, presentation, spreadsheet, or reference guide;
- `STK-LOC-XXXX` — in-game location;
- `STK-SCN-XXXX` — specific scene or scenario element;
- `STK-REF-XXXX` — sketch, map, photo reference, or visual material;
- `STK-ERA-XXXX` — chronological milestone or period;
- `STK-MOD-XXXX` — fan modifications;
- `STK-LOR-XXXX` — fan books and theories.

Instead of manually searching through nested folders, a central index is maintained, generated and updated by a script:

- `id` — unique identifier;
- `raw_path` — path to the original in `00_raw_vault/`;
- `converted_path` — path to the working version in `01_working_converted/`;
- `era` — approximate period/stage;
- `tags` — tags;
- `status` — processing state;
- `duplicate_of` — `ID` of the primary material.

---

## 4. Community and Developers

- **Forums and community:** publishing an announcement demonstrating the project structure, examples of analyzed materials, and a list of "blank spots" (unknown dates, undeciphered scenes, missing context or document versions). A clear contribution format so the community can help substantively.
- **Developers:** open communication from the position of a researcher who carefully systematizes industry history and shares how their projects once became a catalyst for entering the profession. It is better to reach out once there is already a live prototype / vertical slice, rather than just an idea.
- **Legal and ethical correctness:** openly stating that the project is non-commercial and fan-research-based; does not claim authorship of official materials; is ready to consider remarks or remove specific materials at the request of rights holders.

---

## 5. Implementation Plan

1. **Step 0 — Safety and initial inventory:** create a backup copy, place existing files into `00_raw_vault/`, remove junk (`Thumbs.db`, `~$...`), generate the initial index, and check for duplicates.
2. **Step 1 — Conversion and search indexing:** convert key documents, spreadsheets, and references into readable and searchable formats in `01_working_converted/`, assign `ID`s, and add tags.
3. **Step 2 — Website skeleton and "Starting Point":** assemble the 6-section structure, write the manifesto and personal story (2011–2012, mods/`gamedata`, first code, media informatics).
4. **Step 3 — Vertical slice:** fully complete one illustrative case (for example, one location with scenes, sketches, references, and chronological context) as a template for the remaining pages.
5. **Step 4 — Publication, forums, and outreach to developers:** put the working version online, open a thread on relevant forums, and send well-thought-out messages to developers.
6. **Step 5 — Continuous filling:** weave newly downloaded materials, books, theories, mods, and comparisons of the era into the already built architecture.

## 6. Reference Sources, Communities, and Contacts (Ukrainian-language and International Focus)

*Note: the project deliberately focuses on the Ukrainian-language community, international open knowledge bases, and official developer channels; before publishing external links to archives or builds, their relevance should be checked and copyright rules followed.*

### 6.1. Developer Contacts
- [Official GSC Game World Contacts](https://www.gsc-game.com/contacts/)
- [Contacts on the Classic S.T.A.L.K.E.R. Line Portal](https://soc.stalker-game.com/?page=contact_us)
- [Official S.T.A.L.K.E.R. Discord](https://discord.gg/stalker)

### 6.2. Overview Bases, Design Docs, and Builds
- [S.T.A.L.K.E.R. Wiki (Design documents)](https://stalker.fandom.com/wiki/Design_documents)
- [S.T.A.L.K.E.R. Wiki (Builds)](https://stalker.fandom.com/wiki/Builds)
- [S.T.A.L.K.E.R. Wiki (Category: Builds)](https://stalker.fandom.com/wiki/Category:Builds)
- [STALKER Developers Library](https://github.com/FaberTheCatgirl/stalker-wiki/blob/master/README.md)

### 6.3. Modifications and Ukrainian-language Communities
- [S.T.A.L.K.E.R. Wiki (Modifications)](https://stalker.fandom.com/wiki/Modifications)
- [Stalker-News Forum](https://stalker-news.info/forum/)
- [Stalker-News Forum (Ukrainian Localizations for Modifications)](https://stalker-news.info/forum/ukrainizatory-dlia-modyfikatsij/)
- [SBT Localization (Modifications in Ukrainian)](https://sbt.localization.com.ua/project/s-t-a-l-k-e-r-modifikatsiyi-ukrayinskoyu-movoyu/)