# Kew examples: English sources read in The National Archives' catalogue

**Version:** 1.0.10012  
**Created:** 2026-11-21 17:35 MET, Chat 50  
**Updated:** 2026-12-01 10:16 MET, Chat 50  
**Author:** Tineke (Mother10) | Assisted by👽: Claude AI (Chat 50, Opus 5.5)  
**Contact:** mothertien @ gmail .com (no spaces)  
**Copyright (c) 2026 Tineke Kosmis | GPL v3.0**  
**Purpose:** A record of what was found on the website of The National Archives (Kew, UK) on 21 Nov 2026, with the link of every page, so that we can return to it. These are the first sources from outside the Netherlands to test the source chain on (open point O.10 of Brother 48). Made on Tien's request of 21 Nov 17:31: "when you find a page with important info, can you somehow save the link to that page with what you found there … If you find a real source including people info etc we could maybe use that for an example (later) but if we want to we need to keep what we find." Read by Brother 50 in the browser pane of the desktop app.  
**Status:** original working file, published as it was made on 21 Nov 2026, with our comments and mistakes left in. Added later, and marked so: this status, the new privacy line below and two names replaced (27 Nov).  
**Edge cases:** this file is older than the country files and has no table "the edge cases in one list". Its edge cases are in the block of each record, and together in part 4 ("What the records show") and part 5 (the open points KQ.01 to KQ.20).  
**Privacy:** the records in part 3 carry real names, as the catalogue shows them, and they are kept as found. Rule for showing this file (Tien, 26 Nov 11:48 and 27 Nov 10:33): a person born after 1925, or a person of today who made or gave the records, is written [name]; everyone else stays as found. Two names were replaced for this (GB.16, GB.29); each block says so. Before a record is used in a post or in the spec as a worked example, its names are still changed, as in EXAMPLE-DATA.  
**Later:** the records of part 3 can go into EXAMPLE-DATA as the first English documents.

## Version History

- **v1.0.10012** (2026-12-01 10:16, Brother 50) - The example IDs renumbered (Tien 30 Nov 18:24 to 18:58: "I thought we decided that we would use the real country codes for the examples"; 18:44: Matricula AT, the Polish archive PL, FamilySearch its own code). Every example now has the code of the country of the website where it was found and a number (row 26 of SOURCE-EXAMPLES, now for all research files): GB, DE, AT, PL, FR, US, and FS for FamilySearch. Done once by script (`conv_ids2.py`) from the checked table ID-MAP (build 10001); 141 IDs changed, 0 ranges rewritten. The version history above this line keeps the old IDs, because it records what was done at the time. Old → new in this file: K.01 → GB.02, K.02 → GB.13, K.03 → GB.03, K.04 → GB.14, K.05 → GB.15, K.06 → GB.04, K.07 → GB.16, K.08 → GB.06, K.09 → GB.17, K.10 → GB.05, K.11 → GB.18, K.12 → GB.19, K.13 → GB.20, K.14 → GB.07, K.15 → GB.21, K.16 → GB.22, K.17 → GB.08, K.18 → GB.23, K.19 → GB.09, K.20 → GB.24, K.21 → GB.01, K.22 → GB.25, K.23 → GB.11, K.24 → GB.12, K.25 → GB.26, K.26 → GB.27, K.27 → GB.10, K.28 → GB.28, K.29 → GB.29. Nothing else changed.
- **v1.0.10011** (2026-11-30 10:49) - Tien 30 Nov 10:49: "I thought we had taken out modern/recent names … but I still see the recent transcriber names?" The names of the volunteers who transcribed the FreeREG records (K.24, K.25, K.26) replaced by [name]: they are people of today, and the rule of 27 Nov leaves them out. They were missed on 27 Nov because the check looked for years, not for the word "Transcribed". Nothing else changed.
- **v1.0.10010** (2026-11-27 15:31,) - Tien 27 Nov 15:30 (Nr07): in part 1 and 1a, the mentions of two other files without their version, because the version comes out of the file names before uploading. Nothing else changed.
- **v1.0.10009** (2026-11-27 10:36) - For showing the file as the original working file (Tien 27 Nov 10:33: "Yes do so", and "I dont think these files need that style trick at the top"). The style block at the top removed. New lines at the top: status, where the edge cases are, and the rule for names (after 1925, and people of today). K.07: the name of the man naturalised in 1949 replaced by [name] (his year of birth is not given and may be after 1925). K.29: the name in the title of the collection replaced by [name] (she may be a person of today who gave the photographs). Nothing else changed.
- **v1.0.10008** (2026-11-21 18:58) - Tien uploaded at 18:57 a screenshot she made of the Gazette page 4544 of 16 June 1911 (her file "2026-11-21_18_09_50-.png"): "While you were working i managed to grab 1 screenshot of a newspaper page, does this help?" K.21 now has the notices b and c in full, read from her screenshot, and the other notices of the page; new edge cases; new open point KQ.20.
- **v1.0.10007** (2026-11-21 18:40) - Tien, 18:38: "ok i am eating so you can continue". New: K.26 (FreeREG: three burials of an Eliza Taunton in one village, one aged four days), K.27 (a deed of 1828 or later reciting a marriage settlement of "1745/6": the old-calendar double year), K.28 (a draft deed of 1843 with deleted dates and names), K.29 (a wedding photograph with names, 1920s). Part 1a: `CHURCH_BOOK`, `SINGLE_DEED`, `PHOTOGRAPHS`, `NEWSPAPER` brought up to date; part 4: the double year is found. New open points KQ.16 to KQ.19.
- **v1.0.10006** (2026-11-21 18:35) - Tien, 18:34: "So do a few more lines while I wait". New: K.25 (FreeREG: banns and marriage of James Taunton and Elizabeth Packham, Deal 1805, three records; perhaps the couple of K.14). Part 1a: `CHURCH_BOOK` brought up to date. New open points KQ.14 and KQ.15.
- **v1.0.10005** (2026-11-21 18:21) - Tien, 18:18: "We can keep going … just the names of those who marry, without anything else, cannot create a TRACE and SNAPSHOTS." New: K.23 (FreeCEN: a whole household of the 1891 census, with FreeCEN's own citation in the style of Evidence Explained), K.24 (FreeREG: one baptism transcribed twice, with a reader's question mark). Part 1a: `CHURCH_BOOK` and `CENSUS` brought up to date; K.22 marked as an index only. New open points KQ.12 and KQ.13.
- **v1.0.10004** (2026-11-21 18:12) - Tien, 18:07: "We can keep going … If there are no names etc, it cannot be used as a real example, only to check the levels" (said of K.20). New: K.21 (two notices in The London Gazette of 1911: a change of name and a dead man's estate, on one page), K.22 (FreeBMD: the search for the marriage of the divorced couple of K.11, with its result and edge cases). Part 1a: the rows `JOURNAL`, `CIVIL_REGISTER`, `CIVIL_REGISTER_OFFICES` and `DATABASE` brought up to date; K.20 marked as a level check only. New open points KQ.09 to KQ.11.
- **v1.0.10003** (2026-11-21 18:01) - On Tien's question of 21 Nov 17:59 ("Could you find records for all sources we have in the vertical part of that table in paragraph 2 of source-path-table? … the nomal things too, like BIRT MARR, DEAT"). New part 1a: one row per row of SOURCE-PATHS-TABLE-B49-10006, part 2, with the record found or where it can be found. New records K.18 (a family Bible, as a typed copy), K.19 (an emigrant's letter, as a transcript), K.20 (a wedding photograph without names or date).
- **v1.0.10002** (2026-11-21 17:50) - On Tien's wish of 21 Nov 17:46 ("keep going, the more different ones the better … also edge cases … grab all info for that specific person"). K.02: the full description of the ship's medical journal, every sailor, and a table of seven edge cases. New records K.11 to K.17 (a divorce file, a will with three spellings of one name, a Royal Marine's attestation, two settlement examinations, a maintenance agreement of 1595, a will in the National Library of Wales). Part 4: points 10 to 13, and what was looked for and not found. Part 5: KQ.05 to KQ.08.
- **v1.0.10001** (2026-11-21 17:35) - First version: two help pages (part 2), ten records (part 3), what they show (part 4), open points (part 5).

---

## 1. How to read this file

- Each record has an ID: **GB.nn**, GB being the country of the website where it was found (Tien 30 Nov 18:44). Until 1 Dec the records were K.01 to K.29; the old → new list is in the version history. The numbers do not run in order through this file, because twelve records already had their GB number in SOURCE-EXAMPLES.
- Every record has its link, the path as the catalogue shows it in its line "You are in" (top to bottom, separated by ›), the fields of the record, and how the path would be written with our levels.
- "Our levels" uses the source chain as it stood on 21 Nov in the source design post (build 10008; seven fixed levels, three floating ones), with the decisions of 21 Nov (a `PHRASE` under `LEVEL` for the archive's own word, the value `OTHER`).
- Kew's own words for its levels (from part 2): Department, Division, Series, Sub-series, Sub sub-series, Piece, Item. "Held by" is the archive.
- 🔶 marks a mapping that Brother 50 chose and that is open for Tien's check.

## 1a. Which rows of the source paths table have an English record

Tien's question of 21 Nov 17:59: find a record for every row of SOURCE-PATHS-TABLE (build 10006), part 2, also for the plain births, marriages and deaths. ✅ = a record about one person (or one event) is here; 🟡 = a record is here, but it is a whole volume or list, not one person; ⏳ = not yet, needs another website (each new site needs Tien's approval in the browser); ⛔ = no English counterpart, or cannot be a public record.

| Row (key) | Record here | Still to do |
|---|---|---|
| `CHURCH_BOOK` | ✅ GB.12 (one baptism, with parents, abode and occupation), ✅ GB.26 (banns and marriage, with witnesses), ✅ GB.27 (burials, with age and abode), all FreeREG | — |
| `CHURCH_BOOK_ARCHIVE` | 🟡 GB.06 (a baptism register in Birmingham) | ⏳ one entry from it: FreeREG |
| `CIVIL_REGISTER` | 🟡 GB.25 (marriage index entries, FreeBMD: only names and a reference, no certificate; Tien, 18:18: "they dont give you the actual record") | ⛔ the certificates themselves are sold by the General Register Office |
| `CIVIL_REGISTER_OFFICES` | 🟡 GB.25 (the districts of Birmingham and London, with the years they existed) | — |
| `SINGLE_DEED` | ✅ GB.10 (an assignment reciting older deeds), ✅ GB.28 (a draft settlement) | — |
| `NOTARY` | — | ⛔ England has hardly any notaries; maybe a notarial act in a record office |
| `COURT_FILES` | ✅ GB.02, GB.17, GB.19 (wills), GB.18 (divorce), GB.22 (maintenance) | — |
| `POPULATION_REGISTER` | — | ⛔ England had no population register |
| `CENSUS` | ✅ GB.11 (one household of 1891, every person with age, occupation and birthplace, FreeCEN); 🟡 GB.03 (a district of 1911) | — |
| `ARCHIVE_GENERAL` | ✅ GB.13, GB.14, GB.15, GB.16, GB.05, GB.20, GB.07, GB.21 | — |
| `NEWSPAPER` | — | ⏳ Welsh Newspapers Online (free, National Library of Wales, https://newspapers.library.wales): on 21 Nov 18:39 the site showed a robot check ("Even geduld…", status 403), which only Tien may answer. Not tried further. |
| `JOURNAL` | ✅ GB.01 (The London Gazette, 1911) | — |
| `BOOK` | — | ⏳ a printed parish or family history, for instance at the Internet Archive |
| `DATABASE` | ✅ GB.25 (FreeBMD is a database of transcriptions of an index) | — |
| `WEBSITE` | — | ⏳ a grave on a gravestone website, for instance |
| `CEMETERY` | 🟡 lists of gravestone inscriptions found (part 3, under GB.24) | ⏳ one stone |
| `PHOTOGRAPHS` | ✅ GB.29 (a wedding photograph with names, 1920s); 🟡 GB.24 (no names, no date: Tien, 18:07: "only to check the levels") | — |
| `LETTERS` | ✅ GB.09 | — |
| `FAMILY_BIBLE` | ✅ GB.23 | — |
| `ORAL` | — | ⛔ something told is never a public record |
| `OWN_FILING` | — | ⛔ the user's own filing; the picture of Albert's tree (findings 9.3) is the example |

## 2. Help pages

### 2.1 Citing records in The National Archives

**Link:** https://www.nationalarchives.gov.uk/help-with-your-research/discovery-help/citing-records-national-archives/

What it says, in short (paraphrased):
- A brief citation has three parts: the institution that holds the records, the full catalogue reference, and an "internal identifier" (folio, page, docket, membrane or other number inside a box, volume, file, bundle or roll).
- The reference reflects the structure of the catalogue: department code (letters, e.g. `WO` War Office), series number (`WO 32`), piece number (`WO 32/7114B`), item number (`HO 42/15/7`). Cite the lowest level available.
- A piece is typically one file, volume, roll, box or digital object; an item is a part of a piece: a letter, a report, a small bundle, an entry in a register.
- Internal numbering is written after a comma, with fixed abbreviations: p/pp (page), f/ff (folio), no/nos (number), m/mm (membrane), rot/rots (rotulus), col/cols (column), and r/v/d for recto, verso, dorse. Example: `CO 5/690, pp 143-149`; `SP 52/40, f 21r`.
- The 1911 census is cited by schedule: `RG 14/26288, Sch 227`; the 1921 census by district and schedule: `RG 15/12199, ED 7, Sch 43`.
- When a record has no numbering: the shortest description that finds the part, for instance the date of a letter and the names of the writers: `PRO 1/3, 25 June 1840, Workmen to Palgrave`.
- A full first citation: `The National Archives of the UK (TNA): CO 5/690, pp 143-149`; later: `TNA: CO 5/690, pp 143-149`.
- A web page of the catalogue is cited with the name of the site, the part of the site, the reference, the title, the covering dates, the field used, the web address and the day it was seen.

**What this means for us:** their three parts are exactly our three places: the institution is the `REPO`; the catalogue reference is the chain of `SOUR` records (with the `CALN`); the internal identifier is the citation (`PAGE`, `ENTRY`). Their abbreviations (f, m, rot, Sch) are what a user types in `PAGE`.

### 2.2 Glossary for Discovery

**Link:** https://www.nationalarchives.gov.uk/help-with-your-research/discovery-help/glossary-for-discovery-our-catalogue/

The glossary has twelve terms. Seven are levels of the catalogue, five are not:

| Kew term | What it is (paraphrased) | Ours |
|---|---|---|
| Archive (held by) | the organisation that holds the records | `REPO` |
| Catalogue reference | the same as document reference | — |
| Document reference | the unique code of a document, e.g. `WO 95/234` (department, series, piece); other archives use other shapes, e.g. `COL/CN/05/018` | `CALN` |
| Department code | the top level: the department that held the records before Kew | `COLLECTION` |
| Division | an administrative section of a department, one level down | `ISSUER`, or `SERIES` (see part 4, point 2) |
| Series | the main grouping of records with a common function or subject | `SERIES` |
| Sub-series | a smaller grouping | `SERIES` under `SERIES`, or a floating level (see part 4, point 3) |
| Sub sub-series | a smaller grouping again | the same |
| Piece | usually the unit that can be ordered: a folder, file, volume or box | `VOLUME` or `CONTAINER` |
| Item | a part of a piece: a page, a folder or a bundle | `PAGE`, or the citation |
| Record creator | the institution or person that made the record, often not the one that holds it | `ISSUER` |
| Subject | tags, such as railway or education | not a level |

A seven-level list of the same catalogue (Department, Division, Series, Subseries, Subsubseries, Piece, Item, of which department, series and piece are required) stands in Kew's guidance for government bodies: https://cdn.nationalarchives.gov.uk/documents/information-management/guidance-on-providing-information-about-your-records.pdf (found by web search, not opened in the browser).

## 3. The records

### GB.02 A will, 1454

**Link:** https://discovery.nationalarchives.gov.uk/details/r/D968775 (Kew's own example on the citing page)  
**Path:** The National Archives' catalogue › PROB - Records of the Prerogative Court of Canterbury › Division within PROB - Wills and Letters of Administration › PROB 11 - Prerogative Court of Canterbury and related Probate Jurisdictions: Will Registers › PROB 11/4 - Name of Register: Stokton  
**Reference:** PROB 11/4/1 | **Description:** Will of Thomas Aleyn, Leather Seller of London | **Date:** 09 August 1454 | **Held by:** The National Archives, Kew | A digital image can be bought as a PDF.

| Step | Ours |
|---|---|
| The National Archives, Kew | `REPO` |
| PROB, Prerogative Court of Canterbury | `COLLECTION` (it is also the court that made the records; see part 4, point 2) |
| Division: Wills and Letters of Administration | `SERIES` 🔶 (a division by kind of record) |
| PROB 11, Will Registers | `SERIES` |
| PROB 11/4, register "Stokton" | `VOLUME` |
| PROB 11/4/1, the will of one man | citation: `ENTRY` (or a record of its own when several traces use it) |

### GB.13 A ship's medical journal, 1844

**Link:** https://discovery.nationalarchives.gov.uk/details/r/C4107136 (Kew's own example on the citing page; also found by Tien)  
**Path:** The National Archives' catalogue › ADM - Records of the Admiralty, Naval Forces, Royal Marines, Coastguard, and related bodies › Division within ADM - Records of Medical and Prisoner of War Departments › ADM 101 - Admiralty and predecessors: Office of the Director General of the Medical Department of the Navy and predecessors: Medical Journals › Subseries within ADM 101 - Select Journals. HM Ships  
**Reference:** ADM 101/101/1 | **Description:** Medical journal of HMS Formidable, from 1 January to 22 April 1844, by Thomas H. Keown, surgeon, during which time the ship was employed in the Mediterranean. Then a list of folios per patient, for instance "Folios 6-12: Edward Wright, aged 19, Boy …" and "Folios 49-52: Allan Fallack, aged 24, Ordinary Seaman …" | **Date:** 1844 | **Held by:** The National Archives, Kew | Not digitised; can be seen at Kew or copied on request.  
**Kew's citation of it:** "ADM 101/101/1 Medical journal of HMS Formidable, ff 49-52, 1844".

| Step | Ours |
|---|---|
| The National Archives, Kew | `REPO` |
| ADM, Admiralty | `COLLECTION` |
| Division: Medical and Prisoner of War Departments | `ISSUER` 🔶 (here it is the department that made the records) |
| ADM 101, Medical Journals | `SERIES` |
| Subseries: Select Journals. HM Ships | `SERIES` under `SERIES` |
| ADM 101/101/1, the journal of HMS Formidable | `VOLUME`. The piece ADM 101/101 is not shown in the path: a step skipped by the archive itself. |
| ff 49-52, one sailor | citation: `PAGE ff 49-52` |

**The full description, as the catalogue gives it** (copied 21 Nov 17:46, on Tien's wish: "grab all info for that specific person"; the medical words are the surgeon's own):

- Folios 1-4: Copy of daily sick list. Folio 5: Blank.
- Folios 6-12: Edward Wright, aged 19, Boy; enteritis, later chronic peritonitis and ascites; put on sick list 1 January 1844, sent 7 April 1844 to Malta Hospital and invalided there on 12 April 1844.
- Folios 13-16: William Bigg, aged 25, Carpenter's Crew; rheumatismus (wrist joints and right knee hot and swollen); put on sick list 29 December 1843, discharged 7 February 1844 to duty.
- Folio 17: James Sydie, aged 34, Able Seaman; taken ill at Athens; aneurisma aorta: while carrying his mess mate into the sick bay he was attacked with violent haemorrhage and died within minutes; put on sick list 12 January 1844, died 12 January 1844.
- Folio 17: W. K. White, aged 46, Carpenter; fractura fibula, struck by a piece of wood (right fibula); put on sick list 17 January 1844, discharged 24 March 1844 to duty.
- Folio 18: John Brown, aged 48, Able Seaman; vulnus manus: right hand forced into the main topsail block on the main yard, parts of three fingers lost; put on sick list 5 January 1844, discharged 28 February 1844 to duty, invalided 12 March 1844 and received a pension ticket.
- Folios 19-20: Stephen Whitmarsh, aged 42, Ship's Cook; peritonitis; put on sick list 1 February 1844, discharged 8 February 1844 to duty.
- Folios 20-25: Joseph Ward, aged 19, Boy; taken ill at Athens; pericarditis et rheumatismus; put on sick list 31 January 1844, died 12 February 1844.
- Folios 25-36: James Felton, aged 17, Boy; taken ill at Athens; pericarditis et rheumatismus, after a contusion of the right ankle; put on sick list 9 February 1844, died 5 March 1844.
- Folios 36-38: Joseph Holden, aged 34, Gunner's Mate; taken ill at Athens; concussio cum ebrietate: back from shore leave drunk, fell down the ladder and struck his head on the chain cable; put on sick list 29 January 1844, discharged 9 February 1844 to duty.
- Folios 38-42: James Sharp, aged 23, Able Seaman; taken ill at Athens; icterus; "a dark complexion and short stature"; put on sick list 5 March 1844, discharged 16 April 1844 to duty.
- Folios 43-46: William Hughes, aged 20, Ordinary Seaman; taken ill at Athens; rheumatismus; put on sick list 5 March 1844, discharged 11 April 1844 to duty.
- Folio 47: George Percey, aged 28, Able Seaman; fractura radii, received 17 December 1842, discharged to duty 18 February 1843; since then refused to use his hand; put on sick list 17 December 1842, invalided 12 April 1844.
- Folio 47: William Lavis, aged 38, Marine; varicose ulcers of the right leg; put on sick list 8 March [1844], invalided 12 April 1844.
- Folio 47: James Bray, aged 26, Landsman; right inguinal hernia, from lifting part of the chain cable; put on sick list 2 January 1844, invalided 12 April 1844.
- Folios 47-48: Thomas Pechell, aged 39, Captain of Top; rheumatismus; put on sick list 15 December 1843, sent 7 April 1844 to Malta Hospital.
- Folios 49-52: Allan Fallack, aged 24, Ordinary Seaman; taken ill at sea; phthisis; three times on the list in the last twelve months with ulcers of the leg; put on sick list 16 January 1844, sent 7 April 1844 to Malta Hospital.
- Folio 52: Nosological return of cases mentioned in the journal.
- Folio 53: List of men who received wounds or hurts between 1 January and 22 April 1844: **John Brown (2nd)**, aged 48, Able Seaman, pension certificate 12 March 1844, hurt on 5 January 1844; **James Bray, aged 23**, Landsman, pension certificate 5 January 1844, hernia received **3 December 1842**; **George Percey, aged 30**, Able Seaman, pension certificate 12 April 1844, fracture of the **left** radius on 17 December 1842.
- Folios 53-56: Surgeon's general remarks (advice to captains too often rejected; flannel waistcoats; ventilation by hot air; training of the new sick berth attendants).

**Edge cases in this one document:**

| Nr | What | Why it matters for us |
|---|---|---|
| a | Two men on folio 17, four on folio 47 | Several traces share one page: the page becomes a `PAGE` record (rule of thumb in the post) |
| b | "John Brown (2nd)": two men of the same name on one ship | The document itself tells them apart with a mark; the mark belongs to the name as written |
| c | James Bray: "aged 26" (folio 47) and "aged 23" (folio 53); hernia from lifting the cable, put on the list 2 Jan 1844, against hernia "received 3 December 1842" | Two statements of one document that disagree: a `DOUBT` inside one trace |
| d | George Percey: "aged 28" (folio 47) and "aged 30" (folio 53). Folio 47 says "the radius" without a side, folio 53 says "the left radius": that is more detail, not a conflict. (Brother 50 said in the chat of 21 Nov 17:46 that the side differs; that was wrong.) | An age that disagrees: a `DOUBT`; a detail that only one statement gives: no conflict |
| e | "8 March [1844]": the year in square brackets was added by the cataloguer | A value that is not in the original: who added it must be clear (the catalogue, not the surgeon) |
| f | George Percey on the sick list since 17 December 1842, before the journal's period (1 January to 22 April 1844) | An event of a person before the period of the source |
| g | James Sydie: taken ill and died on the same day | Two events with one date |

### GB.03 The 1911 census

**Link:** https://discovery.nationalarchives.gov.uk/details/r/C11328016 (the piece of Kew's citing example `RG 14/26288, Sch 227`)  
**Path:** The National Archives' catalogue › RG - Records of the General Register Office, Government Social Survey Department, Office of Population Censuses and Surveys and Office for National… › RG 14 - General Register Office: 1911 Census Schedules › Subseries within RG 14 - Yorkshire, West Riding › Subsubseries within RG 14 - Huddersfield  
**Reference:** RG 14/26288 | **Description:** Registration Sub-District: Huddersfield. Civil Parish, Township or Place: Huddersfield (part). RD 495 RS 8 ED 3 | **Date:** 1911 | **Held by:** The National Archives, Kew | **Former reference in its original department:** RD 495 RS 8 ED 3 | **Language:** English | The images are at a partner site: "This is available to download from Findmypast".

| Step | Ours |
|---|---|
| The National Archives, Kew | `REPO` |
| RG, General Register Office | `COLLECTION` |
| RG 14, 1911 Census Schedules | `SERIES` (in our table the census itself is the `COLLECTION`; here it sits one step lower, because the department is above it) |
| Subseries: Yorkshire, West Riding | `JURISDICTION`, with `PHRASE Subseries` |
| Subsubseries: Huddersfield | `JURISDICTION`, with `PHRASE Subsubseries` |
| RG 14/26288, one enumeration district | `JURISDICTION` or `CONTAINER` 🔶 (a box of schedules for one district) |
| Sch 227, one household | citation: `PAGE Sch 227` (or `ENTRY`) |
| The images at Findmypast | a node of its own, `NATURE SCAN`, `MADEFROM` the piece, with its own `REPO` |

### GB.14 A soldier's discharge papers, 1816–1840

**Link:** https://discovery.nationalarchives.gov.uk/details/r/C8691957  
**Path:** The National Archives' catalogue › WO - Records created or inherited by the War Office, Armed Forces, Judge Advocate General, and related bodies › Division within WO - Records of the Royal Chelsea and Kilmainham Hospitals › WO 97 - Royal Hospital Chelsea: Soldiers Service Documents › Subseries within WO 97 - 1760-1854: discharge papers arranged by regiment, but each described at item level. (WO 97/1-1271) › WO 97/97 - Cavalry of the Line: Moor - Mor  
**Reference:** WO 97/97/97 | **Description:** PATRICK MORRISON. Born TEMPLEMORE, Londonderry. Served in 6th Dragoons. Discharged aged 42 | **Date:** 1816-1840 | **Held by:** The National Archives, Kew

| Step | Ours |
|---|---|
| The National Archives, Kew | `REPO` |
| WO, War Office | `COLLECTION` |
| Division: Royal Chelsea and Kilmainham Hospitals | `ISSUER` |
| WO 97, Soldiers Service Documents | `SERIES` |
| Subseries: 1760-1854, discharge papers by regiment | `TIMESPAN` 🔶 (named by a period; it is also a kind) |
| WO 97/97, "Cavalry of the Line: Moor - Mor" | `CONTAINER` 🔶, named by an alphabetical range of surnames (see part 4, point 5) |
| WO 97/97/97, the papers of one soldier | citation: `ENTRY 97` |

### GB.15 A seaman's service register, about 1903

**Link:** https://discovery.nationalarchives.gov.uk/details/r/D7092466  
**Path:** The National Archives' catalogue › ADM - Records of the Admiralty, Naval Forces, Royal Marines, Coastguard, and related bodies › Division within ADM - Records of Service › ADM 188 - Admiralty: Royal Navy Registers of Seamen's Services › Subseries within ADM 188 - Short service (5 & 7 yrs) › ADM 188/1094 - 1-1000  
**Reference:** ADM 188/1094/188 | **Description:** Name: Creyton, Michael. Official Number: SS188. Place of Birth: Ballyhaunis, Mayo. Date of Birth: 10 June 1885 | **Date:** [1903] | **Held by:** The National Archives, Kew

| Step | Ours |
|---|---|
| The National Archives, Kew | `REPO` |
| ADM, Admiralty | `COLLECTION` |
| Division: Records of Service | `SERIES` 🔶 (a division by kind) |
| ADM 188, Registers of Seamen's Services | `SERIES` |
| Subseries: Short service (5 & 7 yrs) | `SERIES` |
| ADM 188/1094, official numbers 1-1000 | `VOLUME`, named by a range of numbers |
| ADM 188/1094/188, one seaman | citation: `ENTRY` (official number SS188) |

### GB.04 A chapel register of births and baptisms, 1820–1837

**Link:** https://discovery.nationalarchives.gov.uk/details/r/C2490370  
**Path:** The National Archives' catalogue › RG - Records of the General Register Office, … › RG 4 - General Register Office: Registers of Births, Marriages and Deaths surrendered to the Non-parochial Registers Commissions of 1837 and 1857.  
**Reference:** RG 4/108 | **Description:** St Irvan, Cornwall, Denomination: Bible Christian: Births and Baptisms | **Date:** 1820-1837 | **Held by:** The National Archives, Kew | **Former reference in its original department:** 48:I | **Former reference in The National Archives:** RG 4/4255; RG 4/4651

| Step | Ours |
|---|---|
| The National Archives, Kew | `REPO` |
| RG, General Register Office | `COLLECTION` |
| RG 4, registers surrendered in 1837 and 1857 | `SERIES` |
| RG 4/108, the register of one chapel | `VOLUME`. The chapel (who made it), the place (St Irvan, Cornwall) and the years are written on the node, not as steps: no other step shares them here. Two former references (see part 5). |
| one baptism | citation |

### GB.16 A naturalisation certificate (duplicate), 1949

**Link:** https://discovery.nationalarchives.gov.uk/details/r/C11950370  
**Path:** The National Archives' catalogue › HO - Records created or inherited by the Home Office, Ministry of Home Security, and related bodies › Division within HO - Aliens and Immigration, Denization and Naturalisation, Community Relations, Community Programmes and Equal Opportunities Departments › HO 334 - Home Office: Immigration and Nationality Department: Duplicate Certificates of Naturalisation, Declarations of British Nationality, and… › Subseries within HO 334 - 1948 British Nationality Act: Duplicate Certificates of Registration as Citizens of the United Kingdom and Colonies › Subsubseries within HO 334 - Certificates BNA: naturalisation from within the UK › HO 334/334 - Certificates BNA. Certificate Numbers BNA 9501 - BNA 10000. (Described at item level)  
**Reference:** HO 334/334/9773 | **Description:** Naturalisation Certificate: [name]. From Poland. Certificate BNA9773 issued 24 December 1949 | **Date:** 1949 Dec 24 | **Held by:** The National Archives, Kew  
**Privacy:** a record of 1949. If it is ever used as an example, change the name and the number. (27 Nov: the name replaced by [name] here; his year of birth is not given and may be after 1925.)

| Step | Ours |
|---|---|
| The National Archives, Kew | `REPO` |
| HO, Home Office | `COLLECTION` |
| Division: Aliens and Immigration … Departments | `ISSUER` |
| HO 334, Duplicate Certificates of Naturalisation … | `SERIES`, with `NATURE DUPLICATE`, which counts for every node under it (rule of 16 Nov) |
| Subseries: 1948 British Nationality Act … | `SERIES` |
| Subsubseries: Certificates BNA, naturalisation from within the UK | `SERIES` |
| HO 334/334, certificate numbers BNA 9501 - BNA 10000 | `CONTAINER` 🔶, named by a range of numbers |
| HO 334/334/9773, one certificate | citation: `ENTRY BNA9773` |

### GB.06 A parish register of baptisms in a local archive, 1859–1872

**Link:** https://discovery.nationalarchives.gov.uk/details/r/33b88f71-1ade-4467-9c2d-e735458a7c48  
**Path:** 143 - Birmingham: Archives, Heritage and Photography Service › EP17 - Records of the ecclesiastical parish of St Luke, Birmingham › EP17/2 - Service of the church › EP17/2/2 - Registers of baptisms  
**Reference:** EP17/2/2/2 | **Description:** Baptisms, 12 June 1859 - 7 July 1872 | **Date:** 1859-1872 | **Held by:** Birmingham: Archives, Heritage and Photography Service, not available at The National Archives | **Former reference in its original department:** DRO 17, Baptisms 2 | **Language:** English | **Physical description:** 1 volume

| Step | Ours |
|---|---|
| 143, Birmingham: Archives, Heritage and Photography Service | `REPO` (not Kew: the catalogue only describes it) |
| EP17, the ecclesiastical parish of St Luke | `COLLECTION` (the fonds; the parish is also who made the records) |
| EP17/2, Service of the church | `SERIES` |
| EP17/2/2, Registers of baptisms | `SERIES` |
| EP17/2/2/2, baptisms 1859-1872 | `VOLUME` |
| one baptism | citation: page, entry |

This is the shape of our `CHURCH_BOOK_ARCHIVE` row (a church book as an archive holds it), with two series steps in between.

### GB.17 A will, 1833

**Link:** https://discovery.nationalarchives.gov.uk/details/r/D252559  
**Path:** The National Archives' catalogue › PROB - Records of the Prerogative Court of Canterbury › Division within PROB - Wills and Letters of Administration › PROB 11 - Prerogative Court of Canterbury and related Probate Jurisdictions: Will Registers › PROB 11/1820 - Name of Register: Farquhar. Quire numbers: 501-550  
**Reference:** PROB 11/1820/416 | **Description:** Will of Richard Turner, Yeoman of Appledore, Kent | **Date:** 16 August 1833 | **Held by:** The National Archives, Kew

The same path as GB.02, four centuries later. The register is named by a name ("Farquhar") and a range of quire numbers (501-550), the item is number 416. Shows that one series keeps its shape over a long time.

### GB.05 A tithe apportionment, 1843

**Link:** https://discovery.nationalarchives.gov.uk/details/r/C2295914  
**Path:** The National Archives' catalogue › IR - Records of the Boards of Stamps, Taxes, Excise, Stamps and Taxes, and Inland Revenue › Division within IR - Records of the Tithe Commissioners and Successors › IR 29 - Tithe Commission and successors: Tithe Apportionments › Subseries within IR 29 - WESTMORLAND  
**Reference:** IR 29/37/29 | **Description:** Tithe apportionment of Dufton (parish), Westmorland. Valuation: Ralph Bird | **Note:** grid references (OSGB36: NY 738 284; WGS84: 54.64991, -2.40609) | **Date:** 1843 Apr 19 | **Related material:** tithe file IR 18/10811 | **Separated material:** tithe map IR 30/37/29 | **Held by:** The National Archives, Kew

| Step | Ours |
|---|---|
| The National Archives, Kew | `REPO` |
| IR, Inland Revenue | `COLLECTION` |
| Division: Tithe Commissioners | `ISSUER` |
| IR 29, Tithe Apportionments | `SERIES` |
| Subseries: WESTMORLAND | `JURISDICTION`, with `PHRASE Subseries` |
| IR 29/37/29, the parish of Dufton | `VOLUME` 🔶 (piece 37 is skipped in the path); the parish as `JURISDICTION` would also fit |
| one landowner or plot | citation |

A land record, not a record of persons in the first place; persons (owners and occupiers) are in it.

### GB.18 A divorce file, 1866

**Link:** https://discovery.nationalarchives.gov.uk/details/r/C7973314  
**Path:** The National Archives' catalogue › J - Records of the Supreme Court of Judicature and related courts › Division within J - Records of the Family Division and predecessors › J 77 - Court for Divorce and Matrimonial Causes, later Supreme Court of Judicature: Divorce and Matrimonial Causes Files › Subseries within J 77 - 1867-1884 Series › J 77/65 - Divorce and matrimonial cause files. (Described at item level)  
**Reference:** J 77/65/77 | **Description:** Divorce Court File: 77. Appellant: Clara Bryant. Respondent: Albert Bryant. Type: Wife's petition [wx]. | **Date:** 1866 | **Held by:** The National Archives, Kew

| Step | Ours |
|---|---|
| The National Archives, Kew | `REPO` |
| J, Supreme Court of Judicature | `COLLECTION` |
| Division: Family Division and predecessors | `ISSUER` (the court that made the files) |
| J 77, Divorce and Matrimonial Causes Files | `SERIES` |
| Subseries: 1867-1884 Series | `TIMESPAN` |
| J 77/65, a box of files | `CONTAINER` |
| J 77/65/77, file number 77 | citation: `ENTRY 77` |

**Edge case:** the file is dated **1866**, but it stands in the subseries "**1867-1884** Series". A date outside the period of the step above it (see KQ.05). The roles are given by the catalogue: "Appellant" (the wife) and "Respondent" (the husband).

### GB.19 A will with three spellings of one name, 1803

**Link:** https://discovery.nationalarchives.gov.uk/details/r/D389303  
**Path:** The National Archives' catalogue › PROB - Records of the Prerogative Court of Canterbury › Division within PROB - Wills and Letters of Administration › PROB 11 - Prerogative Court of Canterbury and related Probate Jurisdictions: Will Registers › PROB 11/1397 - Name of Register: Marriott. Quire numbers: 672-724  
**Reference:** PROB 11/1397/11 | **Description:** Will of Thomas Watting otherwise Watten otherwise Whatten, late of His Majesty's Ship Monarch now Pensioner in His Majesty's Royal Hospital of Greenwich, Kent | **Date:** 13 July 1803 | **Held by:** The National Archives, Kew

The same path as GB.02 and GB.17. **Edge cases:** one man, three spellings of his surname in one sentence ("otherwise"); and two stages of his life in one description: "late of" a ship, "now" a pensioner at Greenwich. Other wills found in the same search have the same pattern (for instance "Charles Fleury otherwise called Charles Louis Fleury otherwise Charles Lewis Fleury": https://discovery.nationalarchives.gov.uk/details/r/D502127, not opened).

### GB.20 A Royal Marine's attestation, 1880

**Link:** https://discovery.nationalarchives.gov.uk/details/r/C10080266  
**Path:** The National Archives' catalogue › ADM - Records of the Admiralty, Naval Forces, Royal Marines, Coastguard, and related bodies › Division within ADM - Records of Royal Marines › ADM 157 - Admiralty: Royal Marines: Attestation Forms › Subseries within ADM 157 - Chatham Division - Attestations 1790-1883 › ADM 157/139 - Chatham Division - attestations. Described at item level  
**Reference:** ADM 157/139/157 | **Description:** Folios 157-158. Andrew Smith, born Kildare, Ireland. Attestation papers to serve in the Royal Marines at Chatham 1880 (when aged 25). Discharged [discharge date not given] as [discharge reason not given]. | **Date:** 1880 | **Held by:** The National Archives, Kew

| Step | Ours |
|---|---|
| The National Archives, Kew | `REPO` |
| ADM, Admiralty | `COLLECTION` |
| Division: Records of Royal Marines | `ISSUER` 🔶 |
| ADM 157, Attestation Forms | `SERIES` |
| Subseries: Chatham Division, 1790-1883 | `JURISDICTION` 🔶 (a division by the place of a military unit; `PHRASE Subseries`) |
| ADM 157/139, Chatham attestations | `VOLUME` |
| ADM 157/139/157, folios 157-158 | citation: `PAGE ff 157-158` |

**Edge cases:** an age at a known year ("1880 (when aged 25)"), from which software writes a computed birth (Tien's "way C" of 16 Nov, findings T.33); and the cataloguer says explicitly that two facts are missing: "[discharge date not given]", "[discharge reason not given]". A known gap, not an unknown one (see KQ.06).

### GB.07 A settlement examination: a child who carries the husband's surname, 1821

**Link:** https://discovery.nationalarchives.gov.uk/details/r/7299a823-c793-4bdf-a297-b37b28ee5ec5  
**Path:** 179 - East Sussex and Brighton and Hove Record Office (ESBHRO) › PAR511 - PARISH OF WINCHELSEA › PAR511/32 - Settlement › PAR511/32/4 - Settlement examinations  
**Reference:** PAR511/32/4/190 | **Title:** Settlement examination of Elizabeth Taunton, wife of James Taunton, touching the place of settlement of her base born daughter Elizabeth Taunton | **Date:** Dec 1821 | **Held by:** East Sussex and Brighton and Hove Record Office (ESBHRO), not available at The National Archives | **Related material:** see PAR511/32/2/12 | **Custodial history:** Formerly listed as PAR511/32/4/214 | **Language:** English  
**Description (in full):** Twelve or thirteen years ago her husband, James Taunton, left her and she has not seen him since; they then resided at Deal, Kent; four years after he left her she gave birth to Elizabeth Taunton in the house of John Weeling in Walmer, Kent; her daughter is now seven and Richard Purdith of Deal, mariner, is the father; she later cohabited with Thomas Chappell, formerly a sergeant in the fourth regiment of the King's Own who is a pensioner of Chelsea hospital who now resides at High Wickham, Buckinghamshire, by whom she had a child named Harriot Chappell who was born at a house in Jew's Row in Chelsea; she and her two base born children are now chargeable to Winchelsea

| Step | Ours |
|---|---|
| 179, East Sussex and Brighton and Hove Record Office | `REPO` |
| PAR511, Parish of Winchelsea | `COLLECTION` (the parish is also who made the records) |
| PAR511/32, Settlement | `SERIES` |
| PAR511/32/4, Settlement examinations | `SERIES` |
| PAR511/32/4/190, one examination | citation: `ENTRY 190` |

**Edge cases (Tien's kind):**

| Nr | What |
|---|---|
| a | The daughter **Elizabeth Taunton carries the surname of her mother's husband**, who had left four years before she was born; her father is **Richard Purdith**, mariner of Deal. The name does not show the father. |
| b | The second child **Harriot Chappell carries her father's surname** (Thomas Chappell), not her mother's married name. Two half-sisters with two different surnames, neither from the same rule. |
| c | **Every date is relative to the examination** (Dec 1821): the husband left "twelve or thirteen years ago" (about 1808-1809), Elizabeth was born "four years after he left" (about 1812-1813), and "is now seven" (about 1814). The two give different years: a `DOUBT` inside one document, and a `SETTLE` for each date. |
| d | Places at house level: "the house of John Weeling in Walmer", "a house in Jew's Row in Chelsea". |
| e | A father described by his past ("formerly a sergeant in the fourth regiment of the King's Own"), his present ("a pensioner of Chelsea hospital") and where he lives now ("High Wickham"). |
| f | A related record (PAR511/32/2/12) and a former number (PAR511/32/4/214): KQ.01 and KQ.02 again. |

### GB.21 A settlement examination: a child who is never named, 1773

**Link:** https://discovery.nationalarchives.gov.uk/details/r/ae60f76e-6cae-4880-8db0-0dccf1a17e9a  
**Path:** the same as GB.07.  
**Reference:** PAR511/32/4/44 | **Title:** Settlement examination of Sarah Scate, spinster | **Description:** on 22 Oct 1772 in Tenterden, Kent, she was delivered of a female base born child and the child is likely to become chargeable to the parish of Winchelsea; Thomas Foster, husbandman, of Icklesham, was the father | **Date:** 28 Jan 1773 | **Held by:** East Sussex and Brighton and Hove Record Office (ESBHRO), not available at The National Archives | **Custodial history:** Formerly listed as PAR511/32/4/37

**Edge cases:** a person without a name ("a female base born child"), with an exact birth date and place; the document is written three months after the birth.

### GB.22 A maintenance agreement with roles, 1595

**Link:** https://discovery.nationalarchives.gov.uk/details/r/39e5cfed-f923-45e8-90ab-3471a5d3e2bb  
**Path:** 182 - West Sussex Record Office › PLDB - West Sussex Poor Law Records, part 9  
**Reference:** Par/176/34/1/1/ | **Title:** Slinfold: Maintenance agreement: Sybbill HAULL | **Description:** Subject: Sybbill HAULL, Base born child. Other: Dorothy HAULL, mother. Other: Emmery PUTTOCK, putative father | **Date:** 22 Apr 1595 | **Held by:** West Sussex Record Office, not available at The National Archives

| Step | Ours |
|---|---|
| 182, West Sussex Record Office | `REPO` |
| PLDB, West Sussex Poor Law Records, part 9 | `COLLECTION` (a finding aid of the record office; the reference itself belongs to the parish's own fonds "Par/176") |
| Par/176/34/1/1/, one agreement | citation: `ENTRY` |

**Edge cases:** the catalogue gives **roles** itself ("Subject", "mother", "putative father") — the snapshot's `ROLE` line in the archive's own words; a "putative" (supposed) father, which is a judgement of the document, not a fact; a reference that ends in a slash; and the path in the catalogue (`PLDB`) is not the path of the reference (`Par/176/…`).

### GB.08 A will in the National Library of Wales, 1751

**Link:** https://discovery.nationalarchives.gov.uk/details/r/90c6fc52-e7d6-4ad9-8e8d-4720111ac1f3  
**Path:** 210 - National Library of Wales: Department of Collection Services › SD - Welsh Probate Records, Diocese of St Davids  
**Reference:** SD/1751/2 | **Title:** Anne Rees, Widow | **Description:** Will. Diocese: St David's. Parish: Abergwili. Township: Abergwili. County: Carmarthenshire | **Date:** 1751 | **Held by:** National Library of Wales: Department of Collection Services, not available at The National Archives

| Step | Ours |
|---|---|
| 210, National Library of Wales | `REPO` |
| SD, Welsh Probate Records, Diocese of St Davids | `COLLECTION` (the diocese is also who proved the wills) |
| SD/1751, the year | `TIMESPAN` (the reference is divided by year) |
| SD/1751/2, one will | citation: `ENTRY 2` |

**Edge case:** four places as fields of one record (diocese, parish, township, county), not as steps. Searched for an old-calendar double year ("1751/2"), but the "1751/2" here is the reference, not a date: no double year found yet.

### GB.23 A family Bible, as a typed copy (row `FAMILY_BIBLE`)

**Link:** https://discovery.nationalarchives.gov.uk/details/r/5c14f824-454f-4970-8a4c-f325f3529764  
**Path:** 40 - Gloucestershire Archives › D340a - Ducie, Moreton and Reynolds families of Tortworth Court and Strangeways Hall › FAMILY PAPERS  
**Reference:** D340a/F18 | **Description:** Entries in the Family Bible of Reynolds and Ducie births, marriages and deaths, "Francis Reynolds Esq. married the Honble. Elizabeth Ducie Symes" 172?-1857. 5 ff. Attested typed copy made 1950. | **Date:** 18th & 19th Cent | **Held by:** Gloucestershire Archives, not available at The National Archives | **Physical description:** 5

| Step | Ours |
|---|---|
| 40, Gloucestershire Archives | `REPO` |
| D340a, the papers of three families | `COLLECTION` |
| FAMILY PAPERS | `SERIES` |
| D340a/F18, the typed copy of the Bible entries | `VOLUME` (5 folios), with `NATURE COPY` (and `MADEFROM` the Bible itself, if the Bible is entered as a node; where the Bible is now, the catalogue does not say) |
| one entry | citation: `PAGE f 2`, for instance |

**Edge cases:** the archive holds **a copy, not the Bible**, and the copy has its own date (1950) and is "attested" (someone vouched for it); a date with an **unreadable digit** ("172?"): a year somewhere from 1720 to 1729; the date of the record itself is only "18th & 19th Cent".

### GB.09 An emigrant's letter, as a typed transcript, 1834 (row `LETTERS`)

**Link:** https://discovery.nationalarchives.gov.uk/details/r/e877412d-9716-4fb3-9534-8fca34c5e104  
**Path:** 4 - Bedfordshire Archives › Z 895 - Biggs Family Letters (Transcripts) › Z 895/1 - Typed transcripts of original letters, as follows:  
**Reference:** Z 895/1/Letter three(pages 5-8) | **Date:** 19 May 1834 | **Held by:** Bedfordshire Archives, not available at The National Archives | **Language:** English  
**Description (as the catalogue gives it, shortened where marked …):** From Abraham, Hobart Town to mother Susanna BIGGS, Bromham. Had written long letter to intimate friend Mr HOWELL. Glad to learn from Bro's letter that letters had arrived … Mentions several letters including brother Will's of Jan 23rd which was received May 9th. The ship that brought it made the shortest passage ever known, being but 92 days from weighing to dropping anchor. Letter cost 3p. Remarkably dry summer and the prices of provisions discussed. A recipe for home-made beer is given. Many settlers suffering hardships. House, so far has cost: ground £73.17.0, house £330. Mr BENNETT bought the ground and has advanced the money for the building, but holds the writing as security. Presently employing three good journeymen, carpenters at 7/- per day. Discusses "Charlie's" behaviour. Should anything prevent Mr REILLY from seeing this please inform him that I cannot give more pleasing intelligence of his son. The diligence and activity of my prisoner servant puts him to shame … Discusses children's health. "Mother, will present us all with a little Tasmanian in about three weeks time". Discusses nurses' and doctors' charges. PS. … enquire for Capt BLAIR of the Barque "Clarence" from Hobart Town about May 26/34 … Had dinner with Mr TURNER and Dr BROWNEL. … Female prisoner servant named Susan WINWOOD, had been there four years and had not heard from friends since leaving Chatham. She had a husband and one child also a sister, whom she has written to. Asks if a letter can be sent to another sister, Mrs WARBURTON, Glasier, Bromyard, Herefordshire for news. … Direct all letters to A BIGGS, Builder, New Town Road, Hobart Town, VD Land

| Step | Ours |
|---|---|
| 4, Bedfordshire Archives | `REPO` |
| Z 895, Biggs Family Letters (Transcripts) | `COLLECTION`, with `NATURE TRANSCRIPT` (the whole collection is typed transcripts; the originals are not here) |
| Z 895/1, typed transcripts of original letters | `VOLUME` |
| Letter three (pages 5-8) | citation: `PAGE pp 5-8` (or a record of its own, when several traces use this letter) |

**Edge cases:** the archive holds **transcripts, not the letters**; a reference that contains words and pages ("Letter three(pages 5-8)"); a **birth announced before it happened** ("a little Tasmanian in about three weeks time", so about June 1834); the writer signs with an initial and an occupation ("A BIGGS, Builder"), his first name is only in the catalogue's heading; "Mother, will present us all with a little Tasmanian" can be read two ways: "Mother" as the children's mother (his wife, who is expecting), or as his own mother being addressed; the text does not decide it, so who is expecting is a `DOUBT`; a two-digit year ("May 26/34"); a second family inside the letter (the convict servant Susan Winwood, her husband, child and two sisters); places in another country ("Hobart Town, VD Land", that is Van Diemen's Land, now Tasmania).

### GB.24 A wedding photograph without names or date (row `PHOTOGRAPHS`)

**Link:** https://discovery.nationalarchives.gov.uk/details/r/4127bb6d-8fdb-4d4e-9a4c-1ba7ede08969  
**Path:** 124 - Greater Manchester County Record Office (with Manchester Archives) › D38 - Documentary Photography Archive: Material related to Mrs. Bannister and her family.  
**Reference:** D38/1/49 | **Title:** Wedding photograph of bride & groom | **Date:** nd | **Held by:** Greater Manchester County Record Office (with Manchester Archives), not available at The National Archives

| Step | Ours |
|---|---|
| 124, Greater Manchester County Record Office | `REPO` |
| D38, material related to one family | `COLLECTION` |
| D38/1 (not shown in the path) | `SERIES` or `VOLUME` (an album?) 🔶 |
| D38/1/49, one photograph | citation |

**Edge cases:** the persons have **no names** (only "bride" and "groom", which are roles), and the record has **no date** ("nd", no date); only the collection says which family it may belong to.

**Also found, not opened (lists of gravestones for the row `CEMETERY`):** "Manuscript notes of monumental inscriptions in St Bees Churchyard (gravestone nos 1-141)": https://discovery.nationalarchives.gov.uk/details/r/c1bd77fc-d21f-4d1e-a83f-844b66ea36b1; "Memorial inscriptions on gravestones and mural monuments in St. Margaret's church", Lowestoft: https://discovery.nationalarchives.gov.uk/details/r/3517a935-6939-4083-80f6-9ac997a9a4da. These describe whole lists, not one stone.

### GB.01 The London Gazette, 1911: a change of name and a dead man's estate (row `JOURNAL`)

**How it was found:** a search of all notices: https://www.thegazette.co.uk/all-notices/notice?text=%22formerly%22+%22deed+poll%22+renounced+abandoned+surname&sort-by=oldest-date  
**The site:** The Gazette (London, Edinburgh and Belfast Gazettes), the official journal of record of the UK; free; published by authority since 1665. Cookies: "Reject all cookies" was chosen.  
**What could be read:** the search results give the beginning of each notice as text. The full notice is on a picture of the printed page (a PDF), which the browser shows but cannot read as text; Tien can read it there. The text of the search results is machine-read (OCR) and has reading errors, for instance "tho name" (the name) and "thp Chancery" (the Chancery).

**a. A change of name, 1911**  
**Page:** https://www.thegazette.co.uk/London/issue/28497/page/3946 (The London Gazette, issue 28497, 23 May 1911, page 3946)  
**Beginning (as read by the machine):** "I FREDERICK OTTO STOHR, heretofore called and known by tho name of Frederick Otto Stoehr, of 93, Ebury-street, London, S.W., Doctor of Medicine, hereby give public notice that on the thirteenth day …"

**b. Another change of name, on the page of c** (seen on the picture of the page, left column; not read in full): "I WILLIAM HARTIE SIMPSON CAIRNS, heretofore called and known by the name of William Hartie Simpson Phillips …", signed with both names.

**c. A dead man's estate, 1911**  
**Page:** https://www.thegazette.co.uk/London/issue/28504/page/4544 (The London Gazette, issue 28504, 16 June 1911, page 4544); the picture of the page: https://www.thegazette.co.uk/London/issue/28504/page/4544/data.pdf  
**Beginning:** "PURSUANT to an Order of the Chancery Division of the High Court of Justice, England, made in the matter of the estate of WILLIAM CHEESBROUGH (late of Langwathby, Cumberland, England, Yeoman), deceased …"

| Step | Ours |
|---|---|
| The Gazette (TSO, the publisher) | `REPO` (the website) |
| The London Gazette | `COLLECTION` (the paper) |
| Issue 28504, 16 June 1911 | `TIMESPAN`, or `EDITION` with the issue number 🔶 (the issue has a number and a date: which one names it?) |
| Page 4544 | `PAGE`, as a record when both notices b and c are used (two traces share the page) |
| one notice | citation |

**Edge cases:** a person who **announces his own change of name** (old name, new name and the date of the deed, in one notice); two notices about two different persons on one page; a printed page whose only text is machine-read with errors (a `TRANSCRIPT` made by a machine: see KQ.09); page numbers run through the whole year (4544 in June), not per issue.

**Page 4544 in full (added in build 10008).** Tien made a screenshot of this page (16 June 1911, page 4544) and uploaded it on 21 Nov 18:57; Brother 50 read it from her picture. Spelling and punctuation as printed, as far as the picture shows them; "[…]" marks text that is cut off or not legible.

*Notice b, in full:*
> I, WILLIAM HARTIE SIMPSON CAIRNS, heretofore called and known by the name of William Hartie Simpson Phillips, of 24, Pennard-road, Shepherd's Bush, in the county of London, hereby give public notice that on the 26th day of May, 1911, in compliance with the last will of William Cairns, deceased, dated the 12th day of March, 1898, I formally renounced, relinquished, and abandoned the use of my said surname "Phillips," and then assumed and adopted, and determined thenceforth, on all occasions whatsoever, to use and subscribe the name of "Cairns" instead of the said name of "Phillips." And I give further notice, that by a Deed Poll, dated the 26th day of May, 1911, duly executed and attested and enrolled in the Central Office of the Supreme Court, on the 26th day of May, 1911, I formally and absolutely renounced and abandoned the said surname of "Phillips," and declared that I had assumed and adopted, and intended to thenceforth, upon all occasions whatsoever, to use and subscribe the name of "Cairns" instead of "Phillips," and so as to be at all times thereafter called, known, and described by the name of "Cairns" exclusively.—Dated this 26th day of May, 1911.
> WILLIAM HARTIE SIMPSON CAIRNS, formerly WILLIAM HARTIE SIMPSON PHILLIPS.

*Notice c, in full:*
> PURSUANT to an Order of the Chancery Division of the High Court of Justice, England, made in the matter of the estate of WILLIAM CHEESBROUGH (late of Langwathby, Cumberland, England, Yeoman), deceased, and in an action, Arnison against Bird (1909, C. 1857), the following enquiry was directed, namely:—An enquiry whether Thomas Lancaster Swinbank Slack, a son of Isaac Slack, named in the above named William Cheesbrough's will, was living at the death of the said William Cheesbrough (which took place on the 10th February, 1905), and, if so, whether he is now living or dead, and, if he died since the 10th February, 1905, who are his legal personal representatives. The said Thomas Lancaster Swinbank Slack, if living, or his legal personal representatives, if he died since the 10th February, 1905, is or are personally, or by his or their Solicitors, on or before the 18th day of October, 1911, to come in and prove his or their claim or claims at the Chambers of Mr. Justice Swinfen Eady, at the Royal Courts of Justice, Strand, London, England, or in default thereof they will be peremptorily excluded from the benefit of the said order. Wednesday, the 1st day of November, one thousand nine hundred and eleven, at twelve of the clock at noon, at the said Chambers, is appointed for hearing and adjudicating upon the claims.—Dated this thirteenth day of June, one thousand nine hundred and eleven.
> J. H. P. CHITTY, Master.
> NOTE.—The said Thomas Lancaster Swinbank Slack left Penrith, in the county of Cumberland, England, in the year 1890, and was in Calgary, in the Pro[…] (the text goes on on the next page)

*The other notices on the page, in short:*
- **Top of the left column, continued from the page before:** an estate notice about a widow "of Bournemouth, in the county of Southampton", who died on 7 April 1911 and whose will was proved on 7 June 1911 by three executors (The Honourable Mrs. Charlotte Feilding, Captain Bertie Edward Parker Leighton, and Thomas Penson Griffithes). **Her name stands on the previous page**, not on this one. Signed Chester, Broome and Griffithes, solicitors, dated 13 June 1911.
- **Robert Moffatt Kerr**, "late of Halifax, in the county of York, Solicitor, who died on or about the 29th December, 1905": a notice under an indenture of settlement of 8 July 1885 between Robert Moffatt Kerr, "Catherine Kerr (then Catherine Kershaw)", and trustees; action Kerr v. Kershaw (1911, K. 47); dated 13 June 1911.
- **William Henry Bottomley**, "late of 1, Chaucer-place, in the city of Bradford, who died on or about the 12th day of January, 1911"; action Bennett v. Brown, 1911, B. No. 1524; James Brown is "the administrator of the deceased"; dated 15 June 1911.
- **Rees Jenkins**, "late of 15, Tilley-street, Spitalfields, in the county of London, Cowkeeper and Dairyman, who died on the 2nd day of August, 1909"; action John Jenkins against Elizabeth Jenkins; Elizabeth Jenkins is "the administratrix of the estate"; dated 13 June 1911.

**New edge cases from the full page:**

| Nr | What |
|---|---|
| a | **A name taken because a will asked for it** (notice b): "in compliance with the last will of William Cairns, deceased". Three dates in one notice: the will (12 March 1898), the deed poll (26 May 1911), its enrolment (the same day). The signature gives both names: "CAIRNS, formerly … PHILLIPS". |
| b | **A person whose being alive is the question** (notice c): the court asks whether Thomas Lancaster Swinbank Slack was alive on 10 February 1905 and whether he is "now living or dead". His last known place: he left Penrith in 1890 and "was in Calgary". A person with no known death, deliberately looked for (see KQ.20). |
| c | **A death date given in passing**: William Cheesbrough's death "took place on the 10th February, 1905", inside a notice of 1911. |
| d | **"on or about"**: two deaths given as "on or about the 29th December, 1905" and "on or about the 12th day of January, 1911". The document itself is not sure of the day: an `ABT` date. |
| e | **A maiden name written with "then"**: "Catherine Kerr (then Catherine Kershaw)", her name at the time of the settlement of 1885. |
| f | **A notice that crosses a page**: the widow's notice begins on page 4543, the Slack note goes on on page 4545. A citation that needs two pages. |
| g | **Roles named by the document**: "executors", "administrator", "administratrix", "Plaintiff's Solicitors", "Master". |
| h | **A year written in words**: "one thousand nine hundred and eleven". |

### GB.25 FreeBMD: looking for the marriage of the divorced couple of GB.18 (rows `CIVIL_REGISTER`, `CIVIL_REGISTER_OFFICES`, `DATABASE`)

**The site:** https://www.freebmd.org.uk (search page https://www.freebmd.org.uk/cgi/search.pl). FreeBMD is a volunteer transcription of the index of civil registration of England and Wales (from 1837), kept by the General Register Office (GRO). The index gives quarter, name, district, volume and page; it does not give the certificate. Cookies: "REJECT" was chosen. A short "Access check" page appeared once and passed by itself.

**What was looked for:** the marriage of Clara and Albert Bryant, divorced in 1866 (GB.18).

**Search 1, marriages of "Clara Bryant", 1845 to 1866:** seven women, each in another district: Sep 1846 Keynsham 11/135; Sep 1850 Bermondsey 4/18; Sep 1852 St Geo Han Sq 1a/393; Sep 1854 Chelmsford 4a/162; Dec 1860 St Giles 1b/616; Dec 1860 Holborn 1b/710 ("Clara Ann"); Mar 1865 Blything 4a/891. **But:** the marriage index lists a woman under the surname she had before the marriage. These are women born Bryant, so they are not our Clara.

**Search 2, marriages of "Albert Bryant", 1840 to 1866:** four men: Mar 1844 Petworth 7/513 ("BRYANT Albert Jones"); Jun 1849 Bedminster 11/105; Dec 1863 Northampton 3b/151; Jun 1864 Newington 1d/294.

**Search 3, everyone on the same page** (a search on volume and page, no name):
- **Newington, Jun 1864, 1d 294:** Bryant Albert; Chandler Maria Louisa; Pinnick Charles; Piper Matilda. Two couples; Albert married Maria Louisa Chandler or Matilda Piper.
- **Northampton, Dec 1863, 3b 151:** Biggs Mary; Bryant Albert; Claxton Maria; Deacon George. Albert married Mary Biggs or Maria Claxton.

**Result:** neither of the two Alberts married a Clara. The marriage of GB.18 is not found: it may be before 1840, outside England and Wales, or not yet transcribed (FreeBMD is not complete). A negative search is a result too.

**Entry pages (each with FreeBMD's own citation link):**
- Northampton, Dec 1863: https://www.freebmd.org.uk/cgi/information.pl?r=36221604:8409&d=bmd_1792713908, citation link https://www.freebmd.org.uk/cgi/information.pl?cite=fH0jUr%2BKqPdQiis5x5JKxw&scan=1
- Newington, Jun 1864: https://www.freebmd.org.uk/cgi/information.pl?r=37082842:9579&d=bmd_1792713908, citation link https://www.freebmd.org.uk/cgi/information.pl?cite=rvwYX%2BKwum463RPvToWykg&scan=1

| Step | Ours |
|---|---|
| FreeBMD | `REPO` (the website) |
| The GRO index of marriages | `COLLECTION`, with `NATURE INDEX` (and FreeBMD's text is a transcript of that index) |
| Marriages, Dec quarter 1863 | `TIMESPAN` |
| Volume 3b | `VOLUME` |
| Page 151 | `PAGE` (a record when several traces use it: here two couples) |
| one entry | citation |

**Edge cases found:**

| Nr | What |
|---|---|
| a | **Every entry is typed twice** by two volunteers, who can differ: "Bryant" and "BRYANT" (Northampton), "3b" and "3B" (Daventry). |
| b | **One man indexed twice under two spellings** on one page: "Gamage William" and "Gamidge William" (Daventry, Sep 1863, 3b 151). |
| c | **The same volume and page number in every quarter**: "1d 294" exists in Jun, Sep and Dec 1864, each with other names. A page number alone does not point at one place; the quarter is part of it. |
| d | **Two districts share one page number in one year**: 3b 151 is Daventry in Mar, Jun and Sep 1863, and Northampton in Dec 1863. |
| e | **A woman's name in the index is her name before the marriage**: a search on the married name finds the wrong women. |
| f | **Districts that change over time**, as the site's own list shows: "Birmingham (to Sep1924)", "Birmingham North (Sep1924-Sep1932)", "Birmingham South (Sep1924-Sep1932)", "Birmingham (from Dec1932)"; "Bermondsey (to 1869)" and "Bermondsey (Jun1934-Mar1965)". A district is a place with a history. |
| g | **The index cannot say who married whom**: four names on a page give two couples, and only the certificate tells which. A `DOUBT` by its nature. |

**Tien, 21 Nov 18:18:** "they dont give you the actual record, even after i signed in … just the names of those who marry, without anything else, cannot create a TRACE and SNAPSHOTS." So FreeBMD is good for testing the chain (index, quarter, volume, page) and for finding, not as an example document.

### GB.11 FreeCEN: a household of the 1891 census, with two boarders (row `CENSUS`)

**The site:** https://www.freecen.org.uk (search page https://www.freecen.org.uk/search_queries/new). FreeCEN is a volunteer transcription of the censuses of 1841 to 1911; it shows every person of a household. Cookies: no banner had to be answered on this site.  
**Record:** https://www.freecen.org.uk/search_records/59052617e9379091b120e49e/susanna-g-a-biggs-1891-sussex-hastings-1851-  
**How it was found:** a search on "Susanna Biggs" (the search fields "start year" and "end year" are years of **birth**, not census years; Brother 50 meant the latter, so this is not the mother of GB.09, only a good household).

**Where the dwelling is:**

| Census | County | District | Civil parish | Ecclesiastical parish | Piece | Enumeration district | Folio | Page | Schedule | House number | Street |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1891 | Sussex (SSX) | Hastings | Hastings | St Paul | 764 | 18 | 75 | 42 | 242 | 37 | St Pauls Rd |

**Who lives there:**

| Surname | Forenames | Relationship | Marital status | Sex | Age | Occupation | Birth county | Birth place |
|---|---|---|---|---|---|---|---|---|
| HARMAN | Alfred | Head | M | M | 42 | Auctioneer's Clerk (Em'ee) | Sussex | Hastings |
| HARMAN | Julia | Wife | M | F | 42 | | Sussex | Hastings |
| HARMAN | George F | Son | S | M | 17 | Pupil Teacher (Em'ee) | Sussex | Hastings |
| BRADBY | William J | Boardr | S | M | 36 | Hair Dresser (Em'er) | Sussex | Brighton |
| BIGGS | Susanna G A | Boardr | S | F | 40 | Music Governess (Em'ee) | County Cork | - |

**FreeCEN's own citation, style Evidence Explained (generated 21 Nov 2026):** Free UK Genealogy "General Register Office: 1891 Census Returns database", FreeCEN (https://www.freecen.org.uk/search_records/59052617e9379091b120e49e : accessed 21 Nov 2026) [data about Susanna G A BIGGS in household of Alfred HARMAN]; citing Piece: 764 Place: Hastings Enumeration District: 18 Civil Parish: Hastings Ecclesiastical Parish: St Paul Folio: 75 Page: 42 Schedule: 242 Address: St Pauls Rd.  
(The site also offers WikiTree, Family Tree Maker, Legacy Family Tree, MLA, Chicago and Wikipedia styles.)

| Step | Ours |
|---|---|
| The National Archives (the census itself, series RG 12 for 1891) | `REPO` of the original chain 🔶 (the citation says "General Register Office", the maker) |
| 1891 census | `COLLECTION` (or `SERIES` under the department, see GB.03 and KQ.03) |
| Sussex › Hastings | `JURISDICTION` (twice) |
| Piece 764 | `CONTAINER` |
| Enumeration district 18 | `JURISDICTION` (or `SECTION`) 🔶 |
| Folio 75, page 42 | citation: `PAGE f 75, p 42` |
| Schedule 242 (the household) | citation: `ENTRY 242` |
| FreeCEN, the database | a node of its own: `NATURE TRANSCRIPT`, `MADEFROM` the census piece, `REPO` FreeCEN; the citation the user writes points at this node, because this is what was read |

**What this shows:** FreeCEN's citation has exactly the two parts of our design: what was read (the database, its web address, the day) and what it was made from ("citing Piece … Schedule …"). That is the example of the forum post (an index read at a website, `MADEFROM` leading to the original).

**Edge cases:**

| Nr | What |
|---|---|
| a | **Two boarders who are not family** in one household; their role is "Boardr" (to the head). Roles that relate a person to the head, as decided on 14 Nov for a census ("the others have a role relating them to the head"). |
| b | **A birthplace given only as a country** ("County Cork", place "-"). |
| c | **"Em'ee" and "Em'er"**: in 1891 the census asked whether one was an employee or an employer. A second fact folded into the occupation. |
| d | **The site writes a birth year that the census does not give**: the address of the record ends in "-1851-", counted from "age 40" in 1891. A computed value, as in Tien's "way C" (16 Nov), but here made by the website, not by the user's software. |
| e | **The search for "Susanna" also found "Susan"**: the site treats them as one name. |

### GB.12 FreeREG: one baptism, transcribed twice (row `CHURCH_BOOK`)

**The site:** https://www.freereg.org.uk (search page https://www.freereg.org.uk/search_queries/new). FreeREG is a volunteer transcription of parish registers. Cookies: no banner had to be answered.  
**How it was found:** a search on baptisms of "Elizabeth Taunton" 1810 to 1816, to look for the girl of GB.07 (born in Walmer, Kent, about 1812-1814). Two results, both in Somerset: **not the girl of GB.07** (other place, a named father).

**The two records of one entry:**

| Field | Record 1 | Record 2 |
|---|---|---|
| Link | https://www.freereg.org.uk/search_records/68518e80865574058ab3f613/elizabeth-taunton-baptism-somerset-montacute-1814-06-07 | https://www.freereg.org.uk/search_records/68b1b530b18f7c2982ae5835/elizabeth-taunton-baptism-somerset-montacute-1814-06-07 |
| County, place | Somerset, Montacute | the same |
| Church, register | St Catherine, Parish Register | the same |
| Register entry number | 53 | 53 |
| Baptism date | 7 Jun 1814 | 07 Jun 1814 |
| Person | Elizabeth, F | the same |
| Father | John TAUNTON, Labourer | the same |
| **Mother** | **Meriel?** | **Meriel** |
| Abode | Montacute | the same |
| Transcribed by | [name] (credit: [name]) | [name] |
| File line number | 53 | 53 |

| Step | Ours |
|---|---|
| Somerset Heritage Centre (where the register is kept) 🔶 (FreeREG does not say) | `REPO` of the original |
| Montacute, St Catherine | `ISSUER` (the parish church) |
| Parish Register | `VOLUME` |
| entry 53 | citation: `ENTRY 53` |
| FreeREG, two transcriptions | two nodes, each `NATURE TRANSCRIPT`, each `MADEFROM` the register, each with its own transcriber |

**Edge cases:**

| Nr | What |
|---|---|
| a | **One entry, two transcriptions** by two people, both online as separate records. The user may find and cite either; the chain shows they are made from the same register. |
| b | **A reader's question mark**: one transcriber wrote the mother's name as "Meriel?", the other as "Meriel". The doubt is the reader's, not the clerk's (see KQ.12). |
| c | **A mother with only a first name**: the register gives the father's surname only; that the mother is a Taunton is not written. |
| d | **The same name, another person**: an Elizabeth Taunton born in the same years, but in another county with a named father. Exactly why software must never join persons by name. |

### GB.26 FreeREG: banns and marriage in Deal, 1805, perhaps the couple of GB.07 (row `CHURCH_BOOK`)

**How it was found:** a search on marriages of "James Taunton" 1795 to 1812, to look for the husband of GB.07 ("her husband, James Taunton … they then resided at Deal, Kent"). Six results: two in Montacute (1798, James Taunton and Mary Stagg, two records), one in Bath (1811, James Taunton and Mary Bishop, "Other Transcript"), and **three in Deal, St Leonard, June 1805, James Taunton and Elizabeth Packham**. Search results: https://www.freereg.org.uk/search_queries/6b01d6275f1024df6d86834f (a search link may not last).

**The three Deal records:**

| Field | Record A | Record B | Record C |
|---|---|---|---|
| Link | https://www.freereg.org.uk/search_records/65b98a35f493fd740afdd463/james-taunton-elizabeth-packham-marriage-kent-deal-1805-06-16 | https://www.freereg.org.uk/search_records/65b9886df493fd740afdca1b/james-taunton-elizabeth-packham-marriage-kent-deal-1805-06-17 | https://www.freereg.org.uk/search_records/65b9886df493fd740afdca25/james-taunton-elizabeth-packham-marriage-kent-deal-1805-06-17 |
| Kent, Deal, St Leonard, Parish Register | yes | yes | yes |
| Register entry number | 528 | 858 | 858 |
| Date ("Marriage date") | 16 Jun 1805 | 17 Jun 1805 | 17 Jun 1805 |
| Groom | James TAUNTON, of this parish | James TAUNTON, of this parish, bachelor, occupation "-" | the same as B |
| Bride | Elizabeth PACKHAM, of this parish | Elizabeth PACKHAM, of this parish, spinster | the same as B |
| Witnesses | — | Wm LOUREY; Elizabeth LONNY? | Ed FOREMAN; "- -" |
| Notes | **Banns only. Banns pub 2, 9, 16 Jun 1805.** | Bride signed x. | Bride signed x. |
| Transcribed by | [name] | [name] | [name] |
| File line number | 528 | 1033 | 1034 |

**What this is:**
- **A is not the wedding but the banns**: the banns were read on three Sundays (2, 9 and 16 June 1805); FreeREG puts the last reading in its field "Marriage date". The banns are an event of their own (GEDCOM has `MARB`), from another book or another part of the register.
- **B and C are one wedding** (entry 858, 17 June 1805), split over two lines of the transcriber's file, each with other witnesses. Most likely the entry has more witnesses than the form has fields (two), so a second line was made. That is Brother 50's reading, not stated by the site.
- "**Bride signed x**": she made a mark instead of a signature.

**Perhaps the couple of GB.07:** GB.07 (1821) says Elizabeth Taunton's husband James "left her" twelve or thirteen years before (about 1808-1809) and that "they then resided at Deal, Kent". A James Taunton and an Elizabeth, both "of this parish" of Deal, married in 1805. The names, the place and the years fit. **That is a hypothesis, not a proof**: a ready-made `PUZZLE` with two pieces (the settlement examination of GB.07 and the marriage of GB.26), whose answer is "the same couple" until a source says otherwise. It would also give Elizabeth's maiden name: Packham.

| Step | Ours |
|---|---|
| Kent archives (where the register is kept) 🔶 (FreeREG does not say) | `REPO` of the original |
| Deal, St Leonard | `ISSUER` (the parish church) |
| Parish Register | `VOLUME` (the banns may be in another book: a second `VOLUME` or a `SECTION` 🔶) |
| entry 528 (banns), entry 858 (marriage) | citation: `ENTRY` |
| FreeREG | a node `NATURE TRANSCRIPT`, `MADEFROM` the register |

**Edge cases:**

| Nr | What |
|---|---|
| a | **What looks like a date conflict is two events**: the banns (last read 16 June) and the wedding (17 June). A site that puts both in one field "Marriage date" makes them look like one. |
| b | **One entry on two lines**, each with other witnesses (858 on file lines 1033 and 1034). |
| c | **A witness with a reader's question mark**: "Elizabeth LONNY?" (as GB.12 b). |
| d | **A mark instead of a signature** ("Bride signed x"): something about the bride that the register shows without saying it in words. |
| e | **An empty field written as "-"** (groom's occupation "-", a witness "- -"): the transcriber saw nothing there, which is not the same as not looking (see KQ.06). |
| f | **Two sources that may be about one couple** (GB.07 and GB.26): the step from document to person that our design leaves to the user and the `PUZZLE`. |

### GB.27 FreeREG: three burials of an Eliza Taunton in one village (row `CHURCH_BOOK`)

**How it was found:** a search on burials of "Elizabeth Taunton" 1821 to 1860 (to look for the woman of GB.07). Three results, all in Somerset, Montacute, St Catherine, Parish Register, all transcribed by [name]. The search for "Elizabeth" found "Eliza". None is the woman of GB.07 or the girl of GB.12 (she would be 16 in 1830 and 44 in 1858).

| Link | Entry number | Burial date | Name | **Age** | Abode |
|---|---|---|---|---|---|
| https://www.freereg.org.uk/search_records/68e672fcb18f7cc41441873f/eliza-taunton-burial-somerset-montacute-1830-04-16 | 338 | 16 Apr 1830 | Eliza TAUNTON | **5** | Montacute |
| https://www.freereg.org.uk/search_records/68e672fcb18f7cc41441875a/eliza-taunton-burial-somerset-montacute-1831-02-12 | 346 | 12 Feb 1831 | Eliza TAUNTON | **4d** (four days) | Montacute |
| https://www.freereg.org.uk/search_records/6904d98fb18f7c256232dab2/eliza-taunton-burial-somerset-montacute-1858-03-31 | 17 | 31 Mar 1858 | Eliza TAUNTON | **25** | **Union Work House** |

**Edge cases:**

| Nr | What |
|---|---|
| a | **An age in days** ("4d"). `AGE` must allow days (GEDCOM 7 does: `4d`). |
| b | **The same name for children who follow each other**: an Eliza of 5 buried in April 1830, an Eliza of four days in February 1831. Most likely a family that gave the next child the name of the one who died. Without the parents (not in this register) it cannot be proved. Three persons, one name, one village. |
| c | **A workhouse as abode** ("Union Work House"): a place that is an institution. |
| d | **The register numbers start again**: entry 17 in 1858, after 346 in 1831, so a new register was begun. The entry number alone does not point at one place; the volume is part of it (the same lesson as KQ.10). |

### GB.10 A deed reciting older deeds, with an old-calendar double year (row `SINGLE_DEED`)

**Link:** https://discovery.nationalarchives.gov.uk/details/r/4fe57817-7ddc-4859-842c-f8f95af3f9b8  
**Path:** 166 - Shropshire Archives › 465 - Sandford of the Isle › PART III › Family Settlements and Wills etc.  
**Reference:** 465/660 | **Title:** Assignment | **Held by:** Shropshire Archives (no date field was read; the latest date in the text is 1828)  
**Description (the beginning, as the catalogue gives it; shortened where marked …):** 1. Folliot Sandford, Esq., late of Alexander Buildings, now of Kensington Place in the Parish of Walcot, Somerset. 2. William Richard Stokes, Esq., of Shrewsbury Charles Scott Stokes, late of Basinghall St., now of Cateaton St., London, gentleman. Recitation of lease and release of **28 & 29 Jan. 1745/6** see 465/594 & 595. (Marriage settlement of Humphrey Sandford and Elizabeth Jones). Recitation of lease and release 22 & 23 November, 1770 (see 465/606 & 607) Hum: Sandford jnr. died in lifetime of his parents, a bachelor; Recital of part of Hum: Sandford snr.'s will leaving his property to Edward Harries in trust to mortgage them to raise £2,000 for Elizabeth, Frances, Barbara, Susanna & Charlotte equally; Hum: Sandford snr. died July, 1791 leaving Folliot and the said daughters; … Charlotte Sandford died intestate and on 3 July, 1828 letters of administration of her personal estate and effects were granted to Folliot … Recital of will of Elizabeth Sandford of 22 April, 1790 giving £600 … to be paid among her daughters, Elizabeth, Barbara, Susanna and Charlotte; **Elizabeth Sandford, the mother, died November, 1792** but the will was not proved in any ecclesiastical court in as much as the same related to real estate only; … by an indre of 1st October, 1806 (465/638); **Elizabeth Sandford died 4th August, 1815** and all arrears of the annuity were paid; Recital of indre. of 20th April 1825 (465/652); …

| Step | Ours |
|---|---|
| 166, Shropshire Archives | `REPO` |
| 465, Sandford of the Isle | `COLLECTION` |
| PART III | `SECTION` 🔶 (a numbered part of the list) |
| Family Settlements and Wills etc. | `SERIES` |
| 465/660, one deed | citation, or a record of its own when several traces use it |

**Edge cases:**

| Nr | What |
|---|---|
| a | **The old-calendar double year**: "28 & 29 Jan. 1745/6" (the year began on 25 March until 1752: January 1745 old style is January 1746 new style). Also two days for one act ("28 & 29": the lease and the release). |
| b | **Two women of one name in one document**: "Elizabeth Sandford, the mother, died November, 1792", and "Elizabeth Sandford died 4th August, 1815" (a daughter Elizabeth is named too). The document itself tells them apart only by "the mother". |
| c | **A document that recites other documents**, each with its own reference in the same collection ("see 465/594 & 595", "465/606 & 607", "465/638", "465/652"). A source that points at other sources: not `PARTOF`, not `MADEFROM` (see KQ.02 and KQ.19). |
| d | **Two generations of one name**: "Hum: Sandford jnr." and "Hum: Sandford snr."; the son "died in lifetime of his parents, a bachelor". |
| e | **Abbreviations in the catalogue text**: "Hum:", "indre." (indenture), "jnr.", "snr.". |
| f | **"late of … now of …"**: two addresses of one man, before and now (as GB.19). |
| g | A will **not proved** ("the will was not proved in any ecclesiastical court"): an event that did not happen is stated. |

### GB.28 A draft settlement, much amended, 1843 (row `SINGLE_DEED`)

**Link:** https://discovery.nationalarchives.gov.uk/details/r/84837087-dc1f-4922-8efd-26ee21e31cb9  
**Path:** 166 - Shropshire Archives › 330 2028 2029 2161 1008 1190 2369 - RECORDS OF THE BOYCOTT FAMILY OF RUDGE HALL › Boycott Additional › Boycott family › Harriet Boycott m. Henry Lanney Hunter  
**Reference:** 1190/86/10 | **Held by:** Shropshire Archives  
**Description (the beginning, as the catalogue gives it; shortened where marked …):** **23 August (1 June deleted) 1843. Draft, much amended.** 1. **(John Madocks of Glanywers deleted)**, Charles Mills of Lombard Street banker **(Henry Hugh Holbech of Alnsaton deleted)**. 2 The Right Hon Kenelm Lord Somerville and the Rt Hon Frances Louisa Lady Somerville his wife. 3 **Henry Lanney Hunter** the elder of Beech Hill near Reading esq. 4 Harriet Hunter of same spinster. … 6 **Henry Lannoy Hunter** the younger late of Beech Hill now of Queen Anne Street, Cavendish Square esq … 7 Thomas Boycott of Rudge Hall esq. Recital of indenture of 18 June 1824 … (2) Edward Ravenscroft esq (since decd) … Charlotte Boycott late of Gt Cumberland Place Middx spinster (decd) … Frances Louisa Lady Somerville, then Frances Louisa Hayman spinster, the 2 children of Frances Hayman deceased late wife of John Hayman esq … **Charles John Hayman died at Dinghpoor in the East Indies in September 1826 a backelor and intestate**, letters of administration granted 20 October 1827 to his father John Hayman PPC. John Hayman died 13 August 1839 … Charles Hunter died in 1825 a bachelor and intestate …

| Step | Ours |
|---|---|
| 166, Shropshire Archives | `REPO` |
| "330 2028 2029 2161 1008 1190 2369", Records of the Boycott family of Rudge Hall | `COLLECTION`, with **seven numbers** (see KQ.18) |
| Boycott Additional | `SERIES` |
| Boycott family | `SERIES` |
| Harriet Boycott m. Henry Lanney Hunter | `SERIES` or `CONTAINER` 🔶 (a group named after a marriage) |
| 1190/86/10, the draft | citation |

**Edge cases:**

| Nr | What |
|---|---|
| a | **A deleted date**: "23 August (1 June deleted) 1843". The document had a date that was struck out and replaced. |
| b | **Deleted persons**: two trustees were struck out and one put in. Is a deleted name a person of the document? (see KQ.17) |
| c | **One man spelled two ways in one document**: "Henry Lanney Hunter" and "Henry Lannoy Hunter" (also in the catalogue path). |
| d | **A draft**: not an original, not a copy; the deed itself may never have been made in this form. `NATURE` has no value for it (see KQ.16). |
| e | **A woman with a maiden name and a title**: "Frances Louisa Lady Somerville, then Frances Louisa Hayman spinster". |
| f | **A death abroad with place, month and year**: "died at Dinghpoor in the East Indies in September 1826 a backelor and intestate" (the spelling "backelor" is the catalogue's). |
| g | **"(since decd)", "(decd)"**: the document marks who has died since an earlier deed: a death without a date, only "before 1843". |

### GB.29 A wedding photograph with names, 1920s (row `PHOTOGRAPHS`)

**Link:** https://discovery.nationalarchives.gov.uk/details/r/95db66ab-3e71-42ce-b370-0c8108c8314a  
**Path:** 124 - Greater Manchester County Record Office (with Manchester Archives) › 1766 - PHOTOGRAPHS RELATING TO THE FAMILY OF [name]  
**Reference:** 1766/168 | **Title:** Phyllis Griffiths (daughter of Lois) nee Mills, and Mr. Willie Griffiths. Her sister Doris' wedding in the late 1920s. | **Description:** Negative Sheet Number 1/X40/33+30 | **Date:** 1920s | **Held by:** Greater Manchester County Record Office (with Manchester Archives)  
**Privacy:** a photograph of the 1920s; persons on it may have living children. Change the names before any use. (27 Nov: the name in the title of the collection replaced by [name]; she may be a person of today who gave the photographs. The persons on the photograph were adults in the 1920s and stay as found.)

| Step | Ours |
|---|---|
| 124, Greater Manchester County Record Office | `REPO` |
| 1766, photographs relating to one family | `COLLECTION` |
| 1766/168, one photograph | citation |

**Edge cases:**

| Nr | What |
|---|---|
| a | **The persons on the photograph are not the bride and groom**: it shows Phyllis and Willie Griffiths at the wedding of **her sister Doris**. A photograph of one event (Doris's wedding) whose snapshots are guests. |
| b | **Relations given by the catalogue**: "daughter of Lois", "nee Mills", "her sister Doris". |
| c | **A date by decade** ("1920s", "late 1920s"). |
| d | **A negative**: "Negative Sheet Number 1/X40/33+30". What the archive holds is a negative, not a print (see KQ.16). |

## 4. What the records show

1. **All seventeen fit the levels**, with the floating levels and the rules of the post (skip a step, the same level under itself, the `PHRASE` for the archive's own word). None needed a new level.
2. **Kew's "Division" has two meanings.** Sometimes it is who made the records (GB.13 medical department, GB.14 Chelsea Hospital, GB.16 immigration departments, GB.05 tithe commissioners: `ISSUER`), sometimes a division by kind of record (GB.02 wills, GB.15 records of service: `SERIES`). The archive's own word does not decide our level; what the step is named by does. This is the point of the floating levels and of the `PHRASE`.
3. **Kew calls places "Subseries".** The census (GB.03) and the tithes (GB.05) are divided by county and town, under the name "Subseries" and "Subsubseries". With us that is `JURISDICTION` (floating), and the `PHRASE` keeps Kew's word. This is Jamie's "LEVEL Row" exactly.
4. **Archives skip levels themselves.** In GB.13 and GB.05 the piece is not shown in the path. Rule 4 of the post ("skipped") is what a national archive does.
5. **Units named by a range** (new kind of name, not a date, place or maker): "Moor - Mor" (GB.14, surnames), "1-1000" (GB.15, official numbers), "Quire numbers 501-550" (GB.17), "BNA 9501 - BNA 10000" (GB.16). They are fixed levels (`CONTAINER`, `VOLUME`); the range is their title. No floating level is needed for them.
6. **A whole series of duplicates** (GB.16): one `NATURE DUPLICATE` on the series node counts for everything below it.
7. **Images at a second keeper** (GB.03, Findmypast): a scan node of its own with its own `REPO`. This is the case of the post's example (an index at Open Archives).
8. **A local archive** (GB.06) with its own reference shape (`EP17/2/2/2`) and its own number in the catalogue (143): the chain works the same.
9. **The three parts of Kew's citation** (institution, catalogue reference, internal identifier) are our `REPO`, the chain, and the citation (part 2.1).
10. **Four record offices besides Kew** (GB.06 Birmingham, GB.07 and GB.21 East Sussex, GB.22 West Sussex, GB.08 the National Library of Wales), each with its own reference shape. The catalogue of Kew describes them; it does not hold them.
11. **One document that contradicts itself** (GB.13 c and d, GB.07 c): ages and dates that disagree inside one trace. These are ready-made cases for `DOUBT` and `SETTLE`.
12. **A surname that does not show the father** (GB.07 a and b): exactly the case Tien asked for ("a marriage where kids were assigned their new fathers name"), here the other way round: the child kept the name of the absent husband.
13. **Roles written by the archive itself** (GB.18 "Appellant", "Respondent"; GB.22 "Subject", "mother", "putative father"): what our `ROLE` line does.

**Still looked for, not found yet:** an impossible date (like 29 February in a year without it), children taking a new father's name after a marriage. (The old-calendar double year was found later: "28 & 29 Jan. 1745/6" in GB.10.) These are hard to find by searching the catalogue, because the catalogue rarely describes them; they show in the record itself.

## 5. Open points found here (❓ for Tien; nothing decided)

| Nr | What | Seen in |
|---|---|---|
| KQ.01 | **Former references.** Archives renumber; Kew shows "Former reference in its original department" and "Former reference in The National Archives". GEDCOM 7 allows `CALN` more than once under a `REPO` (checked in the 7.1 files), but nothing marks one as former. Is a mark needed, or is a note enough? | GB.03, GB.04, GB.06 |
| KQ.02 | **Related and separated material.** The tithe apportionment (IR 29), its map (IR 30) and its file (IR 18) belong together but stand in three series. `PARTOF` and `MADEFROM` do not say "belongs with". Is a line needed, or is this the job of a note? | GB.05 |
| KQ.03 | **The census level in our table.** Our `CENSUS` row has the census as `COLLECTION`. At Kew it is a `SERIES` under the department `RG`. Both are right for their archive; the row may need the words "or a `SERIES`, when an archive keeps it under a department". | GB.03 |
| KQ.04 | **Kew's own seven level names** (Department … Item) could be given as an English example beside our table, as Tien asked on 21 Nov ("I think maybe we should add this to our schem as an English example"). | part 2.2 |
| KQ.05 | **A date outside the period of the step above it.** The divorce file of 1866 stands in the subseries "1867-1884 Series". Should a checker warn, as it warns when the order of the levels is broken? | GB.18 |
| KQ.06 | **A known gap.** "[discharge date not given]", "[discharge reason not given]": the cataloguer says that the record is silent. That is different from a fact nobody has looked for. Is there a way to say "the source does not give this"? | GB.20 |
| KQ.07 | **Additions by the cataloguer.** "8 March [1844]": the year was added in square brackets. When a user copies it, the value comes from the catalogue, not from the surgeon. Enough to keep the brackets in the transcript? | GB.13 e |
| KQ.08 | **A catalogue path that differs from the reference.** West Sussex shows the record under the finding aid "PLDB" while its reference is "Par/176/34/1/1/". Which one is the chain: the reference, or the catalogue path? | GB.22 |
| KQ.09 | **A transcript made by a machine** (OCR) with reading errors ("tho name"). `NATURE TRANSCRIPT` says a text was written out, not that a machine did it and that it has errors. Is that worth a value or a note? | GB.01 |
| KQ.10 | **A page number that needs its quarter.** In the GRO index "1d 294" exists four times a year. When the page becomes a `PAGE` record, its parent must be the quarter (`TIMESPAN`), or the record cannot be told apart. The chain does this by itself, but only when the user makes the quarter a step. | GB.25 c, d |
| KQ.11 | **A newspaper issue with a number and a date** (issue 28504 of 16 June 1911). Our table says a step named by a date is a `TIMESPAN`. Which name counts when it has both? | GB.01 |
| KQ.12 | **A reader's doubt on one word.** "Meriel?" — the transcriber is not sure of the reading. In our design a `DOUBT` belongs to a snapshot line; here it is about how one word was read, by one reader of one transcription. Is the question mark kept in the `TRANSCRIPT`, and is the doubt a `DOUBT` of the user who copies it? | GB.12 b |
| KQ.13 | **Two transcriptions of one entry**, by two people, online as two records. Two `NATURE TRANSCRIPT` nodes with `MADEFROM` the same register: is the transcriber a line of the node (who made this copy)? `ISSUER` says who made the records, not who copied them. | GB.12 a, GB.25 a |
| KQ.14 | **Banns and wedding**: two events, often in two books, one week apart. FreeREG gives the banns a "Marriage date". In a trace the banns are their own event (`MARB`); when a user only has the banns, he must not write a marriage. Is a sentence needed in the spec (or the TRACE-TYPE table: is there a type for banns)? | GB.26 a |
| KQ.15 | **One entry split over two transcribed lines** with other witnesses. When both lines are found, they are one trace with one citation (`ENTRY 858`), and the witnesses of both lines are snapshots of it. Worth an example? | GB.26 b |
| KQ.16 | **`NATURE` for a draft and a negative.** The eight values (`ORIGINAL`, `DUPLICATE`, `COPY`, `INDEX`, `TRANSCRIPT`, `TRANSLATION`, `SCAN`, `OTHER`) have no word for a draft (GB.28) or a photographic negative (GB.29). `OTHER` with a `PHRASE` covers them; or are they common enough for values of their own? | GB.28, GB.29 |
| KQ.17 | **Deleted text in a document.** A date and two names struck out (GB.28). Are deleted names persons of the trace (with a role), or only part of the transcript? | GB.28 |
| KQ.18 | **A collection with several numbers**: "330 2028 2029 2161 1008 1190 2369" (seven accession numbers for one family's records). One `CALN` with all seven, or seven `CALN` lines? | GB.28 |
| KQ.19 | **A document that recites other documents** (GB.10: "see 465/594 & 595" and four more). Together with KQ.02 (related material): is there a line for "this source refers to that source"? | GB.10 |
| KQ.20 | **A person whose being alive is not known**, and the document asks it (GB.01 b: "whether he is now living or dead"). A snapshot of him says he was named in a will and left Penrith in 1890; nothing says he died. The design has `LIFESTAT` for records; for a person, his card simply shows no death. Is that enough, or should a document that explicitly does not know (as KQ.06) be able to say so? | GB.01 |
