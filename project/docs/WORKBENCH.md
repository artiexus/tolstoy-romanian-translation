# Workbench

Registrul de predare. O sesiune nouă citește, în ordine:

1. `project/docs/TRANSLATION.md`
2. `project/metadata/DECISIONS.md`
3. `project/docs/WORKBENCH.md`
4. `project/translation_manifest.jsonl`

## Sursa

Depozit rusesc: `artiexus/tolstoy-russian-md` (doar pentru citire). Fiecare unitate fixează calea și SHA-256 a fișierului-sursă.

## Lucrări încheiate

### R001.01 — *Stăpân și slugă* (2026-10-07)

- Sursa: `corpus/works/v29_003_046_Hozjain_i_rabotnik.md` (vol. 29, pp. 3–46), SHA-256 `1e5299b6…0faf0d`.
- Fișier: `translations/works/v29_003_046_Stapan_si_sluga.md` (~17.400 de cuvinte).
- Însoțitor englez: `tolstoy-english-translation`, `translations/works/v29_003_046_Master_and_Man.md`.
- 44/44 marcaje de pagină în ordine; 409/409 paragrafe aliniate cu sursa și cu engleza.
- Înregistrare de acoperire: PASS. Șapte artefacte de transcriere nesubstanțiale, aceleași ca în proiectul englez, sunt în `project/qa/source_suspected/`.
- Tradusă, auditată și redactată de același model într-un singur context; se recomandă o lectură independentă (de preferat a unui vorbitor nativ de română care citește rusa) înainte de tipărire.

### R002.01 — *Evanghelia pe scurt* (2026-10-08)

- Sursa: `corpus/works/v24_801_938_Kratkoe_izlozhenie_Evangelija_Predislovie.md` (vol. 24, pp. 801–938, 1881/1883), SHA-256 `87ff4a14…abf203`.
- Fișier: `translations/works/v24_801_938_Evanghelia_pe_scurt.md` (~55.500 de cuvinte românești; sursa are ~47.500).
- Fără însoțitor englez: traducerea engleză a aceleiași unități se făcea în paralel, deci nu a existat aliniere de control (D0002).
- 138/138 marcaje de pagină în ordine (133 în interiorul paragrafelor); 1627/1627 paragrafe și titluri aliniate cu sursa, scheletul de rânduri identic.
- Înregistrare de acoperire: PASS. Treizeci și două de constatări în `project/qa/source_suspected/`: greșeli de tipar citite corect, trimiteri biblice greșite păstrate, citatul francez din prefață și o lectură posibil greșită («вражды», In 6:35) de verificat pe ediția tipărită.
- Decizii noi: D0005 (titlul), D0006 (termenii-cheie: înțelegere, spirit, ispită/ispitire, fiul omului, voia tatălui), D0007 (textele evanghelice după Tolstoi, nu după o Biblie românească), D0008 (anacronismele și realiile), D0009 (greșelile de tipar).
- Tradusă, auditată și redactată de același model într-un singur context; se recomandă o lectură independentă (de preferat a unui vorbitor nativ de română care citește rusa) și compararea cu traducerea engleză, când va fi gata.

### R004.01 — *Doi bătrîni* (2026-10-25)

- Sursa: `corpus/works/v25_082_099_Dva_starika.md` (vol. 25, pp. 82–99, 1885), SHA-256 `ab0e08d0…5d3b2a`.
- Fișier: `translations/works/v25_082_099_Doi_batrani.md`; însoțitor englez: `translations/works/v25_082_099_Two_Old_Men.md`.
- Metodă: textul românesc al site-ului (two-old-men/romanian.html) a fost aliniat cu cele 151 de paragrafe rusești, folosit ca ciornă și verificat și corectat paragraf cu paragraf după rusă; apoi un audit într-o sesiune nouă și validarea mecanică. 18/18 marcaje de pagină; acoperire PASS.
- Ortografie cu î, ca pe site (D0010). Textul revizuit a fost scris înapoi pe pagina site-ului.
- Se recomandă o lectură independentă a unui vorbitor nativ de română care citește rusa.

### R004.02 — *Cuponul fals* (2026-10-26)

- Sursa: `corpus/works/v36_005_053_Falshivyj_kupon.md` (vol. 36, pp. 5–53, 1880/1904), SHA-256 `bd85c3ff…ec4835`.
- Fișier: `translations/works/v36_005_053_Cuponul_fals.md`; însoțitor englez: `translations/works/v36_005_053_The_Forged_Coupon.md`.
- Metodă: textul românesc al site-ului (forged-coupon/romanian.html) a fost aliniat cu cele 565 de paragrafe rusești, folosit ca ciornă și verificat și corectat capitol cu capitol după rusă; apoi un audit în sesiuni noi și validarea mecanică. 49/49 marcaje de pagină; notele [^1]–[^4] traduse; acoperire PASS.
- Textul site-ului fusese stricat de o conversie automată la perfectul compus («nu a putut a dormit», «de a luptat») și era prescurtat pe alocuri; toate locurile au fost refăcute după rusă.
- Decizie nouă: D0011 (купон = «cupon», titlul «Cuponul fals»). Ortografie cu î, ca pe site (D0010).
- Se recomandă o lectură independentă a unui vorbitor nativ de română care citește rusa.

## Starea corpusului

- Fișiere traduse și revizuite: **4**.

## URMĂTOAREA ACȚIUNE

1. Lectură independentă a *Stăpân și slugă* și a *Evangheliei pe scurt*; pentru aceasta din urmă, aliniere de control cu traducerea engleză după ce va fi publicată și verificarea pe vol. 24 tipărit a lecturilor din `project/qa/source_suspected/`.
2. Următoarele unități se aleg în funcție de ce se publică pe christisinourhearts.com; paginile românești existente ale site-ului (de ex. *Doi bătrâni*, *Ilyas*) pot fi aduse în depozit ca unități noi, fiecare cu propria înregistrare de acoperire.
