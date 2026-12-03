# FIELD-CANDIDATES: fields the example files may ask for

**Version:** 1.0.10014  
**Created:** 2026-11-26 11:51 MET, Chat 50  
**Updated:** 2026-12-03 11:22 MET, Chat 50  
**Author:** Tineke (Mother10) | Assisted by👽: Claude AI (Chat 50)  
**Status:** working list, published as it stands. Where Tien decided, her words stand in the last column of the row; the rest is open. When all example files are done, this list becomes a chapter of the source design: which fields, and why a field and not a `NOTE`.  
**Purpose:** collect every place where real references hold something that has no field of its own, so that users would put it in a `NOTE` again.

---

## Version History

- **v1.0.10014** (2026-12-03 11:22, Brother 50) - Point (1) of the line of build 10013 reworded, in the same words as the line of build 10010 (Tien 3 Dec 11:20: "Maybe just as in line 17: something like 'a row from outside the research'"). Nothing else changed.
- **v1.0.10013** (2026-12-02 20:15, Brother 50) - Tien's review of 2 Dec (11:04, 14:52, 19:45, 20:12). (1) A row from outside the research is taken out (Tien 14:52); old FC.09 is now **FC.08**; the history line of build 10010 is reworded. (2) Every candidate starts with its name, as a dotted path of tags (Tien 11:04: "for a user its easier to see what names we propose"). (3) FC.04: the values of `CALLKIND` (14:52: "I agree with your Callkinds"); two examples under the table (19:45), the first one with an empty `CALN` and its `MEDI`, which replaces `MEDI` directly under `REPO` (19:45: "I also think it should be (b)"). (4) FC.05: one pointer with a kind (20:12: "yes one pointer with a kind, that's better. We can add values when needed"); FR.16 added as a case; for now a `NOTE` with `KIND TODO`. (5) FC.06: the rules for the `DATE` under `URL` and its values (19:45). (6) FC.08: `MADEBY` (14:52: "I like the MADEBY"). (7) Part 3 rewritten as a table of every kind found, with four new `NATURE` values (19:45: "I lean to new values for REBUILD, MICROFILM (not 2 tags COPY + MEDI FILM), EXTRACT, DRAFT (GB.28), NEGATIVE"; and later in the same message: "maybe better use COPY and MEDI film, and not add a NATURE value for it"). (8) Part 4: the `DATE` under `URL` decided, N-SC.9 noted, a new row on a source without a call number; part 6: the struck-out date of GB.28. (9) The 🔶 marks of part 1 and of FC.05 to FC.07 are gone: Tien decided them (11:04 Nr04). (10) Part 7 is gone: every question in it is answered (11:04 Nr08). (11) The status line says what is decided. (12) Layout: the long tag paths are broken over lines with `<br>`, and FC.07 lost "(`JURISDICTION`)" in its third column (the word stays in the last column), so that the table fits GitHub's width: measured 948 px in 948 (build 10012 was 985).
- **v1.0.10012** (2026-12-01 10:16, Brother 50) - The example IDs renumbered (Tien 30 Nov 18:24 to 18:58: "I thought we decided that we would use the real country codes for the examples"; 18:44: Matricula AT, the Polish archive PL, FamilySearch its own code). Every example now has the code of the country of the website where it was found and a number (row 26 of SOURCE-EXAMPLES, now for all research files): GB, DE, AT, PL, FR, US, and FS for FamilySearch. Done once by script (`conv_ids2.py`) from the checked table ID-MAP (build 10001); 15 IDs changed, 0 ranges rewritten. The version history above this line keeps the old IDs, because it records what was done at the time. The old → new list of every example is in the version history of its research file. Nothing else changed.
- **v1.0.10011** (2026-11-29 17:36, Brother 50) - To be published with the research files (Tien 29 Nov 17:34: "Yes lets publish the fields list too"): status line. New row FC.09, from Tien's question of 16:24 (Nr09: "do we need one extra enum: ASSISTANT for NATURE? Used when an AI assistant found and/or read the data") and Brother 50's answer of 16:26, agreed 17:34 ("ok with your advices"): not a value of `NATURE`; "made by a machine" is a line under `NATURE`, and "read with an AI assistant" belongs to the citation.
- **v1.0.10010** (2026-11-29 10:47, Brother 50) - A row from outside the research was added; it was taken out again in build 10013, because this list holds only what the research found.
- **v1.0.10009** (2026-11-28 20:02, Brother 50) - Tien's review of 28 Nov 20:01 (FC.02, FC.04 to FC.07) written into the rows (the earlier open questions of these rows are answered, and replaced). FC.02 and FC.04 joined: a `CALLKIND` under `CALN`. FC.05: either two pointers or one pointer with a kind, both optional. FC.06: a kind on the `DATE` under `URL`. FC.07: solved by the new `SPLAC`, which is needed for it. Part 4: the row on `URL`.`DATE` points to FC.06. Her words: FC.02/FC.04 "Yes I think a `CALLKIND` might work. Then at least a user can describe what he found properly." FC.05 "If we do a pointer with a PHRASE, software has no idea what pointer it is. Either 2 pointers (REFERSTO and BELONGSW) or a general pointer with a kind. Both optional, then they don't clutter the GEDCOM." FC.06 "Maybe give that URL.DATE a KIND?" FC.07 "The new SPLAC structure has PERIODS … I think in that CASE a JURISDICTION must point to the correct SPLAC (from that period). We should mention, for this to be solved, we DO NEED the new SPLAC!!!" The table keeps short versions.
- **v1.0.10008** (2026-11-27 17:55, Brother 50) - The div with a style taken out of the header again, because GitHub strips `style` (Tien 17:55); "Seen in" stays vertical. Measured in a GitHub-style render at GitHub's width: the table is now 952 px wide in a space of 948, so it just fits; every extra pixel for "Open questions" (tried: 8 to 22 non-breaking spaces) brings back the scroll bar. No content changed.
- **v1.0.10007** (2026-11-27 17:52, Brother 50) - The header of the table of part 2 as Tien found it works (17:52): "Seen in" vertical too, and "Open questions" in a div of 185 px wide. No content changed.
- **v1.0.10006** (2026-11-27 17:42, Brother 50) - Built from 10003, with only Tien's three changes of 17:20 (Tien 17:42: "Can you just do what I proposed?"): "Seen in" as two-letter country codes, one per line, with 🔍 for FamilySearch; "Class" as a vertical header; the tests as T1, T2, T3; a key above the table. The text in T2 stays in T2. No content changed.
- **v1.0.10005** (2026-11-27 17:38, Brother 50) - Short table with each candidate in full below it. Not used: Tien had to scroll up and down (17:42).
- **v1.0.10004** (2026-11-27 17:20, Brother 50) - Tien's three changes, but the T2 text moved into "Open questions". Not used: the rows got too high and T2 ran into the questions (17:37).
- **v1.0.10003** (2026-11-27 16:58, Brother 50) - Filled from the research overview (SOURPATH-RESEARCH-OVERVIEW, part 3, problems P.01 to P.14), on Tien's 16:57: "I think we now have to do the field file dont we? as we now have the list of edge cases." FC.01 to FC.03 get the countries of the overview; new candidates FC.04 to FC.07 (all 🔶 Brother 50's proposals). New parts: 3 (new values for `NATURE`, not fields), 4 (sentences the spec must say, not fields), 5 (a `NOTE` is enough, so far), 6 (already fits: no field needed), 7 (questions for Tien).
- **v1.0.10002** (2026-11-26 16:04, Brother 50) - The column "Tests 1 / 2 / 3" split into three columns with their own names, because the numbers said nothing without part 1 (Tien's question of 16:04). Nothing else changed.
- **v1.0.10001** (2026-11-26 11:51, Brother 50) - Started, after Tien's go of 26 Nov 11:48 ("Field candidates YES"). First row IMAGE, from Tien's 11:30: "Now I have seen many edge cases about 'image' … we might also need a field IMAGE … I think that should be a text field so users can not only write an image nr, but also something like 'Image 33 on page 34' etc." Rows 2 and 3 are my own proposals (🔶), taken from the waiting rows W.54 and W.55 of CHANGE-LIST-B50-10035.

---

## 1. How this list works

- **Field or `NOTE`?** A candidate becomes a field only if it passes all three tests (proposed by Brother 50 on 26 Nov 11:31, agreed by Tien 11:48 together with this list):
  1. **Several countries:** it shows up in the references of more than one country.
  2. **A program does something with it:** sort, compare, link, or show it in its own place. If a program only has to show the text, a `NOTE` is enough.
  3. **A value, not a story:** it can be written in a few words or numbers.
- **Class**, the importance (same proposal): **A** = without it data is lost or lands in the wrong place; **B** = it is kept, but every program will do it differently; **C** = it already fits, the row is proof that the design works. Within a class: the more countries, the higher.
- **P.nn** are the problems of the research overview (part 3); the records are named there by their IDs: the code of the country of the website where they were found, and a number (GB, DE, AT, PL, FR, US, NL; FS = FamilySearch).
- A row says what we saw and what we think. Where Tien decided, her words stand in the last column; the name of each candidate is written first, as the dotted path of tags where it would stand.

---

## 2. The candidates

**Key to the table.** **Seen in:** DE Germany, FR France, US United States, GB England (United Kingdom), 🔍 FamilySearch (collections from many countries). **T1** = in several countries? **T2** = does a program do something with it? **T3** = a value, not a story? (see part 1). ✅ yes, ❓ not sure, ❌ no. **Class:** A, B or C (see part 1).

| Nr | Candidate | From | Where it would go | Type | S<br>e<br>e<br>n in | T1 | T2 | T3 | C<br>l<br>a<br>s<br>s | Open questions |
|---|---|---|---|---|---|---|---|---|---|---|
| FC.01 | `CITA.IMAGE`<br><br>The number of the image in a scan or film, beside the page | P.01 | `CITA` (it points at one place in the source, like `PAGE`) | Text, so that "Image 33 on page 34", "images 12-13" or "Bild 46" all fit (Tien 26 Nov 11:30) | DE<br>US<br>🔍 | ✅ | ✅ show it, open the scan at that image | ✅ | A | An image number means something only in one copy: the same page can be Bild 114 on Archion and another number on a film. Must `IMAGE` then stand with the `URL` (or the film) it belongs to? Open question 3 of the post; W.56. |
| FC.02 | `SOUR.REPO.`<br>`CALN.CALLKIND`<br><br>An identifier for a source that has no call number (ARK, UUID, NARA identifier, permalink) | P.02 | joined with FC.04 | Text | DE<br>FR<br>US | ✅ | ✅ compare: is this the same source? | ✅ | A | **Tien 28 Nov 20:01:** joined with FC.04: the identifier stands in `CALN` as found, and `CALLKIND` says what it is (`ONLINEID` or `ARK`). W.54. |
| FC.03 | *(no name yet)*<br><br>The date a source was made, beside the years it covers | P.03 | `SOUR` | Date | FR<br>US<br>GB<br>DE | ✅ | ✅ sort, and see that a copy is later than its original | ✅ | A | A second date, or part of `NATURE` with `MADEFROM`? Open question 2 of the post; W.55. |
| FC.04 | `SOUR.REPO.`<br>`CALN.CALLKIND`<br><br>What kind of number a call number is: the current one, a former one, a website's own number, a lasting identifier | P.04, P.11 | under `CALN` (in the `REPO` line of a `SOUR`), beside `MEDI` | a short list of words, plus `OTHER` | US<br>DE<br>GB<br>FR | ✅ | ✅ compare: two sources with the same *current* number are the same source; a former number must not count | ✅ | B | **Tien 28 Nov 20:01:** yes, `CALLKIND`; it also holds FC.02. **Values, Tien 2 Dec 14:52** ("I agree with your Callkinds"): no `CALLKIND` = the archive's current call number, so every GEDCOM 7 file stays right; `FORMER`; `ONLINEID` (the number a website gives: a NARA identifier, Kew's UUID, a permalink); `ARK` (a lasting identifier); `OTHER` with `PHRASE`. A film number needs no value: `MEDI FILM` on that `CALN` says it. Examples under the table. |
| FC.05 | `SOUR.RELATED` + `KIND` (🔶 the name is a proposal)<br><br>A link to a related source: it "refers to" it or "belongs with" it; beside `PARTOF` (above it) and `MADEFROM` (made from it) | P.12 | `SOUR`, a pointer to another `SOUR`, with a `KIND`; optional, {0:M} | pointer, with a short list of words | FR<br>GB | ✅ | ✅ link: show the act the index points at; show the map beside its file | ✅ | B | **Tien 2 Dec 20:12:** one pointer with a kind: "We can add values when needed." Values: `REFERSTO`, `BELONGSW`, `OTHER` with `PHRASE`. The pointer is for when the other source is in the file too; until then, for now, a `NOTE` with `KIND TODO` (GEDCOM 7.1) holds the reference exactly as found. Seen: FR.09, FR.10, FR.16, GB.05, GB.10, by call number or by description; no website gave a link to the related record. |
| FC.06 | `CITA.URL.`<br>`DATE.KIND`<br><br>The website's own version date of what it shows (for example FamilySearch's date of its index entry, to the second), beside the day the user looked | P.10 | a `KIND` on the `DATE` under `URL`; that `DATE` becomes {0:M} | a short list | US<br>🔍 | ✅ | ❓ maybe: a program could warn that the website's record has changed since | ✅ | B | **Tien 28 Nov 20:01:** a `KIND` on the `DATE` under `URL`. **Tien 2 Dec 14:52 and 19:45:** a `DATE` without `KIND` is the last day the user looked; at most one `DATE` without `KIND`, and at most one per `KIND`. Values: `UPDATED` (the website's own date of its record), `PUBLISHED` (the day it went online, when the site says so). |
| FC.07 | `SOUR.SPLAC`<br><br>The time a place name belongs to: a catalogue that names a place by today's district, a commune that no longer exists, a place that changed country | P.07 | the place step points to the new `SPLAC` | pointer to `SPLAC` | FR<br>DE<br>GB<br>🔍 | ✅ | ❓ maybe: to match the step with a place record of the right time | ✅ | B | **Tien 28 Nov 20:01:** solved by the new `SPLAC`: the `JURISDICTION` points to it, and the date of the source picks the `PERIOD`. **Needs the new `SPLAC`.** |
| FC.08 | `SOUR.NATURE.`<br>`MADEBY`<br>`CITA.`<br>`TRANSCRIPT.`<br>`MADEBY`<br><br>Made or read by a machine or an AI: a source made by a machine (an index or transcript read by a program), or a transcript the user made with an AI assistant | P.06; Tien 29 Nov | under `NATURE` (who made the source); under `TRANSCRIPT` in the citation (who made the user's transcript) | a short list: `PERSON`, `MACHINE`, `MIXED` (read by a machine, checked by people), `OTHER` with `PHRASE` | FR<br>GB | ✅ | ✅ warn the user to check what a machine read | ✅ | B | **Tien 29 Nov 17:34:** "ok with your advices": not a value of `NATURE` (the thing stays an index or a transcript), and what an AI did while reading belongs to the reading. **Tien 2 Dec 14:52:** "I like the MADEBY": one word, used in two places. Seen: census lines read by AI with misread names (FR.14), a newspaper read by machine (GB.01). |

**Two examples for FC.04** (Tien 2 Dec 19:45: "we need an example for that user without CALN but with a medi … And maybe an example for that FORMER").

A source without a call number, kept by a private person. GEDCOM 7 allows a `CALN` without a payload when it has a line under it, so the medium stands in the `MEDI` under an empty `CALN`. This replaces the line `MEDI` directly under `REPO` of 16 Nov (Tien 2 Dec 19:45: "I also think it should be (b)"):

```gedcom
0 @R5@ REPO
1 NAME Aunt Riet, her box of photographs
0 @S9@ SOUR
1 TITL Wedding photograph of Jan and Grietje, about 1925
1 REPO @R5@
2 CALN
3 MEDI PHOTO
```

A call number with two former numbers (GB.04, as Kew gives it: "Former reference in The National Archives: RG 4/4255; RG 4/4651"):

```gedcom
1 REPO @R1@
2 CALN RG 4/108
2 CALN RG 4/4255
3 CALLKIND FORMER
2 CALN RG 4/4651
3 CALLKIND FORMER
```

The first `CALN` has no `CALLKIND`: it is the current number, and only that one counts for "the same source".

---

## 3. `NATURE`: every kind of copy or remake the research found, and how it is written

The values of the design are `ORIGINAL`, `DUPLICATE`, `COPY`, `INDEX`, `TRANSCRIPT`, `TRANSLATION`, `SCAN` and `OTHER`. Four new values come from the research (Tien 2 Dec 19:45): `EXTRACT`, `REBUILT`, `DRAFT` and `NEGATIVE`. In the chapter they get a mark ¹ under the `NATURE` table: values added after the research. The three tests of part 1 are for fields, not for values: a draft or a negative exists in every archive, also where the research saw one only once.

| Kind found | Seen in | How it is written |
|---|---|---|
| A second copy of a register, kept by another office (Zweitschrift, Hauptregister and Nebenregister, the Dutch "dubbelen") | DE.03, DE.07, PL.01, FR.02, GB.16 | `DUPLICATE` |
| An index | DE.07, FR.01, FR.03, FR.04, FR.09, FR.14, FS.02, GB.25 | `INDEX` |
| A transcript | DE.10, GB.09, GB.11, GB.12, GB.26 | `TRANSCRIPT` |
| A scan, also a scan made from a microfilm | GB.03; FR.02 | `SCAN`, `MADEFROM` what was scanned |
| The original closed, a copy filed elsewhere | FR.07 | `COPY`, `MADEFROM` the original |
| A microfilm | FR.11, US.01, US.03; FR.02 | `COPY`, `MADEFROM` the paper, with `MEDI FILM` on the film's own call number. A microfilm is always a photograph of something that already existed, so no value of its own (Tien 2 Dec 19:45). |
| An extract: a copy of a part of a source | DE.06 (the online copy is an "Auszug", an extract up to 1945) | `EXTRACT` ¹ |
| A register rebuilt later from other papers | FR.11 (after the fire of 1871), FR.12 (rebuilt in 1927) | `REBUILT` ¹ |
| A draft | GB.28 | `DRAFT` ¹ |
| A photographic negative | GB.29 | `NEGATIVE` ¹ |
| Made or read by a machine or by artificial intelligence | FR.14, GB.01 | not a value: `MADEBY` (FC.08) |
| Two transcriptions of one entry, by two people | GB.12, GB.25 | two `TRANSCRIPT` nodes, each `MADEFROM` the same register; who made each one is still open (KQ.13 of the Kew file) |

¹ New value, added after the research.

W.58 of the change list (the same question) is answered by this table.
---

## 4. Sentences the spec must say, not fields

| What | From | Why |
|---|---|---|
| What the `DATE` under `URL` means | P.10 | A `DATE` without `KIND` is the last day the user looked; the website's own dates get a `KIND` (FC.06). At most one `DATE` without `KIND`, and at most one per `KIND`. W.57. |
| That the call number is kept exactly as found, even when it looks like a year or holds the whole path | P.11, P.13 | Otherwise programs "clean" it, and it no longer finds the paper. **Said in the post: rule N-SC.9.** |
| That a step's name may be of another time than the record (a district made in the 1970s for a book of 1810) | P.07 | So that nobody reads the place step as the place of the record. Ties with FC.07. |
| How a source without a call number is written | Tien 2 Dec 19:45 | A `CALN` without payload, with the `MEDI` under it (see the examples under FC.04). GEDCOM 7 allows it, but few programs expect it: if the spec does not say it, programs take the empty `CALN` for an error. |

---

## 5. A `NOTE` is enough (so far)

| What | Seen in | Why a `NOTE` |
|---|---|---|
| Records, persons and images that do not add up in a collection's counts | FS.09, FS.11, FS.14, FS.17 | A program only shows it (test 2 ❌). |
| Who attached a source to a shared tree, and when | FS.04 | Not part of the source; a story about the tree (test 3 ❌). |
| A paid notice laid out like a search result | US.04 | Only to warn a reader (test 2 ❌). |
| The archive's warning that its call number does not open the act | FR.09 | A sentence, not a value (test 3 ❌). |

---

## 6. Already fits: no field needed

The problems of class C in the overview: P.05 (the law of the time decides the kind of record: `NATURE`, `ISSUER`), P.08 (the archive's own level words: `PHRASE`), P.09 (who keeps and who owns: `REPO`, a second `REPO`, `URL`), P.11 (call numbers that are not what they seem: kept as text), P.13 (as found: `ORIGPATH`), P.14 (sources that correct each other: one citation each; weighing them belongs to other chapters). A date with words struck out (GB.28: "23 August (1 June deleted) 1843"): the `DATE` of GEDCOM 7 with its `PHRASE`, which keeps the words as written (Tien 2 Dec 20:12: "ok no kind a phrase").
