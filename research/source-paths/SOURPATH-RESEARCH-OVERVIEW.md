# 🔬 Source paths in real archives: research overview

**Version:** 1.0.10006  
**Created:** 2026-11-27 11:15 MET, Chat 50  
**Updated:** 2026-12-02 20:15 MET, Chat 50  
**Author:** Tineke (Mother10) | Assisted by👽: Claude AI (Chat 50, Opus 5.5)  
**Status:** first draft, for Tien to read. Not yet posted. Part 6 is for Tien only and comes out before posting.  
**Links:** all links to the research files are relative, and use the file names without their version (Tien removes the version from the names before uploading). They work without change when this file and the research files stand in the same folder of the repository.  

---

## Version History

- **v1.0.10006** (2026-12-02 20:15, Brother 50) - The file table: FIELD-CANDIDATES now holds FC.01 to FC.08 (one row taken out on 2 Dec). Nothing else changed.
- **v1.0.10005** (2026-12-01 10:16, Brother 50) - The example IDs renumbered (Tien 30 Nov 18:24 to 18:58: "I thought we decided that we would use the real country codes for the examples"; 18:44: Matricula AT, the Polish archive PL, FamilySearch its own code). Every example now has the code of the country of the website where it was found and a number (row 26 of SOURCE-EXAMPLES, now for all research files): GB, DE, AT, PL, FR, US, and FS for FamilySearch. Done once by script (`conv_ids2.py`) from the checked table ID-MAP (build 10001); 99 IDs changed, 6 ranges rewritten. The version history above this line keeps the old IDs, because it records what was done at the time. The old → new list of every example is in the version history of its research file. Nothing else changed.
- **v1.0.10004** (2026-11-29 17:36, Brother 50) - The field list is published with the research files (Tien 29 Nov 17:34), so part 4 links to it and part 5 lists it. The design post (build 10022) now has one link at its end, to this overview. Nothing else changed.
- **v1.0.10003** (2026-11-27 15:44, Brother 50) - Tien 27 Nov 15:44: SOURCE-EXAMPLES will stand as a file beside the others (it was posted as a post before). Part 5: its row now links to the file like the others; "which is public" now says it is in the same folder. Part 6: the question about its link taken out. Nothing else changed.
- **v1.0.10002** (2026-11-27 15:31, Brother 50) - Tien 27 Nov 15:30: her AI paragraph (Nr01 to Nr05) added at the end of part 2, as "What I learned"; the name of the project taken out of the text (Nr06); the file names in the table of part 5 without their version, because Tien removes the version from the names before uploading (Nr07). Part 6 updated.
- **v1.0.10001** (2026-11-27 11:15, Brother 50) - First draft, on Tien's request of 27 Nov 11:14: a chapter on why the research was done and how ("without the research we will never be able to see before the design is live if the design can hold what we want", and why "10 BIRT and 10 MARR do not help"), that the files show the path and not the GEDCOM, then the results condensed by problem, and the files. Built on COMBINED-DOC-PLAN-B50-10001 (points 1 to 9). The title is Brother 50's proposal (🔶), after Tien's "SOURpath Research Overview".

---

## 1. 🎯 Why this research was done

The source design ("sources as a chain") describes where a source sits: an archive, a collection in it, a series, a volume, a page, an entry. Each step is a record of its own, linked to the one above it, and each step says what kind of step it is.

A design like that can look right on paper and still fail on the first real archive. And the moment to find that out is **before** the design is live. Once it is in the specification and in programs, every change costs years: files already written, programs already built, users already used to it. So the question had to be answered first: **can this chain hold the sources people really use, written the way archives really write them?**

That cannot be answered with made-up examples, because made-up examples fit the design they were made for. It had to be tested on real references, exactly as archives and websites show them.

**Why ten baptisms and ten marriages would not have helped.** The chain does not describe the event; it describes the path to the document. Ten baptisms from one church book test the same path ten times. What differs from source to source is the *kind* of source and the way an archive arranges it: a church book is not kept like a civil register, a census is cut into enumeration districts and sheets, a military register is filed by class and recruiting office, a notary's acts sit behind his own index, a printed casualty list has issues and running page numbers, and a website index sits between the user and all of them. So the search went for as many different kinds of sources, archives, countries and websites as possible, and for the odd cases on purpose.

## 2. 🧭 How it was done

**Two rounds.** First 51 references from archives in seven countries (the Netherlands, Belgium, Suriname, France, Germany, England and Wales), found on eight websites in three countries. Then 35 more references and 14 record collections, from archives in France, Germany, Poland, the United States, Canada, the Czech Republic and Denmark, read on 15 more websites: national and regional archive portals, church book portals, volunteer projects, FamilySearch and Find a Grave. Together about a hundred examples, from archives in twelve countries, read on 23 websites.

**Who did what.** I did this research together with Claude, an AI assistant made by Anthropic. Claude read the websites and wrote the files; I chose where to look, opened pages that need my own login, grabbed pages and screenshots, checked the results and made the decisions.

**How the websites were read.** As a user reads them: by opening pages and clicking through. One exception, a scripted read of FamilySearch that was stopped at the third try, is told in full in the FamilySearch file. No password was ever typed by the assistant; where a page needed a login, I signed in myself. Paid scans were not opened.

**What each record in the files shows.** Every record has:

- how it was found, the address of the page, and when it was read;
- the page text **as found**, unchanged (where something is left out, the file says so);
- **the chain, as read**: the steps from the archive down to the entry, with the level of each step;
- its **edge cases** ⚠️: what is unusual, and what it means for the design;
- the links on the page that lead to more about the same record, followed or not yet.

**The files show the path, not the GEDCOM.** They test whether each piece of a real reference has a place in the chain, and which place. They do not show the GEDCOM lines a program would write from it; how the chain is written in GEDCOM is shown in the design post itself.

**Checked afterwards.** Where the files said "I think" or "to check", those points were checked later on the web. Each check is marked ✔️ (or ❓ when it could not be settled), with its source. One guess turned out wrong and was corrected in the file, not hidden.

**Names.** A person born after 1925 is written [name], and so is a person of today who made or gave a record (a volunteer, an uploader, the maker of a database). Everyone else stays as the source shows them.

**What I learned.** While designing this and doing the research, one more thing became clear to me. Placing each piece of a real reference in the right step of the path takes judgement, and an AI assistant was a real help with that: it read the pages, recognised the source path in them (the archive, its collections, the volume, the page, the entry), proposed where each piece goes, and I checked and decided. Genealogy software will more and more work that way too (the tools page of gedcom.io already lists a plugin that lets the AI assistant Claude read and update GEDCOM files). So a design should not only fit how programs are written today. Where it can, it should keep the data in a form that such help can work with in the future: the archive's own words kept (`PHRASE`), the reference kept exactly as found (`ORIGPATH`), and every step saying what kind of step it is (`LEVEL`). I think that is one of the most important things I learned doing all this.

## 3. 🧪 What was found

**All examples can be written with the chain as it is now.** No example needed a new level, and no example broke the order of the levels. Three cases raise questions that the design does not decide yet:

1. **A source with no call number at all**, only a permanent web identifier (an ARK, a UUID, a NARA identifier). Then "the same repository with the same call number" has nothing to compare.
2. **A source with two dates**: the years it covers, and the year it was made (a register of 1856, rebuilt in 1927).
3. **An image number and a page number that differ.** A citation may need both.

The table below condenses the edge cases of all files into problems. Each problem names the countries and the records where it was seen, so that a reader can look up the real case.

**How to read the class.** The class says what goes wrong if the specification says nothing about the problem:

- **A**: data is lost, or lands in the wrong place.
- **B**: data is kept, but every program will do it differently.
- **C**: it already fits; the row shows that the design holds it.

Within a class, a problem seen in more countries comes first.

| Nr | Problem | Seen in | Records (examples) | Class | What the design does now |
|---|---|---|---|---|---|
| P.01 | **Image number is not the page number.** Bild 114 holds page 113; one image shows two pages; the page of one PDF; a citation that is the same for every image of a collection. | Germany, USA, FamilySearch | DE.02, AT.01, DE.04, DE.08; FS.02; FS.05 | A | No place for an image number; it ends up in a note. Open question 3. |
| P.02 | **No call number, only an identifier.** A UUID ("should only be referenced by its UUID"), an ARK, a NARA identifier, an archive's permalink, a portal's own number. | Germany, France, USA | DE.02, DE.09, DE.10; FR.05, FR.16; FS.03 | A | The rule "same repository + same call number = same source" has nothing to compare. Open question 1. |
| P.03 | **Two dates: covered and made.** Registers rebuilt in 1927 and after the fire of 1871; copies made in 1960-1964 of schedules of 1850-1880; a typed copy of a family Bible made in 1950; a second copy with overlapping years. | France, USA, England, Germany | FR.11, FR.12; US.01; GB.23; DE.03 | A | One date for the source. Open question 2. |
| P.04 | **Many numbers for one thing.** One roll of film with five identifiers in two catalogues; one printed issue with three numbers; order number, permalink and page number side by side; seven accession numbers for one family's papers; former references after renumbering. | USA, Germany, England, France | US.01, FS.01; DE.09, DE.10; GB.03, GB.04, GB.06, GB.28; FR.10 | B | Fits as several numbers, but which one is "the" call number, and which is a former one, is not said. |
| P.05 | **The kind of record depends on the law of the time.** A civil register kept by the pastor under Napoleon; Baden's church books that were the civil register; French civil registration in the Rhineland; the Republican calendar in titles. | Germany, France | DE.03, DE.05, DE.07, DE.09; FR.02, FR.03, FR.04 | C | `NATURE` and `ISSUER` (who made it) hold it. |
| P.06 | **Copies, indexes and transcriptions of every kind.** Duplicates, indexes made from several books, a notary's own index, transcriptions by volunteers (two of one entry), census lines read by artificial intelligence with misread names, a machine-read newspaper, a draft, a photographic negative. | all countries | DE.03, DE.07, DE.10; FR.03, FR.14; US.01; GB.01, GB.12, GB.28, GB.29 | B | `NATURE` with `MADEFROM` holds most; some kinds have no value yet (made by machine, draft, negative), so `OTHER` is used. |
| P.07 | **Places that changed.** Communes absorbed into a town (and later split again), departments renamed, places that changed country, a catalogue that names a place by a district made in the 1970s, an archive that divides by place under its own word ("Subseries"). | France, Germany, England, FamilySearch | FR.01, FR.06, FR.08, FR.10; DE.04, DE.09; GB.03, GB.05; FS.07 | B | A place step is a `JURISDICTION`; that the name belongs to another time is not said. |
| P.08 | **The archive's own words for its levels.** Tektonik, Bestand, Gliederung; Record Group, Series, File Unit; Department, Division, Piece, "Subseries" for counties; Okres, Obec. | Germany, USA, England, FamilySearch | DE.04, DE.05; US.01; GB.02-GB.06, GB.13-GB.17; FS.05, FS.07 | C | `LEVEL` with a `PHRASE` keeps the archive's own word beside ours. |
| P.09 | **Who keeps it and who owns it.** Archives deposited by a commune in the department's archive; one paper named in two repositories; scans on a portal while the book stays in the archive that holds it ("Signatur Lokal"); printed lists with no archive at all; a court that keeps its own files. | France, USA, Germany, England, FamilySearch | FR.07, FR.12, FR.13; US.01, FS.01; DE.03, DE.10; GB.01; FS.16 | C | `REPO` for the keeper; a second `REPO` and `URL` for the scan; the publication itself where there is no archive. |
| P.10 | **The website between the user and the record.** Index entries with a wrong event type, places "as found" beside places standardised, websites that cite themselves with the version date of their index, collection titles that change with the user's language, a paid notice laid out like a result. | USA, FamilySearch, France | FS.02, FS.03, US.04; FS.05, FS.06, FS.14; FR.02, FR.16 | B | `URL` with its `DATE`; but whether that date is the day the user looked or the website's version date is not said. |
| P.11 | **Call numbers that are not what they seem.** A number that looks like a year; the call number of the microfilm, not of the paper; a letter that states the outcome of a pension claim; a list of volumes with a gap; the whole path inside one call number; numbers only (66/438/0/2/178). | France, USA, Germany | FR.04, FR.10, FR.11, FR.13, FR.15; US.02, US.03; DE.04, DE.05, PL.01 | C | The call number is text and is kept as found; `NATURE` says when the user reads a film. |
| P.12 | **One source points at another.** An index entry that points at an act in another collection; a deed that recites older deeds; a map, its apportionment and its file in three series; a decree list and a file box. | France, England | FR.09, FR.10; GB.05, GB.10 | B | `PARTOF` and `MADEFROM` do not say "refers to" or "belongs with". |
| P.13 | **As found means as found.** Typing slips, odd spacing, rubbish in the page text, a typo copied into a citation, abbreviations, an open bracket, a cataloguer's year in square brackets. | all countries | FR.04, FR.07, FR.13; FS.01, FS.02; FS.15; GB.13 | C | `ORIGPATH` keeps the reference exactly as found; the steps hold the cleaned words. |
| P.14 | **Sources that correct or contradict.** A later casualty list corrects an earlier one (missing, then prisoner); ages and dates that disagree inside one document; a printed form that names another court than its index. | Germany, England, USA | DE.10; GB.13, GB.07; FS.03 | C | Each line is its own citation; weighing them is the work of the other chapters (doubt and settle), not of the chain. |

**Names and persons.** Many edge cases are about the persons in a record (an alias, ten spellings of one man, roles written by the archive, a child that carries another man's surname). They are kept in the files because they matter for the rest of the design, but they do not concern the source chain.

## 4. 🧩 What comes next

The open questions and the problems of class A and B are collected, together with a list of candidate fields (for example a field for the image number): [FIELD-CANDIDATES.md](FIELD-CANDIDATES.md). It is a working list: nothing in it is decided. When all example files are done, they become a chapter of the source design: which fields are needed, and why a field and not a note. A note is fine for things that are rare; but a thing that turns up in many countries, and that a program must do something with, needs its own place, or users will put it in a note again and no program can use it.

## 5. 📂 The original working files

The results above were **condensed to make them readable**. The original working files can be seen by anyone who wishes. They are shown **as they were made**, with our comments, times and mistakes left in, so that others can check what was done, ask for more, or do it again. What was added later is marked in each file.

**The IDs.** Every example has an ID: the code of the country of the website where it was found, and a number (GB, DE, AT, PL, FR, US, NL; FS = FamilySearch). An ID is a name, not a place: it never changes. Until 1 Dec the research files used one letter per file (K., D., F., U., C.); the old → new list is in the version history of each file.

| File | What is in it | Records |
|---|---|---|
| [GERMANY-EXAMPLES.md](GERMANY-EXAMPLES.md) | Church books on Archion and Matricula, state archives, a Polish archive, Baden's civil registers, a village database in the format of a team of researchers, the printed casualty lists of the First World War | DE.02-DE.10, AT.01, PL.01 |
| [USA-EXAMPLES.md](USA-EXAMPLES.md) | NARA's catalogue, pension files, the 1880 census, a naturalisation declaration, a shared family tree, Find a Grave | US.01-US.04, FS.01-FS.04 |
| [FRANCE-EXAMPLES.md](FRANCE-EXAMPLES.md) | FranceArchives and departmental archives, military registers, notaries, naturalisation, rebuilt civil registration, the "Base de noms", the "Morts pour la France" | FR.01-FR.16 |
| [FAMILYSEARCH-COLLECTIONS.md](FAMILYSEARCH-COLLECTIONS.md) | Fourteen record collections of FamilySearch, how they are browsed and cited | FS.05-FS.18 |
| [KEW-EXAMPLES.md](KEW-EXAMPLES.md) | The National Archives (Kew) and English record offices, FreeBMD, FreeCEN, FreeREG, the London Gazette | GB.01-GB.29 |
| [FIELD-CANDIDATES.md](FIELD-CANDIDATES.md) | The fields the research may ask for, each tested on three questions, with the problems they come from | FC.01-FC.08 |
| [SOURCE-EXAMPLES.md](SOURCE-EXAMPLES.md) | The Netherlands, Belgium and Suriname: references per kind of source | NL, BE, SR |

**The Kew file looks different.** It is the oldest file and has no table "the edge cases in one list"; its edge cases are in each record and together in its parts 4 and 5.

**What is not shown, and why.** The real documents behind our worked examples are not published. Those examples use changed names and dates on purpose, and the real documents would lead straight to the real persons; some of them are recent. The Dutch and Belgian research itself is in SOURCE-EXAMPLES, which is shown here with the other files.

---

👽 ***Disclosure:*** *This text was worked out with the help of Claude, an AI assistant made by Anthropic. I read, tested and corrected every part of it before publishing. The choices are mine, and so is every mistake.*

---

## 6. For Tien (not for posting)

- 🔶 **The title.** Your idea was "SOURpath Research Overview". I used "Source paths in real archives: research overview", because "SOURpath" is our own shorthand and a reader new to the design may not know it. Other options: "Testing the source chain on real references", "What real source references look like". Your choice.
- 🔶 **"Who did what"** in part 2 is written in your voice; please check that it says it the way you want.
- 🔶 **The table of part 3** is my condensing of about 150 edge cases into 14 problems. The class of each row is my proposal, by the rule agreed on 26 Nov.
- 🔶 **Part 4 ("What comes next")** mentions the field candidates without a link, because that list is still temporary.
- **Your AI paragraph** stands at the end of part 2 ("What I learned"), with your changes of 15:30; the same paragraph goes into the main post (build 10017). The plugin on the tools page was checked on 27 Nov: https://gedcom.io/tools/ lists a "Claude Code plugin" (vaelen/gedcom-skills) for reading and updating GEDCOM 5.5.1 and 7.0 files.
- **File names:** the research files are made with their version in the name, as always; you remove it before uploading. Inside the research files, the few mentions of other files in the text (not in the version histories) are now without version as well.
