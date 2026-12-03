# FRANCE-EXAMPLES: real French source references, as found, with their edge cases

**Version:** 1.0.10007  
**Created:** 2026-11-24 18:44 MET, Chat 50  
**Updated:** 2026-12-02 20:15 MET, Chat 50  
**Author:** Tineke (Mother10) | Assisted by👽: Claude AI (Chat 50)  
**Status:** original working file, published as it was made on 24 and 25 Nov 2026, with our comments and mistakes left in. Added later, and marked so: the checks of 25 Nov (✔️ checked, each with its source; the links added on 27 Nov) and the starting points in the table of links.  
**Purpose:** like KEW-EXAMPLES for England and Wales: real references from French archives, copied as found, one record per kind of source, to find the edge cases of the source chain (`LEVEL`, `PARTOF`, `NATURE`, `ORIGPATH`).

---

## Version History

- **v1.0.10007** (2026-12-02 20:15, Brother 50) - FR.16, notes 3 and 10: "for now" before the `NOTE` with `KIND TODO` (Tien 2 Dec 19:45: change the remark "into something like: 'for now we will xxx'. That way we leave it open"). Nothing else changed.
- **v1.0.10006** (2026-12-01 10:16, Brother 50) - The example IDs renumbered (Tien 30 Nov 18:24 to 18:58: "I thought we decided that we would use the real country codes for the examples"; 18:44: Matricula AT, the Polish archive PL, FamilySearch its own code). Every example now has the code of the country of the website where it was found and a number (row 26 of SOURCE-EXAMPLES, now for all research files): GB, DE, AT, PL, FR, US, and FS for FamilySearch. Done once by script (`conv_ids2.py`) from the checked table ID-MAP (build 10001); 107 IDs changed, 0 ranges rewritten. The version history above this line keeps the old IDs, because it records what was done at the time. Old → new in this file: F.01 → FR.01, F.02 → FR.02, F.03 → FR.03, F.04 → FR.04, F.05 → FR.05, F.06 → FR.06, F.07 → FR.07, F.08 → FR.08, F.09 → FR.09, F.10 → FR.10, F.11 → FR.11, F.12 → FR.12, F.13 → FR.13, F.14 → FR.14, F.15 → FR.15, F.16 → FR.16. Nothing else changed.
- **v1.0.10005** (2026-11-27 10:35, Brother 50) - For showing (Tien 27 Nov 10:33): status line; names rule after 1925 (no name in this file changed by it); the checks of 25 Nov got their links (for the classe, the Grand Mémorial page I used on 25 Nov was not kept, so another source is given); the table of links got a column "Starts from" at the right end. Nothing else changed.
- **v1.0.10004** (2026-11-25 18:44, Brother 50) - Brother 50 checked his own "to check" points on the web (before Tien reviews part 3). F.01 edge 6 (classe = the year a man turned 20) confirmed. F.06 edge 1: Petite-Synthe joined Dunkerque on 1 January 1972 (Geneawiki; the English Wikipedia says 1971), and in 1980 a large part of it went to Grande-Synthe: a new edge, one old commune now in two. F.16 edge 8: the printer's number fits a form printed in 1921; not proven. Each check is marked ✔️ with its source.
- **v1.0.10003** (2026-11-24 19:07, Brother 50) - F.16: the scanned card itself, from Tien's screenshot of 19:06 (file "george-alfred-fernand.png"), with my reading of the handwriting and four new edge cases (the card says Verdun where both indexes say Douaumont; a second matricule number that no index gives; a printer's number that looks like a reference; printed words struck out). New part 4: every link on these pages that leads to more about the same record, followed or not yet (Tien, 19:06: "it might be worthwhile if you add the link, so maybe when we need it later we can then follow it").
- **v1.0.10002** (2026-11-24 19:02, Brother 50) - Tien's links of 19:00 (pages on the archives' own websites, which she opened while I worked) read and added: F.01 (the Hautes-Alpes give the date 1872, the producer, and the number of scans), F.02 (a second Beaucaire page: the scans are made from a microfilm, and from 1863 the registers are filed by kind), F.13 (the Marne's own page and its list of communes). The Charente-Maritime and Dunkerque links open only a search page and a home page. **Times corrected:** the "Read" times of build 10001 (18:50 to 19:42) were not taken from the clock but written by me, and were wrong; all sixteen records were read between 18:44 and 18:56. The same mistake was in my two chat messages ("19:21", "19:47").
- **v1.0.10001** (2026-11-24 18:44 to 18:56, Brother 50) - Started; 16 records, F.01 to F.16. FranceArchives answered with errors 502 and 503 at about 18:55, so the work stopped there. Tien, 24 Nov 18:43: "Lets start with 1 country, you choose which one. Lets see if we can come up with more and with edge cases ok? … Like with kew we can do 1 doc per country". Brother 50 chose France. Read in the built-in browser pane.

---

## 1. How this file works

- Each record has an ID: **FR.nn**, the code of the country of the website where it was found, and a number (Tien 30 Nov 18:44). Until 1 Dec the records were F.01 to F.16, with the same numbers. "As found" is the page text exactly as the browser returned it (a read of the page by script), pasted unchanged: nothing changed, nothing cut, except the list of "Thèmes" (subject keywords), which is left out and marked "[Thèmes left out]". Where I shorten in my own notes, I say so.
- FranceArchives (francearchives.gouv.fr) is the national portal of the French archives: it gathers the inventories of the Archives nationales and of the departmental and municipal archives. Each record page has a breadcrumb, a block of fields (Date, Cote, Inventaire d'archives, Lieux, Type de document), the archive that keeps it ("Où consulter le document"), a link to the record on the archive's own website, and a "Contexte de la notice": the path from the archive down to the record. That context is the chain.
- "Cote" is the French call number. Departmental archives follow a national filing plan of series letters (E, J, R, Q …) with sub-series (1 R, 3 E …).
- Names of persons: [name] for anyone born after 1925 (rule of 22 Nov, the year changed from 1920 on 26 Nov; no name in this file changed by it). The [name]s that stand here are people of today who made a database or a description, and they stay out.
- **Edge cases** are marked ⚠️ and are my reading, for Tien to check.

---

## 2. The records

### FR.01 A military register (registre matricule), class of 1872: a volume, its index and its register, kept in another department

**How it was found:** FranceArchives, search "registre matricule 1872" (49,142 results).  
**Page 1 (the register):** https://francearchives.gouv.fr/fr/facomponent/728d1c0f204bd0371db272da0a0d1dcae683650b  
**Page 2 (the volume above it):** https://francearchives.gouv.fr/fr/facomponent/4f2d6a9ceec2937a1e9f480d17569687370d86eb  
**On the archive's own website:** https://www.archives05.fr/archive/resultats/general/n:19?RECH_libre=1+R+919%2F2&type=general  
**Read:** 24 Nov 2026, between 18:44 and 18:56.

As found, page 1:

```
Accueil Archives des Hautes-Alpes Inventaire - 1 R 1-1256  Registre matricule, classe 1872 (Basses-...
Registre matricule, classe 1872 (Basses-Alpes), volume 1

Date : 1816 - 1940
Cote : 1 R 919/2
Inventaire d'archives : Répertoire numérique de la sous-série 1R - Écoles militaires, recrutement, mobilisation
Lieux : Alpes-de-Haute-Provence (Provence-Alpes-Côte d'Azur, France; département)
[Thèmes left out]
Type de document : registre matricule
Où consulter le document : Archives départementales des Hautes-Alpes

Contexte de la notice :
Service d’archives : Archives départementales des Hautes-Alpes
Répertoire numérique de la sous-série 1R - Écoles militaires, recrutement, mobilisation
Recrutement
Listes départementales puis registres matricules
Registre matricule, classe 1872 (Basses-Alpes), volume 1.
Registre matricule, classe 1872 (Basses-Alpes), volume 1
```

As found, page 2 (cote 1 R 919, the same Date and Lieux):

```
Contexte de la notice :
Service d’archives : Archives départementales des Hautes-Alpes
Répertoire numérique de la sous-série 1R - Écoles militaires, recrutement, mobilisation
Recrutement
Listes départementales puis registres matricules
Registre matricule, classe 1872 (Basses-Alpes), volume 1.
Table alphabétique du volume 1 (Basses-Alpes), classe 1872
Registre matricule, classe 1872 (Basses-Alpes), volume 1
```

As found on the archive's own website, https://archives.hautes-alpes.fr/archive/resultats/general/n:19?RECH_libre=1+R+919&type=general (link from Tien, 19:00; the link on FranceArchives, archives05.fr, now leads here; the site showed an automatic "are you a bot" check that passed by itself), the first three of 33 answers:

```
1 R 919 - Registre matricule, classe 1872 (Basses-Alpes), volume 1.
Dates : 1872
Producteur : Hautes-Alpes. Préfecture
Contexte : Recrutement > Listes départementales puis registres matricules

1 R 919/1 - Table alphabétique du volume 1 (Basses-Alpes), classe 1872
3 vues
Dates : 1872
Producteur : Hautes-Alpes. Préfecture
Contexte : Recrutement > Listes départementales puis registres matricules

1 R 919/2 - Registre matricule, classe 1872 (Basses-Alpes), volume 1
100 vues
Dates : 1872
Producteur : Hautes-Alpes. Préfecture
Contexte : Recrutement > Listes départementales puis registres matricules
```

(The other 30 answers were issues of a newspaper, *Les Alpes démocratiques*, found by the same words: the search is on free text.)

**The chain, as I read it:** `REPO` Archives départementales des Hautes-Alpes › `COLLECTION` Répertoire numérique de la sous-série 1R (cote range 1 R 1-1256) › `SERIES` Recrutement › `SERIES` Listes départementales puis registres matricules › `VOLUME` 1 R 919, Registre matricule, classe 1872 (Basses-Alpes), volume 1 › two parts: `SECTION` Table alphabétique (the index of the volume) and `SECTION` 1 R 919/2, the register itself.

⚠️ **Edge cases:**
1. **Kept by another department.** The register is of the Basses-Alpes, but the Hautes-Alpes keep it (recruitment was organised by military region, not by department). The `REPO` is not in the place the source is about.
2. **A place that was renamed.** "Basses-Alpes" in the title; the index of places says "Alpes-de-Haute-Provence", its name since 1970. Two names for one `JURISDICTION`, from two times.
3. **The same title twice.** The volume (1 R 919, "volume 1.") and its part (1 R 919/2, "volume 1") have the same title; only the full stop and the "/2" differ. A program that matches steps on the title alone would merge them.
4. **An index inside the volume.** The volume holds its own alphabetical table as a part of its own (`SECTION` with `NATURE INDEX`?), beside the register.
5. **A date that is not the record's.** Both pages give "1816 - 1940", the dates of the whole inventory, not 1872 (the class) or the years the register was kept. The year of the class is only in the title.
6. **"Classe 1872"** is not the year of writing but the birth year group (men born in 1852, called up at 20). ✔️ Checked 25 Nov: the classe is the year in which a man turned 20 (Geneawiki, "Registres des matricules militaires": https://fr.geneawiki.com/wiki/Registres_des_matricules_militaires); the Grand Mémorial lists men born in 1872 under classe 1892 (that page was not kept; added 27 Nov instead: the Archives of Ille-et-Vilaine give the same rule, a man born in 1871 belongs to the classe 1891: https://archives.ille-et-vilaine.fr/sites/archives/files/2025-05/Registres%20matricules%20militaires_0.pdf). A `TIMESPAN` step named by a year that means something else.
7. **The archive's own site corrects the portal.** It gives "Dates : 1872" where FranceArchives gives "1816 - 1940" (edge case 5), names the producer ("Hautes-Alpes. Préfecture"), gives the index its own call number (1 R 919/1, not shown on FranceArchives), and counts the scans ("3 vues", "100 vues"). Two `ORIGPATH`s for one register, and they disagree.
8. **A website that changed its address.** FranceArchives links to archives05.fr; the archive is now at archives.hautes-alpes.fr.

### FR.02 Civil registration of Beaucaire (Gard), the year 1850: a volume named only by its year, and the duplicate copy

**How it was found:** FranceArchives, search `"collection du greffe" naissances mariages décès 1850`.  
**Page (FranceArchives):** https://francearchives.gouv.fr/fr/facomponent/edcb12b30e4526ca88756ebbbdecf1a42ac92508  
**On the archive's own website:** https://earchives.gard.fr/document/FRAD030_RPEC_BEAUCAIRE#de-149 (the whole inventory of Beaucaire as one page; the site showed an automatic "are you a bot" check, which passed by itself after a few seconds; I did nothing on it)  
**Read:** 24 Nov 2026, between 18:44 and 18:56.

As found on FranceArchives:

```
Accueil Archives du Gard Inventaire  1850
1850

Date : 1850 - 1850
Contenu : Présentation du contenu
Naissances, publications de mariage, mariages et décès.
Cote : 5 E 1880
Inventaire d'archives : Actes paroissiaux et d'état civil de Beaucaire (1546-1952)
Informations sur le producteur : Collection du greffe
Localisation physique : Aux Archives départementales du Gard
Personnes ou Institutions : Collection du greffe
Lieux : Beaucaire (Gard, France)
[Thèmes left out]
Type de document : acte
baptême ou naissance
mariage
publication de mariage
sépulture ou décès

Contexte de la notice :
Service d’archives : Archives départementales du Gard
Actes paroissiaux et d'état civil de Beaucaire (1546-1952)
État civil
Actes
1843-1852
1850
```

As found on the archive's own website (the lines of the tree around it):

```
État civil • 1792-1952
Tables décennales • 1792-1952
…
1843-1852
1843 - 5 E 1873
…
1849 - 5 E 1879
1850 - 5 E 1880
1851
Naissances, publications de mariage et mariages (1851), décès (jusqu'au 29 septembre 1851) - 5 E 1881
Décès (à partir du 29 septembre 1851) - 5 E 1881
```

(The "…" are mine: lines of the same kind left out.)

**The chain, as I read it:** `REPO` Archives départementales du Gard › `COLLECTION` Actes paroissiaux et d'état civil de Beaucaire (1546-1952) › `SERIES` État civil › `SERIES` Actes › `TIMESPAN` 1843-1852 › `VOLUME` 5 E 1880, "1850". `NATURE DUPLICATE`: "Collection du greffe".

⚠️ **Edge cases:**
1. **A volume whose title is only its year.** "1850" is the whole title. Under it a `TIMESPAN` step "1843-1852" groups ten volumes; that grouping is the ten years of the decennial tables, not a box or a register.
2. **The duplicate copy is a producer, not a step.** On FranceArchives "Collection du greffe" (the copy kept by the court registry, the French "dubbelen") stands only under "Informations sur le producteur". In the archive's own tree, for the parish registers, it is a step: "Collection communale • 1546-1792" and "Collection du greffe • 1591-1792" stand side by side as two branches. The same fact is a `NATURE DUPLICATE` in one website and a step in the other.
3. **Two descriptions, one cote.** 1851 is described in two parts, cut on 29 September 1851, both with cote 5 E 1881: one volume, two entries. The same in the parish registers: "1721-1724 (jusqu'au 5 juillet) - GG 19" and "1724 (à partir du 5 juillet)-1725 - GG 19". Same `REPO`, same call number, so by our rule the same source; the two descriptions are two `SECTION`s of it, or two citations.
4. **Two cote systems in one inventory.** The parish registers keep the old municipal cotes (GG 1, GG 2 …), the civil registration the departmental ones (5 E …), the decennial tables their own (TD …).
5. **FranceArchives and the archive show the path differently.** FranceArchives: "État civil › Actes › 1843-1852 › 1850". The archive: the same, but with the dates behind each step ("État civil • 1792-1952") and the cote behind the year ("1850 - 5 E 1880"). Two `ORIGPATH`s for one register.
6. **The scan is made from a microfilm.** Tien found a second page of the same inventory, https://earchives.gard.fr/archives/show/FRAD030_RPEC_BEAUCAIRE_de-168 (19:00), read between 19:01 and 19:02:

```
Actes paroissiaux et d'état civil de Beaucaire (1546-1952) État civil Actes 1863-1920 Naissances
1863-1867 Situer dans l'inventaire Ajout à votre panier
Item suivant
Description
Fichiers liés
Cotes extrêmes 5 E 1893
Dates extrêmes
1863-1867
Localisation physique
Aux Archives départementales du Gard
Provenance
Collection du greffe
Statut juridique
Archives publiques
Support de substitution
5 Mi 38 188. La numérisation a été effectuée à partir du microfilm.
Descripteurs
Domaine de recherche : généalogie • état civil
Etat civil : actes : acte • baptême ou naissance
Sujet : état civil
Lieu : Beaucaire (Gard, France)
```

   "Support de substitution: 5 Mi 38 188. La numérisation a été effectuée à partir du microfilm": the user sees a scan of a film of the paper. Three sources in a row (`MADEFROM` twice), each with its own call number (5 E 1893 for the paper, 5 Mi 38 188 for the film, none for the scan).
7. **The filing changes in the middle of a series.** Up to 1862 there is one volume per year with all kinds of acts ("1850"); from 1863 the path is "Actes 1863-1920 › Naissances › 1863-1867": first the kind, then five years. The same `SERIES`, two shapes of chain below it.

### FR.03 The decennial tables of Beaucaire: an index per ten years, with a date in the Republican calendar

**Page:** the same inventory, https://earchives.gard.fr/document/FRAD030_RPEC_BEAUCAIRE  
**Read:** 24 Nov 2026, between 18:44 and 18:56.

As found:

```
État civil • 1792-1952
Tables décennales • 1792-1952
1792-an XI - TD 4
1803-1812 - TD 8
1813-1822 - TD 13
1823-1832 - TD 18
1833-1842 - TD 23
1843-1852 - TD 28
1853-1862 - TD 33
1863-1872 - TD 38
1873-1882 - TD 44
1903-1912 - TD 327
1913-1922 - TD 173
1923-1932 - TD 175
```

**The chain, as I read it:** `REPO` Archives départementales du Gard › `COLLECTION` Actes paroissiaux et d'état civil de Beaucaire › `SERIES` État civil › `SERIES` Tables décennales, `NATURE INDEX` › `VOLUME` TD 28, "1843-1852", made from the volumes 5 E 1873 to 5 E 1882 (`MADEFROM`, but to ten sources at once).

⚠️ **Edge cases:**
1. **"an XI"** is a year of the French Republican calendar (1802-1803). GEDCOM 7 has that calendar (`FRENCH_R`) for dates, but here it stands in a title, in a mixed form: "1792-an XI".
2. **One index made from ten volumes.** `MADEFROM` points at one source; a decennial table is made from ten yearly volumes. Either ten `MADEFROM` lines, or one to their `TIMESPAN` step "1843-1852" of FR.02, which has the same years.
3. **A gap and an odd number.** 1883-1902 is not in the list, and TD 327 stands between TD 44 and TD 173: cote order is not time order. A program must not sort on the cote (that is what `SORTGRP` is for).

### FR.04 A notary at La Tremblade, the minutes of the year XI: the office named after a later notary, his own index, Republican years

**How it was found:** FranceArchives, search "minutes notaire 1820 répertoire".  
**Page of the notary:** https://francearchives.gouv.fr/fr/facomponent/b0740c640f83f7cabe7214b975bb1543068e0e22  
**Page "Minutes":** https://francearchives.gouv.fr/fr/facomponent/14bcba4b20e16249403bf1bd74c9f749c1700f52  
**Page "An XI":** https://francearchives.gouv.fr/fr/facomponent/1492d5284528b87b1fbabd374366ee67075a50f5  
**On the archive's own website:** only a link to https://archives.charente-maritime.fr/inventaires (no link to the record itself). Tien's link of 19:00, https://archives.charente-maritime.fr/archive/resultats/simple/n:19?type=simple, is the site's search page; the record still has to be found there.  
**Read:** 24 Nov 2026, between 18:44 and 18:56.

As found, the notary:

```
Accueil Archives de la Charente-Maritime Inventaire - 3 E 72 1-423  Bomard, notaire à La Tremblade (minutes ...
Bomard, notaire à La Tremblade (minutes et répertoire années an VI-1820)

Date : 1797 - 1820
Cote : 3 E 72/367-383, 385-390
Inventaire d'archives : 3 E 72 Étude versante LabordeNotaire à La Tremblade
Personnes : Bomard
Lieux : La Tremblade (Charente-Maritime, France)
Type de document : Document d'archives

Contexte de la notice :
Service d’archives : Archives départementales de la Charente-Maritime
3 E 72 Étude versante LabordeNotaire à La Tremblade
Bomard, notaire à La Tremblade (minutes et répertoire années an VI-1820)
Minutes
Répertoire
```

As found, "Minutes" (the same Date, Personnes, Lieux):

```
Cote : 3 E 72/367-383, 385-389

Contexte de la notice :
Service d’archives : Archives départementales de la Charente-Maritime
3 E 72 Étude versante LabordeNotaire à La Tremblade
Bomard, notaire à La Tremblade (minutes et répertoire années an VI-1820)
Minutes
An VI
An VII
An VIII
An IX
An X
An XI
An XII
An XIII
An XIV- 1806
Année 1807
...
Afficher le contexte avec tous les 23 composants
```

As found, "An XI":

```
Accueil Archives de la Charente-Maritime Inventaire - 3 E 72 1-423  An XI
An XI

Date : 1802 - 1803
Cote : 3 E 72/372
Inventaire d'archives : 3 E 72 Étude versante LabordeNotaire à La Tremblade

Contexte de la notice :
Service d’archives : Archives départementales de la Charente-Maritime
3 E 72 Étude versante LabordeNotaire à La Tremblade
Bomard, notaire à La Tremblade (minutes et répertoire années an VI-1820)
Minutes
An XI
```

**The chain, as I read it:** `REPO` Archives départementales de la Charente-Maritime › `COLLECTION` 3 E 72, Étude versante Laborde, notaire à La Tremblade › `ISSUER` Bomard, notaire à La Tremblade › `SERIES` Minutes › `VOLUME` 3 E 72/372, "An XI". Beside Minutes, the `SERIES` Répertoire (3 E 72/390), `NATURE INDEX`.

⚠️ **Edge cases:**
1. **The office is named after another notary.** A notary's office (*étude*) passes from notary to successor, and the archive names the whole collection after the one who handed it in ("étude versante Laborde"). The `COLLECTION` carries one person's name, the `ISSUER` below it another.
2. **The notary's own index.** The répertoire is a list of acts the notary had to keep himself: an index (`NATURE INDEX`) made by the same `ISSUER` as the minutes, beside them, not above or below.
3. **Republican years as titles.** "An VI" to "An XIII", then "An XIV- 1806" (a volume that crosses from the Republican to the Gregorian calendar), then "Année 1807". The "Date" field converts them ("1802 - 1803"); the title does not.
4. **A call number that is a list.** "3 E 72/367-383, 385-390": seventeen and six volumes, with 384 missing, as one description. The "Minutes" step has "385-389", the notary step "385-390": 390 is the répertoire.
5. **A typing slip as found.** "LabordeNotaire" (no space). `ORIGPATH` keeps it as found; the `TITL` of the step may correct it.
6. **No link to the record on the archive's own site**, only to its list of inventories. The `URL` of the citation can only be FranceArchives.

### FR.05 Notaries of the Allier: the title in the call-number field, and a date that cannot be right

**How it was found:** the same search as FR.04.  
**Page:** https://francearchives.gouv.fr/fr/facomponent/4ab81242772d23d0ad333dcf97218f897f889b4d  
**On the archive's own website:** only a link to https://archives.allier.fr/etat-des-fonds  
**Read:** 24 Nov 2026, between 18:44 and 18:56.

As found:

```
Accueil Archives de l'Allier Inventaire  1659 - 1689
1659 - 1689

Date : 1659 - 1689
Cote : Minutes de BERTIN, notaire à Moulins. 1659-1689.
Inventaire d'archives : Dépôt de la Chambre des notaires de l'Allier (1949)

Contexte de la notice :
Service d’archives : Archives départementales de l'Allier
Dépôt de la Chambre des notaires de l'Allier (1949)
1509 - 1810
1659 - 1689
Minutes de Bertin, notaire à Moulins. 1659-1675.
Minutes de Bertin, notaire à Moulins. 1676-1862.
Minutes de Bertin, notaire à Moulins. 1683-1689.
```

**The chain, as I read it:** `REPO` Archives départementales de l'Allier › `COLLECTION` Dépôt de la Chambre des notaires de l'Allier (1949) › `TIMESPAN` 1509 - 1810 › `ISSUER` 1659 - 1689, Minutes de BERTIN, notaire à Moulins › `VOLUME`s 1659-1675, 1676-…, 1683-1689. No real call number anywhere.

⚠️ **Edge cases:**
1. **Title and call number swapped.** The step's title is its period ("1659 - 1689"); the field "Cote" holds the title ("Minutes de BERTIN, notaire à Moulins. 1659-1689."). The reference has no call number at all. Our rule "same `REPO` + same call number = same source" has nothing to work with.
2. **An impossible date as found.** "1676-1862" stands between 1659-1675 and 1683-1689, inside a step of 1659-1689: almost certainly a slip for 1676-1682. `ORIGPATH` keeps the slip; the user's `TITL` or a `NOTE` may correct it, but the program must not.
3. **A collection named after a deposit and a year.** "Dépôt de la Chambre des notaires de l'Allier (1949)": who handed it in and when, not who made it.
4. **A `TIMESPAN` above the `ISSUER`.** "1509 - 1810" groups all notaries of those years, so the period stands above the person who made the records: a floating level in a place where the Dutch and English examples never had one.
5. **The name in two spellings.** "BERTIN" in the field, "Bertin" in the steps below.

### FR.06 A census bundle of Petite-Synthe in the archives of Dunkerque: five census years in one call number

**How it was found:** FranceArchives, search "recensement de la population 1876 listes nominatives".  
**Page:** https://francearchives.gouv.fr/fr/facomponent/90c6da0f290528bcb8223abd59a8bf3cc43be769  
**On the archive's own website:** only a link to its home page, http://www.archives-dunkerque.fr/ (Tien found the same, https://archives-dunkerque.fr/, 19:00)  
**Read:** 24 Nov 2026, between 18:44 and 18:56.

As found:

```
Accueil Archives de Dunkerque Inventaire - 3S1-729  Recensement de la population.- Listes no...
Recensement de la population.- Listes nominatives des habitants : 1872, 1876, 1881, 1886, 1891.

Date : 1872 - 1891
Cote : 3 S 103
Inventaire d'archives : 3S - Petite-Synthe
Conditions d'accès : Communicabilité
Communicable

Contexte de la notice :
Service d’archives : Commune de Dunkerque - Archives de Dunkerque - Centre de la Mémoire Urbaine d'Agglomération
3S - Petite-Synthe
Recensement de la population.- Listes nominatives des habitants : 1872, 1876, 1881, 1886, 1891.
```

**The chain, as I read it:** `REPO` Archives de Dunkerque › `COLLECTION` 3S - Petite-Synthe (the archives of a former commune) › `VOLUME` 3 S 103, five census lists. The user who cites 1876 needs a step that the archive does not have: a `SECTION` "1876" made by the user, or the year in the citation's `PAGE`.

⚠️ **Edge cases:**
1. **A former commune as a collection.** Petite-Synthe is now a part of Dunkerque. ✔️ Checked 25 Nov: Dunkerque absorbed Petite-Synthe on 1 January 1972 (Geneawiki, "59183 - Dunkerque": https://fr.geneawiki.com/wiki/59183_-_Dunkerque ; the English Wikipedia says 1971: https://en.wikipedia.org/wiki/Petite-Synthe). In 1980 a large part of Petite-Synthe was moved again, from Dunkerque to Grande-Synthe (same Wikipedia page): the records of one old commune now concern places in two present ones. Its own archives are a collection inside the archives of the town that absorbed it. The `JURISDICTION` of the records (Petite-Synthe) is not the `JURISDICTION` of the `REPO` (Dunkerque), and the index of places on FranceArchives gives no place at all.
2. **Five census years, one call number.** 1872, 1876, 1881, 1886 and 1891 are five sources by content but one by call number. Same `REPO` + same call number = same source still holds: a census year is a part of the bundle.
3. **A long name for the repository.** "Commune de Dunkerque - Archives de Dunkerque - Centre de la Mémoire Urbaine d'Agglomération": the owner, the archive and the building in one line.
4. **Very short path.** Only two steps between the archive and the bundle: no series, no sub-series.

### FR.07 The census of Pencran (Finistère): communal archives deposited with the department, the original closed, the copy filed elsewhere

**How it was found:** the same search as FR.06.  
**Page:** https://francearchives.gouv.fr/fr/facomponent/310fafbcf162711440e4c2da269ba4ef84cf459e  
**On the archive's own website:** https://recherche.archives.finistere.fr/ark:/72506/648203.1473276 (an ARK: a persistent identifier)  
**Read:** 24 Nov 2026, between 18:44 and 18:56.

As found:

```
Accueil Archives du Finistère Inventaire - 562 E DEPOT 1-30 ; 1144 E DEPOT 1-7  Mouvement de la population (1888). Recen...
Mouvement de la population (1888). Recensement quinquennal de la population : listes nominatives (1876-1901).

Date : 1876 - 1901
Cote : 562 E-dépôt 4
Inventaire d'archives : Archives communales de Pencran
Informations sur le producteur : Producteur non identifié
Informations sur l'acquisition : date inconnue	numéro via fictive_0290 Producteur non identifié
Conditions d'accès : 2024
Original non com. 2020
Consulter la copie numérique 6 M du cadre de classement des Archives départementales
document numérisé
Description physique : Importance matérielle : 0.052
Institutions : Producteur non identifié
Lieux : Pencran (Finistère)
[Thèmes left out]
Type de document : Document d'archives
liste nominative

Contexte de la notice :
Service d’archives : Archives départementales du Finistère
Archives communales de Pencran
Série F - Population. Economie Sociale. Statistique
1 F - Population
Mouvement de la population (1888). Recensement quinquennal de la population : listes nominatives (1876-1901).
```

**The chain, as I read it:** `REPO` Archives départementales du Finistère › `COLLECTION` Archives communales de Pencran (562 E-dépôt) › `SERIES` Série F › `SERIES` 1 F - Population › `VOLUME` 562 E-dépôt 4, two things in one: a statistic of 1888 and the census lists of 1876 to 1901.

⚠️ **Edge cases:**
1. **"E-dépôt": someone else's archives.** The commune still owns these records; it has only deposited them with the department. The `REPO` is the department; the owner is the commune. GEDCOM has no line for an owner who is not the repository.
2. **The original is closed; the user sees a copy that is filed elsewhere.** "Original non com." (not available) and "Consulter la copie numérique 6 M du cadre de classement": the scan the user reads is filed in series 6 M of the department (the department's own census copies), not under 562 E-dépôt 4. One record, two places, two call numbers: the user's source is the copy (`NATURE` copy or `DUPLICATE`, `MADEFROM` the original), and its chain is a different one.
3. **Two call-number systems in one breadcrumb.** "562 E DEPOT 1-30 ; 1144 E DEPOT 1-7": the inventory covers two deposits, and the cote itself is written "562 E-dépôt 4". Three spellings of the same thing (E DEPOT, E-dépôt, the plain series letter E).
4. **Rubbish in the reference.** "numéro via fictive_0290 Producteur non identifié", "Conditions d'accès : 2024", "Importance matérielle : 0.052" (metres of shelf). As found, it is all part of the page; a program that builds steps from the page text (with or without AI) must skip it.
5. **Two kinds of record in one title.** "Mouvement de la population (1888)" is a statistic; the "listes nominatives (1876-1901)" are the census. One volume, two `SECTION`s by content.

### FR.08 An inventory after death of 1810 in the Minutier central (Archives nationales): one act, described three times

**How it was found:** FranceArchives, search "Minutier central étude inventaire après décès 1810".  
**Page:** https://francearchives.gouv.fr/fr/facomponent/94b413ba82cf17858ce353f2e41480d035c72438  
**On the archive's own website:** http://www.siv.archives-nationales.culture.gouv.fr/siv/UD/FRAN_IR_043142/c1p73pil8eyr--1o7lo0eahrjpy  
**Read:** 24 Nov 2026, between 18:44 and 18:56. (The persons died before 1920, so their names stay.)

As found:

```
Accueil Archives nationales Inventaire - MC/ET/CIII/146 - MC/ET/CIII/230  Inventaire après décès de Jeanne Françoi...
Inventaire après décès de Jeanne Françoise Lelièvre. 1810, 11 décembre - 1810, 12 décembre

Consulter le document numérisé
Date : 1810 - 1810
Contenu :
Informations complémentaires :
Informations concernant le classement:
Le niveau inférieur de description, quand il existe, correspond aux minutes d'actes. Toutes les minutes ne sont pas forcément décrites une à une. Les descriptions de ces minutes sont plus ou moins détaillées.
Cote : MC/ET/CIII/209
Inventaire d'archives : Minutes et répertoires du notaire Cyr BARON, 18 mai 1805 - 28 février 1816 (étude CIII)
Description physique : Importance matérielle : registre
Lieux : Issy-les-Moulineaux (Hauts-de-Seine)

Contexte de la notice :
Service d’archives : Archives nationales
Minutes et répertoires du notaire Cyr BARON, 18 mai 1805 - 28 février 1816 (étude CIII)
Minutes de Cyr BARON
Inventaire après décès de Jeanne Françoise Lelièvre. 1810, 11 décembre - 1810, 12 décembre
Inventaire après décès de Jeanne Françoise Lenormand, épouse de Pierre Louis Lelièvre.
Inventaire après décès de Jeanne Françoise Lenormand, décédée le 1er novembre 1810 à Issy, Grande-rue, à la requête de Pierre Louis Lelièvre, boucher, son époux.
```

**The chain, as I read it:** `REPO` Archives nationales (Minutier central des notaires de Paris) › `COLLECTION` Minutes et répertoires du notaire Cyr BARON (étude CIII) › `SERIES` Minutes de Cyr BARON › `VOLUME` MC/ET/CIII/209 › the act, in the citation (`ENTRY`, the dates 11-12 December 1810).

⚠️ **Edge cases:**
1. **One act, three descriptions, three names for one woman.** Under her husband's name (Lelièvre), then her own (Lenormand, "épouse de"), then the full summary. Three steps below the volume that are all the same act: description levels, not parts. Only one of them is a step; the other two are `NOTE`s, or the citation's `PAGE`.
2. **The collection is one notary, with his dates.** "18 mai 1805 - 28 février 1816" are the dates of his time in office, not of the records alone; a `TIMESPAN` inside the title of an `ISSUER` step.
3. **Roman numerals as part of the call number.** "étude CIII" is office 103 of Paris; "MC/ET/CIII/209" means Minutier central / étude / CIII / article 209.
4. **A place with its old and its new name.** "Issy" in the act, "Issy-les-Moulineaux (Hauts-de-Seine)" in the index of places; the department did not exist in 1810 (it was the Seine).
5. **"Not every act is described."** The archive says so itself: a user may cite an act that has no step of its own in the catalogue, and must make it.

### FR.09 An index entry that points at another notary: a cross-reference, and a call number that does not open the act

**How it was found:** the same search as FR.08.  
**Page:** https://francearchives.gouv.fr/fr/facomponent/f276bb876eb0afcf0f0c771d5250d4c0b007b70f  
**On the archive's own website:** http://www.siv.archives-nationales.culture.gouv.fr/siv/IR/FRAN_IR_041850 (the whole inventory, not the entry)  
**Read:** 24 Nov 2026, between 18:44 and 18:56.

As found:

```
Accueil Archives nationales Inventaire - MC/ET/XXX/839 - MC/ET/XXX/1178, MC/RE/XXX/21 - MC/RE/XXX/33  Inventaire après décès { Cf. Me Esnée, é...
Inventaire après décès { Cf. Me Esnée, étude LXXXV}: Delsaux, François-Joseph.

Date : 1845 - 1845
Contenu :
Mention dans le répertoire du notaire coté :
MC/RE/XXX/23
Informations concernant le classement et la cotation du document :
Attention : la cote de répertoire (de type 'MC/RE') ne permet pas de consulter la minute de l'acte. ll convient de rechercher la cote de la minute (de type 'MC/ET') au niveau des articles (registre ou liasse) de minutes du notaire.
L'accès aux images numérisées des pages du répertoire se fait au niveau de description supérieur (' Répertoire du notaire '), rubrique ' Consulter les archives numérisées associées'.
Origine de l'information :
Base Miriad 2 des inventaires après décès, 1801-1850, par [name], avec le concours de [name] et du personnel du Minutier central, 1995-2012 (base de données migrée : voir contexte dans le Plan d’orientation général - Notaires de Paris, guides thématiques du Minutier).
Date de révision : 2011
Date de création de la notice : 2004
Inventaire d'archives : Minutes et répertoires du notaire Auguste JOZON, 18 septembre 1843 - 12 février 1885 (étude XXX)
Personnes : Delsaux, François-Joseph
Type de document : inventaire après décès

Contexte de la notice :
Service d’archives : Archives nationales
Minutes et répertoires du notaire Auguste JOZON, 18 septembre 1843 - 12 février 1885 (étude XXX)
Répertoire(s) de Auguste JOZON
Répertoire. 1843, 12 décembre - 1848, 31 août
Inventaire après décès { Cf. Me Esnée, étude LXXXV}: Delsaux, François-Joseph.
```

(The two compilers of the database are people of our time, so their names are [name].)

**The chain, as I read it:** `REPO` Archives nationales › `COLLECTION` notary Auguste JOZON (étude XXX) › `SERIES` Répertoire(s) › `VOLUME` MC/RE/XXX/23, Répertoire 1843-1848 (`NATURE INDEX`) › the entry. The act itself is a different source: in the minutes of **another** notary (Me Esnée, étude LXXXV), whose call number this page does not give.

⚠️ **Edge cases:**
1. **The index is in one office, the act in another.** The répertoire of notary JOZON lists an act that "Cf." (see) notary Esnée, office LXXXV, holds. `MADEFROM` from the index points across to another collection, and to a volume that is not named.
2. **The archive warns that this call number is not the act.** "la cote de répertoire … ne permet pas de consulter la minute de l'acte": the user who cites MC/RE/XXX/23 cites the index, not the inventory itself. The right citation is two sources: the index (found) and the act (still to find: a `TODO`).
3. **A database between the user and the record.** "Base Miriad 2 … 1995-2012": the description was made by a research project and migrated in. Like Demogen (NL.26) and the Suriname compiler (NL.21), a third layer of making.
4. **Two call-number ranges in the breadcrumb.** "MC/ET/XXX/839 - MC/ET/XXX/1178, MC/RE/XXX/21 - MC/RE/XXX/33": minutes (ET) and répertoires (RE) are numbered apart, in one inventory.
5. **Curly brackets as found.** "{ Cf. Me Esnée, étude LXXXV}" is a note written inside the title.

### FR.10 Naturalisation (Archives nationales): the person is found in a list of decrees, his file is in another series, and the box is shared across years

**How it was found:** FranceArchives, search "dossier de naturalisation BB/11 1850". The "1850" matched a box number, not a year: a lesson in itself.  
**Page 1 (decree of 1888):** https://francearchives.gouv.fr/fr/facomponent/bb825583221380736cc7830744061b74450a4542  
**Page 2 (decree of 1885):** https://francearchives.gouv.fr/fr/facomponent/ee389fa9511841a150493e6631ef56404b47a881  
**On the archive's own website:** http://www.siv.archives-nationales.culture.gouv.fr/siv/UD/FRAN_IR_056723/id_1888_10_689 and http://www.siv.archives-nationales.culture.gouv.fr/siv/UD/FRAN_IR_055489/c28qz2cv1sft--voerh8e1o93t  
**Read:** 24 Nov 2026, between 18:44 and 18:56. (Both men were born in the 1850s and 1860s.)

As found, page 1:

```
Accueil Archives nationales Inventaire - BB/34/394-BB/34/395  VORMS, Joseph
VORMS, Joseph ...

Titre : VORMS, Joseph
Date : 1888 - 1888
Contenu :
Naissance : 29 janvier 1854, Puttelange, Moselle, France.
Profession : journalier.
Lieu de résidence : Paris, Seine, France.
Cote : BB/11/1850
Inventaire d'archives : Décrets de naturalisation de l’année 1888
Personnes : VORMS, Joseph

Contexte de la notice :
Service d’archives : Archives nationales
Décrets de naturalisation de l’année 1888
Décret de naturalisations du 24 octobre 1888
VORMS, Joseph ...
```

As found, page 2:

```
Accueil Archives nationales Inventaire - BB/34/389  Meyer, Jacques
Meyer, Jacques ...

Consulter le document numérisé
Titre : Meyer, Jacques
Date : 1885 - 1885
Contenu :
Naissance : 1 février 1862 (Blotzheim, Haut-Rhin, France)
Lieu de résidence : Haute-Marne
Cote : BB/11/1850
Inventaire d'archives : Décrets de naturalisation de l’année 1885
Personnes : Meyer, Jacques
[Thèmes left out]

Contexte de la notice :
Service d’archives : Archives nationales
Décrets de naturalisation de l’année 1885
Décret d'admissions à domicile du 30 août 1885.
Meyer, Jacques ...
```

**Two chains, as I read them:**
- The decree: `REPO` Archives nationales › `COLLECTION` Décrets de naturalisation de l'année 1888 (registers BB/34/394-395) › `SECTION` Décret de naturalisations du 24 octobre 1888 › the person, as `ENTRY`.
- The file: `REPO` Archives nationales › `SERIES` BB/11 (the naturalisation files) › `CONTAINER` BB/11/1850 › the file of the person. That chain is not shown at all; only its call number is.

⚠️ **Edge cases:**
1. **The catalogue is built on one source, the call number belongs to another.** The breadcrumb names the decree registers (BB/34/394-395); the "Cote" is the file box (BB/11/1850). The user who cites "BB/11/1850" with the path of the page mixes two chains.
2. **One box, two decree years.** Meyer (decree of 1885) and Vorms (decree of 1888) both have BB/11/1850. The box is a `CONTAINER` with the files of many persons, filed by file number and not by year. "Same `REPO` + same call number = same source" here means the same box, not the same document.
3. **Not every decree is a naturalisation.** Meyer's is an "admission à domicile" (permission to live in France, a step before naturalisation), inside a collection called "Décrets de naturalisation". The `SERIES` title says more than its content.
4. **Places that changed country.** Puttelange (Moselle) and Blotzheim (Haut-Rhin) were French when the men were born and German from 1871 to 1918, which is why they had to ask. The index writes "France" for both. A `JURISDICTION` that is true for one date and false for another.
5. **The title ends in "...".** "VORMS, Joseph ..." as found: the catalogue cuts its own title.
6. **A number that looks like a year.** "1850" in BB/11/1850 is a box number. A program (or AI) that reads years out of a reference would be misled.

### FR.11 Paris before 1860: civil registration rebuilt after the fire of 1871, cited by its microfilm

**How it was found:** FranceArchives, search "état civil reconstitué Paris fichiers".  
**Page "État civil reconstitué":** https://francearchives.gouv.fr/fr/facomponent/f485439db062911ea46f94aa9e1a9b629fbf4675  
**Page "Actes de mariage antérieurs à 1860.":** https://francearchives.gouv.fr/fr/facomponent/3c01ef74ab116c95b4a7f1ac7870e80b5f4fa794  
**On the archive's own website:** only its home page, https://archives.paris.fr/  
**Read:** 24 Nov 2026, between 18:44 and 18:56.

As found, "État civil reconstitué":

```
Accueil Archives de Paris Inventaire  État civil reconstitué (antérieur à 1860...
État civil reconstitué (antérieur à 1860)

Inventaire d'archives : Cadre de classement des Archives de Paris

Contexte de la notice :
Service d’archives : Archives de Paris
Cadre de classement des Archives de Paris
Administration communale
État civil
État civil reconstitué (antérieur à 1860)
Fichier alphabétique des actes de naissance, mariage et décès antérieurs à 1860
Actes de naissance antérieurs à 1860.
Actes de mariage antérieurs à 1860.
Actes de décès antérieurs à 1860.
2e reconstitution de l'état civil. Fichier alphabétique des actes de naissance, mariage et décès.
2e reconstitution de l'état civil. Actes de naissance, de mariage et de décès.
Registres paroissiaux et registres d'état civil ayant échappé à l'incendie de 1871.
Faires parts de naissance.
Faires parts de mariage.
Faires parts de décès.
...
Afficher le contexte avec tous les 19 composants
```

As found, "Actes de mariage antérieurs à 1860.":

```
Accueil Archives de Paris Inventaire  Actes de mariage antérieurs à 1860.
Actes de mariage antérieurs à 1860.

Cote : 5Mi1 2000 - 2340
Inventaire d'archives : Cadre de classement des Archives de Paris

Contexte de la notice :
Service d’archives : Archives de Paris
Cadre de classement des Archives de Paris
Administration communale
État civil
État civil reconstitué (antérieur à 1860)
Actes de mariage antérieurs à 1860.
```

**The chain, as I read it:** `REPO` Archives de Paris › `COLLECTION` Cadre de classement (the whole archive) › `SERIES` Administration communale › `SERIES` État civil › `SERIES` État civil reconstitué (antérieur à 1860) › `SERIES` Actes de mariage antérieurs à 1860, microfilms 5Mi1 2000 - 2340.

⚠️ **Edge cases:**
1. **A rebuilt source.** The registers of Paris and their duplicates burned in May 1871. What exists for before 1860 was rebuilt afterwards from church records, notaries' papers and what families brought in, twice ("2e reconstitution"). The record is made long after the event and from other sources: `NATURE` copy or reconstruction, `MADEFROM` many and mostly unknown sources. GEDCOM has no word for "rebuilt".
2. **The call number is of the microfilm.** "5Mi1 2000 - 2340": "Mi" means microfilm. The user reads a film, not the paper; the paper has its own call numbers, which this page does not give. Two sources for one content (`NATURE MICROFILM` made from the paper), and only the film can be cited.
3. **No date, no place index.** The page gives no "Date" at all; "antérieur à 1860" (before 1860) is the only time, and it is open at the start.
4. **Survivors filed beside the rebuilt.** "Registres … ayant échappé à l'incendie de 1871": the few originals that survived are a sibling step of the rebuilt ones. The same act can exist twice: in a surviving register and in the rebuilt file.
5. **Family announcements as a source.** "Faires parts" (birth, marriage and death announcements, as found with the extra "s") are filed in the same step as civil registration: printed cards that families handed in to help rebuild it.
6. **The top step is the whole archive.** "Cadre de classement des Archives de Paris" (the archive's filing plan) is the `COLLECTION`, so the collection is everything the repository has.

### FR.12 Château-Thierry: civil registration of 1856-1857, rebuilt in 1927

**How it was found:** the same search as FR.11.  
**Page:** https://francearchives.gouv.fr/fr/facomponent/71f123ed149c46ef623549140dddba7467fc3bd3  
**On the archive's own website:** https://archives.aisne.fr/ead/oaiark:/63271/vta2bb722b8c8e48827  
**Read:** 24 Nov 2026, between 18:44 and 18:56.

As found:

```
Accueil Archives de l'Aisne Inventaire - E-dépôt 534 BB1 à 3R6  État civil reconstitué (en 1927).
État civil reconstitué (en 1927).

Date : 1856 - 1857
Cote : E-dépôt 534 E8
Inventaire d'archives : Commune de Château-Thierry
Description : Mise en forme : Classement définitif
Description physique : Importance matérielle : 0.03

Contexte de la notice :
Service d’archives : Archives départementales de l'Aisne
Commune de Château-Thierry
Archives modernes et contemporaines.
État civil.
État civil reconstitué (en 1927).
```

**The chain, as I read it:** `REPO` Archives départementales de l'Aisne › `COLLECTION` Commune de Château-Thierry (E-dépôt 534) › `SERIES` Archives modernes et contemporaines › `SERIES` État civil › `VOLUME` E-dépôt 534 E8.

⚠️ **Edge cases:**
1. **Two dates: of the content and of the making.** "Date : 1856 - 1857" is what the volume covers; "(en 1927)" in the title is when it was made, seventy years later (the town was destroyed in the war of 1914-1918). The source record's `DATE` (the period it covers) and the date the source was made are two different dates, and GEDCOM has a line for only one.
2. **The title says what it is, not what it holds.** "État civil reconstitué (en 1927)." does not say births, marriages or deaths.
3. **An old municipal series inside a deposit.** "E8" is series E of the old municipal filing plan, inside the deposit "E-dépôt 534" (the breadcrumb runs "BB1 à 3R6": old and new series letters in one inventory).

### FR.13 A land-tax register (matrice cadastrale) of Soulanges (Marne): one running number for every commune of the department

**How it was found:** FranceArchives, search "matrice cadastrale des propriétés bâties folios".  
**Page:** https://francearchives.gouv.fr/fr/facomponent/cbb99bcf3367bf9324b0004fed32c30c33d6c0a0  
**On the archive's own website:** https://archives.marne.fr/ark:/86869/bjh3lng158wk  
**Read:** 24 Nov 2026, between 18:44 and 18:56.

As found:

```
Accueil Archives de la Marne Inventaire - E DEPOT 1-27844  Matrice cadastrale des propriétés bâties...
Matrice cadastrale des propriétés bâties (folios 1-488 ).

Date : 1911 - 1911
Contenu : Soulanges
Cote : E dépôt 14546
Inventaire d'archives : Archives communales déposées (E dépôt)
Lieux : Soulanges (Marne, France)
[Thèmes left out]
Type de document : Document d'archives

Contexte de la notice :
Service d’archives : Archives départementales de la Marne
Archives communales déposées (E dépôt)
Soulanges
Administrations financières
Cadastre
Matrice cadastrale des propriétés bâties (folios 1-488 ).
```

Beside it, from the same search (the search list only, not opened), the same kind of register in other departments:

```
Matrice cadastrale des propriétés bâties, folios 2405-3004
Cote EDEP156/1G25
Période 1913 - 1962
Fonds E-dépôt 156 - Commune de Montlouis-sur-Loire (Indre-et-Loire) - Archives déposées (1615-1968)

Matrice cadastrale des propriétés bâties : folios 1-524.
Cote E dépôt 5234
Période 1829 - 1913
Fonds Archives de la commune d'Arbot
```

As found on the archive's own website, https://archives.marne.fr/ark:/86869/bjh3lng158wk (also linked by Tien at 19:00), read between 19:01 and 19:02. The page starts with the list of all communes of the deposit (several hundred names, left out here) and then:

```
Déplier tous les niveaux
Archives communales déposées (E dépôt)
Soulanges
Administrations financières
Cadastre
Matrice cadastrale des propriétés bâties (folios 1-488 ).
Cote/Cotes extrêmes
E dépôt 14546
Date
1911
Présentation du contenu
Soulanges
Mots clés lieux
Soulanges (Marne, France)
```

**The chain, as I read it:** `REPO` Archives départementales de la Marne › `COLLECTION` Archives communales déposées (E dépôt), all communes together › `JURISDICTION` Soulanges › `SERIES` Administrations financières › `SERIES` Cadastre › `VOLUME` E dépôt 14546, folios 1-488. The user's citation: a folio (the account of one owner), as `PAGE`.

⚠️ **Edge cases:**
1. **The call number does not hold the commune.** In the Marne, "E dépôt" is one running number (1 to 27844) through the deposits of every commune; Soulanges is only a step in the path. In the Indre-et-Loire the commune has its own number in the cote ("EDEP156/1G25"); in the Haute-Marne it has its own collection. Three departments, three ways to file the same thing.
2. **A place as a step between collection and series.** "Soulanges" stands between the collection and its series, with no call number of its own: a `JURISDICTION` step in the middle of the chain.
3. **Folio is not page.** In a matrice a "folio" is the account of one owner and may run over several pages, and an owner may be carried over to a later folio or a later volume. The register is split into volumes by folio numbers (1-488, 489-522 …), so the folio number says which volume.
4. **One date, a long use.** "1911 - 1911" is when the register was opened; such registers were kept up for decades (Montlouis: "1913 - 1962", Arbot: "1829 - 1913").
5. **A space as found.** "(folios 1-488 )".
6. **Communes that no longer exist.** The list of communes on the Marne's page has both "Allemanche-Launay" and "Allemanche-Launay-et-Soyer", "Coizard", "Joches" and "Coizard-Joches", and "Hurlus", a village destroyed in the war of 1914-1918 and never rebuilt. A `JURISDICTION` step may name a place that has merged or vanished.

### FR.14 The census of 1901 at Soulanges in the "Base de noms": one line of a census, read by a machine

**How it was found:** FranceArchives, "Base de noms" › "Recensements de population", place "Soulanges" (4,469 results). The same village as FR.13, on purpose.  
**Page:** https://francearchives.gouv.fr/fr/basedenoms/0335b2fd8e54629cf9fef359cdb31e9ee2f44f36  
**Read:** 24 Nov 2026, between 18:44 and 18:56. (Everyone in this household of 1901 was born before 1901.)

As found:

```
Accueil Recherche dans la base de noms Archives de la Marne  Bevillers, Eugène
Bevillers, Eugène
Âge : 20
Genre : homme
Lien avec le chef de ménage : enfant
Profession (source) : manoeuvrier agricole
Profession (index) : manœuvre agriculteur
Employeur : divers
Date et commune du recensement : 1901 ; Soulanges (Marne, France)
Type de document : Recensement de la population
Nationalité : française
Cote : 122 M 310
Page et position de la ligne dans le recensement : 3-2 ; 30
Voir les autres membres du ménage
Devillers, Clotilde, enfant
Devillers, Marie, enfant
Regnard, Angèle, petite fille
Devillers, Eugénie, enfant
Devillers, Alphonsine, enfant
Martin, Clémentine, chef
Devillers, Henri, enfant
Devillers, Jeanne, enfant
Résauté, Honorine, chef
Ces données résultent d’une transcription automatique par des outils d’intelligence artificielle dans le cadre du projet SocFace. Elles peuvent par conséquent contenir des erreurs.
Où consulter le document : Archives départementales de la Marne
Consulter le document numérisé
```

The same search list also had "Devillers, Eugène", census of 1906, and "Désauté, Louise", census of 1896.

**The chain, as I read it:** `REPO` Archives départementales de la Marne › `SERIES` 122 M (the department's copies of the census lists) › `VOLUME` 122 M 310 › the census of Soulanges 1901. Then the index: SocFace (`NATURE INDEX`, made by machine) `MADEFROM` the scan. The citation: page "3-2", line 30 (`PAGE`).

⚠️ **Edge cases:**
1. **An index made by a machine.** The site says it itself: an automatic transcription by artificial intelligence (handwriting recognition), "may contain errors". Our `NATURE` list has `INDEX` and `TRANSCRIPT`, but nothing says who or what made it. Here it matters: the same son is "Bevillers" in his own entry, while eight members of his household are "Devillers"; there are two persons marked "chef" (head), and "Résauté, Honorine" is probably the "Désauté" of the 1896 list. A machine misread a capital D.
2. **Two values for one field.** "Profession (source)" is what the census says; "Profession (index)" is a standard word for it. As found and as standardised, side by side: the same idea as `ORIGPATH` and the steps, but for a fact, not a reference.
3. **A citation in two numbers.** "3-2 ; 30": page 3-2 (a sheet and its side?) and line 30. The site's own form of `PAGE`.
4. **The same census in another series than FR.07.** The Marne files its census copies under "122 M", the Finistère under "6 M"; the communal originals are in the E-dépôt (FR.07, FR.13). The same census year of one village may exist twice, in two collections of the same `REPO`.
5. **A household as a group of entries.** "Voir les autres membres du ménage": the site links the persons of one household, but each is a page of its own. The source is the household on one page of the list; the site's unit is the person.

### FR.15 A military register entry in the "Base de noms": a number that names nothing without its class and office

**How it was found:** FranceArchives, "Base de noms" › "Matricules militaires", name "Devillers" (to find the son of FR.14; this is another man).  
**Page:** https://francearchives.gouv.fr/fr/basedenoms/08876d51b5e80b4feee7e13cde2bc163226d10ed  
**Read:** 24 Nov 2026, between 18:44 and 18:56. (Born 1896.)

As found:

```
Accueil Recherche dans la base de noms Archives de la Marne  DEVILLERS, Eugène
DEVILLERS, Eugène
Naissance : 1896 ; COURCY (Marne, France)
Genre : homme
Résidence : EPERNAY (Marne, France)
Type de document : Matricule militaire
Numéro de matricule : 1936
Où consulter le document : Archives départementales de la Marne
Consulter le document numérisé
```

**The chain, as I read it:** only `REPO` Archives départementales de la Marne › the person. Everything between is missing on this page: the series (R), the class (1916, men born in 1896), the recruitment office, the volume.

⚠️ **Edge cases:**
1. **A reference without a path.** The page gives a repository and a number, nothing else: no call number, no class, no office, no volume. The scan behind "Consulter le document numérisé" is the only way to find the rest. Here `ORIGPATH` is almost empty, and the chain must be built from the image, not from the words.
2. **A number that looks like a year, again.** "Numéro de matricule : 1936" is his number in the register (numbers start again for every class and every office), not a year. The same trap as BB/11/1850 in FR.10.
3. **A different index from FR.01.** FR.01 is the same kind of register in the catalogue (by volume); this is the person index (by man). The same register, reached from the top and from the bottom, with no words in common.

### FR.16 A soldier "Mort pour la France", 1916: the record of the Ministry of the Armed Forces, with no call number at all

**How it was found:** the same search as FR.15. FranceArchives gives the entry and links to the ministry's website.  
**Page (FranceArchives):** https://francearchives.gouv.fr/fr/basedenoms/205edffe1b5d4b044fbd3e32ae813bbdcb0c318f  
**Page (the ministry):** https://www.memoiredeshommes.defense.gouv.fr/fr/ark:/40699/m005239e44339e2e, which opens https://www.memoiredeshommes.defense.gouv.fr/conflits-et-operations-2/premiere-guerre-mondiale/morts-pour-la-france-de-la-premiere-guerre-mondiale/faire-une-recherche?detail=4607788  
**Read:** 24 Nov 2026, between 18:44 and 18:56. (Born 1892, died 1916.) The older address of the ministry's website (memoiredeshommes.sga.defense.gouv.fr) did not load: its certificate is not trusted.

As found on FranceArchives:

```
Accueil Recherche dans la base de noms Archives du ministère des Armées  DEVILLERS, Georges Alfred Fernand
DEVILLERS, Georges Alfred Fernand
Naissance : 08/09/1892 ; Barly (Somme, France)
Classe et lieu du recrutement : 1912
Décès : 08/03/1916 ; Douaumont (Meuse, France)
Genre : non renseigné
Type de document : Mort pour la France 14-18
Où consulter le document : Ministère des Armées - Direction de la mémoire, de la culture et des archives (DMCA)
Consulter le document numérisé
```

As found on the ministry's website:

```
Accueil Conflits et opérations Première Guerre mondiale Morts pour la France de la Première Guerre mondiale Faire une recherche DEVILLERS Georges Alfred Fernand
BASE DES MORTS POUR LA FRANCE DE LA PREMIÈRE GUERRE MONDIALE
DEVILLERS Georges Alfred Fernand
Mort pour la France le/en 8/3/1916 à Douaumont ( 55 - Meuse, France)
Né(e) le/en 8/9/1892 à Barly (80 - Somme, France)
Décédé(e) à l'âge de 23 ans, 6 mois et 0 jours
Grade  maréchal des logis
Unité 12e régiment d'artillerie (12e RA)
Classe  1912
Bureau de recrutement  Abbeville (80)
Matricule au recrutement  241
Mention  Mort pour la France
Lieu de transcription du décès Barly (80 - Somme, France)
Identifiant (ark)
```

**The chain, as I read it:** `REPO` Ministère des Armées, DMCA › `COLLECTION` Base des morts pour la France de la Première Guerre mondiale (the database is the collection; the cards behind it are not named) › the card of the man. The `URL` is the ARK.

⚠️ **Edge cases:**
1. **No call number anywhere.** Neither site names the series or the box of the card. The ARK (ark:/40699/m005239e44339e2e) is the only stable name; the address it opens ("?detail=4607788") is the database's own number. "Same `REPO` + same call number" cannot work; same `REPO` + same ARK could.
2. **The ARK is empty on its own page.** "Identifiant (ark)" is printed with nothing after it; the ARK is only in the link that led here.
3. **The card points at three other sources.** "Classe 1912, Bureau de recrutement Abbeville, Matricule au recrutement 241" is the reference to his military register (like FR.15, but complete); "Lieu de transcription du décès Barly" says where his death was copied into the civil registration. One source with three pointers: for now, `NOTE`s with `KIND TODO` (GEDCOM 7.1), as decided for the Kew examples; FIELD-CANDIDATES FC.05 proposes a pointer with a kind, for when the other source is in the file.
4. **Two websites, two forms of one date.** "08/03/1916" on FranceArchives, "8/3/1916" on the ministry's site; "Genre : non renseigné" (gender not given) on one, a rank and a unit on the other. Two indexes of one card, with different fields.
5. **A website that moved.** The old address does not work; the ARK leads to the new one. For `URL` lines this is the case for ARKs.

**The card itself**, from Tien's screenshot of the scan (19:06). The printed words are as printed; the handwriting is my reading, and where I am not sure I say so. Struck-out printed words are shown ~~like this~~.

```
PARTIE À REMPLIR PAR LE CORPS:
Nom            Devillers
Prénoms        Georges Alfred Fernand
Grade          Maréchal des Logis
Corps          12e R. artillerie 8e Bie
N° Matricule.  6902 au Corps. — Cl. 1912
               241 au Recrutement Abbeville
Mort pour la France le  8 mars 1916
à              Verdun (Meuse)
Genre de mort  Tué à l'ennemi
Né le          8 septembre 1892
à              Barly          Département  Somme
Arrt municipal (pr Paris et Lyon), à défaut rue et N°.   [empty]
Cette partie n'est pas à remplir par le Corps.
~~Jugement rendu le~~
~~par le Tribunal~~ de
acte ou ~~jugement~~ transcrit le  23 Mai 1916
à              Barly (Somme)
N° du registre d'état civil   [empty]
534-708-1921. [26434.]
```

(Unsure readings: "8e Bie" (8e batterie, I think), "6902" (the first figure could be a 5 or a 6).)

6. **The card and its indexes disagree on the place of death.** The card says "Verdun (Meuse)"; both FranceArchives and the ministry's own page say "Douaumont". Douaumont lies just north of Verdun: the index was made more precise (or changed) after the card was written. The user who cites the index has a place the source does not give.
7. **A number that no index gives.** "6902 au Corps" is his number in his regiment, a second matricule beside "241 au Recrutement". Neither website shows it; only the image has it. A pointer to a third register (the regiment's), found only on the scan.
8. **A printer's number that looks like a reference.** "534-708-1921. [26434.]" at the foot of the card is the print order of the blank form (I think), not a call number and not a date of 1921. A program, or an AI, that reads references from the image would take it for one. ✔️ Checked 25 Nov: the file of the "Morts pour la France" cards was set up by the Ministry of Pensions from 1921 on (https://books.openedition.org/pur/48986), so "1921" is most likely the year the blank form was printed: a date after all, but of the form, not of the soldier. This fits; it is not proven.
9. **Printed words struck out.** "Jugement rendu le", "par le Tribunal", "jugement": the clerk struck out what did not apply (his death was an act, not a court judgement). As found, they are still on the card.
10. **The transcription points to a fourth source.** "transcrit le 23 Mai 1916 à Barly (Somme)": the death was copied into the civil registration of Barly; the number of that register is left empty. That act is a source of its own, still to find (for now: a `NOTE` with `KIND TODO`).

---

## 3. The edge cases in one list (for Tien, 25 Nov)

| Kind | What happens | Where |
|---|---|---|
| The repository | Kept by another department than the one it is about | FR.01 |
| | Deposited: the commune owns it, the department keeps it ("E-dépôt") | FR.07, FR.12, FR.13 |
| | A former commune's archives inside the town that absorbed it | FR.06 |
| | A database as the whole collection; no call number at all | FR.16 |
| The call number | Missing; the title stands in the call-number field | FR.05 |
| | Is a list of volumes with a gap ("367-383, 385-390") | FR.04 |
| | One call number for two descriptions, cut on a date | FR.02 |
| | One box shared by files of different years | FR.10 |
| | Belongs to another source than the path shown (decree list vs file box) | FR.10 |
| | Is of the microfilm, not of the paper | FR.11 |
| | Does not hold the commune: one running number for all communes | FR.13 |
| | Looks like a year but is a number (BB/11/1850, matricule 1936) | FR.10, FR.15 |
| | The archive warns that this call number does not open the act | FR.09 |
| Titles and steps | Parent and child with the same title | FR.01 |
| | A step whose whole title is a year, or a Republican year ("An XI") | FR.02, FR.04 |
| | One act described three times, under three names | FR.08 |
| | A `TIMESPAN` above an `ISSUER`; a place step in the middle of the chain | FR.05, FR.13 |
| | A collection named after who handed it in, not who made it | FR.04, FR.05 |
| | Several census years in one bundle; two kinds of record in one title | FR.06, FR.07 |
| Dates | The date of the inventory, not of the record | FR.01 |
| | The date of the content and the date of making differ (rebuilt in 1927) | FR.12 |
| | An impossible date as found ("1676-1862") | FR.05 |
| | Republican and Gregorian in one title ("1792-an XI", "An XIV- 1806") | FR.03, FR.04 |
| | No date at all ("antérieur à 1860") | FR.11 |
| Places | A department renamed (Basses-Alpes); a town renamed (Issy) | FR.01, FR.08 |
| | Places that changed country (Moselle, Haut-Rhin, 1871-1918) | FR.10 |
| `NATURE` and making | The duplicate copy is a producer on one site and a step on the other | FR.02 |
| | An index inside the volume; the notary's own index beside his acts | FR.01, FR.04 |
| | An index made from ten volumes | FR.03 |
| | An index entry pointing at an act in another collection | FR.09 |
| | The original closed, the copy filed in another series | FR.07 |
| | Rebuilt registers (after the fire of 1871, after the war) | FR.11, FR.12 |
| | An index made by artificial intelligence, with misread names | FR.14 |
| | A research database between user and record | FR.09 |
| The reference itself | Rubbish in the page text | FR.07 |
| | Typing slips and odd spacing as found | FR.04, FR.13 |
| | A path with almost nothing in it; the rest only on the scan | FR.15 |
| | Two websites give the same record in two forms | FR.02, FR.16 |
| | A website that moved; the ARK still works | FR.16 |

**Not reached:** the land-registration and tax offices (*enregistrement*, *hypothèques*), private archives (series J), pictures and postcards (series Fi), hospitals, and the Légion d'honneur files. FranceArchives stopped answering at about 18:55.

---

## 4. Links to more about the same record, followed or not yet

Tien, 24 Nov 19:06: "do you follow links if they say something about go to another site for more info for this person? Maybe you dont follow all of them, but I think it might be worthwhile if you add the link, so maybe when we need it later we can then follow it."

**Which links count** (my rule, for Tien to check): a link counts when it stands inside the record's own block and leads to the same record somewhere else: "Voir sur le site d'origine" (the archive's own page), "Consulter le document numérisé" (the scan), an ARK, or a pointer named in the record itself (another office, another register). Links outside that block (the site's menu, newsletter, social media, "share", news items, advertisements) do not count. When I cannot tell, the link gets a ❓.

🔶 27 Nov: the column "Starts from" added at the right end, so a reader has a page to begin at.

| Record | Link | Leads to | Followed? | Starts from (the page where the link stands) |
|---|---|---|---|---|
| FR.01 | https://www.archives05.fr/archive/resultats/general/n:19?RECH_libre=1+R+919%2F2&type=general | the archive's own page (old address) | ✅ via Tien's newer address, archives.hautes-alpes.fr, build 10002 | https://francearchives.gouv.fr/fr/facomponent/728d1c0f204bd0371db272da0a0d1dcae683650b |
| FR.01 | the scans ("3 vues", "100 vues") on archives.hautes-alpes.fr | the register itself | not yet | https://www.archives05.fr/archive/resultats/general/n:19?RECH_libre=1+R+919%2F2&type=general |
| FR.02 | https://earchives.gard.fr/document/FRAD030_RPEC_BEAUCAIRE#de-149 | the archive's own inventory | ✅ build 10001 | https://francearchives.gouv.fr/fr/facomponent/edcb12b30e4526ca88756ebbbdecf1a42ac92508 |
| FR.02 | https://earchives.gard.fr/archives/show/FRAD030_RPEC_BEAUCAIRE_de-168 | the archive's page of 1863-1867 (Tien) | ✅ build 10002 | https://francearchives.gouv.fr/fr/facomponent/edcb12b30e4526ca88756ebbbdecf1a42ac92508 |
| FR.04 | https://archives.charente-maritime.fr/inventaires | the archive's list of inventories (not the record) | not yet: the record must be searched there | https://francearchives.gouv.fr/fr/facomponent/b0740c640f83f7cabe7214b975bb1543068e0e22 |
| FR.05 | https://archives.allier.fr/etat-des-fonds | the archive's list of collections (not the record) | not yet | https://francearchives.gouv.fr/fr/facomponent/4ab81242772d23d0ad333dcf97218f897f889b4d |
| FR.06 | http://www.archives-dunkerque.fr/ | the archive's home page (not the record) | not yet | https://francearchives.gouv.fr/fr/facomponent/90c6da0f290528bcb8223abd59a8bf3cc43be769 |
| FR.07 | https://recherche.archives.finistere.fr/ark:/72506/648203.1473276 | the archive's own page (ARK) | not yet | https://francearchives.gouv.fr/fr/facomponent/310fafbcf162711440e4c2da269ba4ef84cf459e |
| FR.07 | the digital copy in series 6 M ("Consulter la copie numérique") | the scan, filed elsewhere | not yet | https://recherche.archives.finistere.fr/ark:/72506/648203.1473276 |
| FR.08 | http://www.siv.archives-nationales.culture.gouv.fr/siv/UD/FRAN_IR_043142/c1p73pil8eyr--1o7lo0eahrjpy | the Archives nationales' own page | not yet | https://francearchives.gouv.fr/fr/facomponent/94b413ba82cf17858ce353f2e41480d035c72438 |
| FR.08 | "Consulter le document numérisé" | the scan of the act | not yet | http://www.siv.archives-nationales.culture.gouv.fr/siv/UD/FRAN_IR_043142/c1p73pil8eyr--1o7lo0eahrjpy |
| FR.09 | http://www.siv.archives-nationales.culture.gouv.fr/siv/IR/FRAN_IR_041850 | the whole inventory of notary JOZON | not yet | https://francearchives.gouv.fr/fr/facomponent/f276bb876eb0afcf0f0c771d5250d4c0b007b70f |
| FR.09 | the minutes of Me Esnée, étude LXXXV | the act itself, in another collection | not yet: no link, only the pointer | https://francearchives.gouv.fr/fr/facomponent/f276bb876eb0afcf0f0c771d5250d4c0b007b70f |
| FR.10 | http://www.siv.archives-nationales.culture.gouv.fr/siv/UD/FRAN_IR_056723/id_1888_10_689 | the Archives nationales' own page (1888) | not yet | https://francearchives.gouv.fr/fr/facomponent/bb825583221380736cc7830744061b74450a4542 |
| FR.10 | http://www.siv.archives-nationales.culture.gouv.fr/siv/UD/FRAN_IR_055489/c28qz2cv1sft--voerh8e1o93t | the same (1885) | not yet | https://francearchives.gouv.fr/fr/facomponent/ee389fa9511841a150493e6631ef56404b47a881 |
| FR.11 | https://archives.paris.fr/ | the archive's home page (not the record) | not yet | https://francearchives.gouv.fr/fr/facomponent/f485439db062911ea46f94aa9e1a9b629fbf4675 |
| FR.12 | https://archives.aisne.fr/ead/oaiark:/63271/vta2bb722b8c8e48827 | the archive's own page (ARK) | not yet | https://francearchives.gouv.fr/fr/facomponent/71f123ed149c46ef623549140dddba7467fc3bd3 |
| FR.13 | https://archives.marne.fr/ark:/86869/bjh3lng158wk | the archive's own page (ARK) | ✅ build 10002 (Tien) | https://francearchives.gouv.fr/fr/facomponent/cbb99bcf3367bf9324b0004fed32c30c33d6c0a0 |
| FR.13 | https://archives.marne.fr/search/form/8a424970-6f86-42fb-9b5c-29f14e120f18 | a search form of the Marne (Tien) | not yet ❓ which search it is | https://francearchives.gouv.fr/fr/facomponent/cbb99bcf3367bf9324b0004fed32c30c33d6c0a0 |
| FR.14 | "Consulter le document numérisé" | the scan of the census page | not yet | https://francearchives.gouv.fr/fr/basedenoms/0335b2fd8e54629cf9fef359cdb31e9ee2f44f36 |
| FR.15 | "Consulter le document numérisé" | the scan of the military register | not yet | https://francearchives.gouv.fr/fr/basedenoms/08876d51b5e80b4feee7e13cde2bc163226d10ed |
| FR.16 | https://www.memoiredeshommes.defense.gouv.fr/fr/ark:/40699/m005239e44339e2e | the ministry's page | ✅ build 10001; the card: Tien's screenshot, build 10003 | https://francearchives.gouv.fr/fr/basedenoms/205edffe1b5d4b044fbd3e32ae813bbdcb0c318f |
| FR.16 | his military register: class 1912, office Abbeville, number 241 | the Somme's military registers | not yet: no link, only the pointer | https://www.memoiredeshommes.defense.gouv.fr/fr/ark:/40699/m005239e44339e2e (the card) |
| FR.16 | the transcription of his death, Barly, 23 May 1916 | the civil registration of Barly | not yet: no link, only the pointer | https://www.memoiredeshommes.defense.gouv.fr/fr/ark:/40699/m005239e44339e2e (the card) |
