# Colophon image candidates — running log

A **durable log of every public-domain image we find** while sourcing colophon / article art,
**whether or not we use it** (operator, Conv 071). The point: research is expensive, and a plate we
reject for one piece (wrong aesthetic, multi-animal, wrong species emphasis) is often the right single
colophon for a *future* piece. Minimum per entry: **source URL + at least one species name** (scientific
or common). A multi-animal plate needs only one of its species named to be findable later.

- This is the **finds log** (what exists, where). The **go/no-go criteria + where-to-search** live in
  `reference/COLOPHON.md`; the **per-promoted-image provenance** lives in
  `fgw-26/src/content/images/<id>/provenance.json`. No duplication — this log is the wide net.
- Append as found. `Status`: **used** · **candidate** (viable, unused) · **rejected** (viewed, set aside) ·
  **unverified** (license not yet confirmed on the source page — criterion 1 still gates use).
- 🔴 License is only *confirmed* when checked on the actual source page (COLOPHON criterion 1). A tag here
  records what we saw; an aggregator's claim is `unverified` until the Commons/BHL/IA page is checked.

---

## r/K "Herring or whale?" article (Conv 067 / 071) — the 4-animal row + alternates

### Herring (r extreme) — USED
- **Clupea harengus** (herring; top fig.) + **Clupea sprattus** (sprat; bottom fig.) — multi-animal plate.
- Bloch, *Ichthyologie; ou, Histoire naturelle … des poissons*, Plate 29 (c.1785–97, hand-coloured copperplate).
- URL: https://commons.wikimedia.org/wiki/File:Ichthyologie;_ou,_Histoire_naturelle_des_poissons_(Plate_29)_(7064406615).jpg
- License: Public domain (verified Conv 067). Local: `.scratch/rk-eng-herring-bloch-ichthyologie-pl29.jpg`. **Status: used** (crop top fish).

### Turtle (sea turtle) — REJECTED Conv 072 (superseded by the Tortoise section below)
- **Chelonia mydas** (green sea turtle) — single figure + a small "8.b" scute inset.
- Iconographia Zoologica (Univ. Amsterdam), 19th c., hand-coloured. Print IZ11600221.
- URL: https://commons.wikimedia.org/wiki/File:Chelonia_midas_-_1700-1880_-_Print_-_Iconographia_Zoologica_-_Special_Collections_University_of_Amsterdam_-_UBA01_IZ11600221.tif
- License: Public domain (verified Conv 067). Local: `.scratch/rk-eng-seaturtle-iconographia-zoologica.jpg`. **Status: REJECTED Conv 072** — it's a hand-coloured cut-out pasted on an album page: pink paper cast (unremovable) + obvious scalloped cut-out border.

### Tortoise (committed-then-abandoned) — RESOLVED Conv 072: elephant / Galápagos giant tortoise (operator)
- **Testudo elephantopus (Galápagos giant tortoise, "elephant tortoise")**, *The Royal Natural History* (London, 1893-96, ed. Lydekker), wood engraving after **G. Mützel**. Clean high-res plate (6000×3120), faces right, clear head/eye + the domed patterned carapace, on a grass/ground base.
  - URL: https://commons.wikimedia.org/wiki/File:Engraving_of_an_Elephant-Tortoise.jpg
  - License: Public domain (PD-US pre-1931; Mützel d. 1893; verified Conv 072). Local: `.scratch/turtle-candidates/elephant-full.jpg`.
  - **Status: USED — chosen tortoise (operator, Conv 072).** CC-cropped (figure for the modal, dropping the caption; head+shell square), no flip (already right), house duotone. Life-history checked (IFAW / Environmental Literacy Council): giant tortoises bury a clutch and leave, no parental care — fits "committed-then-abandoned." **Article prose changed turtle→tortoise** (incl. "nesting beach"→"nesting ground") to match the land species.
  - Also-rans considered Conv 072 (in `.scratch/turtle-candidates/`): Bell *Testudo angulata* (Sowerby/Lear litho — elegant but low-res ~549px); 1792 Cylindraspis copperplate (line-engraving match but low-res/crude).

### Whale (K extreme) — RESOLVED: Anderson 1746 cachalot (operator, Conv 072)
- **A — Physeter macrocephalus (sperm whale / cachalot)**, Johann Anderson, *Nachrichten von Island, Grönland und der Strasse Davis* (Hamburg, 1746), p. 224 — copperplate engraving, single isolated figure (classic blocky head, clear eye, toothed jaw, blowhole).
  - URL: https://commons.wikimedia.org/wiki/File:Cachalot_-_Sperm_whale_-_Drawing_by_Johann_Anderson_1746.JPG
  - License: Public domain (PD-old-100, author Johann Anderson d. 1743; + PD-US pre-1931; verified Conv 072). **Status: USED — chosen whale (operator, Conv 072).** Treatment: OPERATOR supplied high-res hand-lassoed cut-outs (full figure de-lettered with margins kept, + an 800px head square); CC flipped both to face right (matching the row) + house duotone + wiring only. (Supersedes CC's own first-pass crop from the 679×452 Commons file — that low-res caveat is resolved; the operator's scan is high-res.) Sources in `.scratch/whale-candidates/`.
- **Rejected — Eubalaena glacialis (right whale; "Baleine Nordcaper")**, Lacépède, *Histoire naturelle des cétacées* (1804), Plate 2. Was the Conv-067 pick; **dropped Conv 072 — the usable figure (Fig.1, vue par dessus) is a dark top-down view with no eye, almost unrecognizable as a whale.** URL: https://commons.wikimedia.org/wiki/File:Lac%C3%A9p%C3%A8de_-_Histoire_naturelle_des_c%C3%A9tac%C3%A9es_(1804)_pl._2.jpg · Local: `.scratch/rk-eng-whale-lacepede-1804-pl2-rightwhale.jpg`.
- **Also considered Conv 072 (rejected):** Gosse 1848 sperm whale (`c1`, dramatic but a full seascape, not an isolated figure); F. Cuvier 1839 sperm whale (`c2`, faces right but light/sketchy with page bleed-through); sperm+bottlenose chromolithograph (`c3`, tonal/"photographic" — same aesthetic clash as the rejected rabbit litho). All in `.scratch/whale-candidates/`.

### Rabbit (coloniser, r-leaning) — RESOLVED: Schreber A (operator, Conv 071)
- **A — Schreber, *Die Säugthiere…*, Plate CCXXXVI.A — *Lepus cuniculus*** (European rabbit). Hand-coloured
  copperplate engraving, [1774]–1855; engraver J. Nussbiegel after A. W. Graf Mellin. Single figure on a
  small ground vignette.
  - URL: https://commons.wikimedia.org/wiki/File:Die_S%C3%A4ugthiere_in_Abbildungen_nach_der_Natur,_mit_Beschreibungen_(Plate_CCXXXVI.A)_(8610044534).jpg
  - License: Public domain (verified Conv 071). Local: `.scratch/rk-eng-rabbit-schreber-CCXXXVI-A-lepus-cuniculus.jpg`. **Status: USED — chosen rabbit for the row (operator, Conv 071).**
- **B — Iconographia Zoologica, *Lepus cuniculus* (white background)** (European rabbit). 1824, **tonal
  lithograph** on white — isolated, zero cropping, but reads "photographic," breaks the engraved-line look.
  - URL: https://commons.wikimedia.org/wiki/File:Lepus_cuniculus_-_1700-1880_-_Print_-_Iconographia_Zoologica_-(white_background).jpg
  - License: Public domain (verified Conv 071). Local: `.scratch/rk-eng-rabbit-iconographia-whitebg-1824.jpg`. **Status: rejected (aesthetic, Conv 071)** — too realistic beside the line engravings.
- **Buffon "Le Riche", *Lepus cuniculus* var. argentea** (domestic rabbit). Hand-coloured engraving (de Sève),
  but a **full landscape scene** (sky, ground, a hut) + dark silver coat — won't isolate cleanly.
  - URL: https://commons.wikimedia.org/wiki/File:Lepus_cuniculus_-_1700-1880_-_Print_-_Iconographia_Zoologica_-_Special_Collections_University_of_Amsterdam_-_UBA01_IZ20600233.tif
  - License: Public domain (verified Conv 067). Local: `.scratch/rk-eng-rabbit-iconographia-zoologica.jpg`. **Status: rejected** (scene, not a clean figure).
- **Bewick, *A General History of Quadrupeds* (1791) — a hare (*Lepus*)**, not a rabbit. Clean uncoloured wood
  engraving, but species mismatch.
  - URL: https://archive.org/details/generalhistoryof01bewi (page n354).
  - License: Public domain (verified Conv 067). Local: `.scratch/rk-eng-rabbit-bewick-1791-hare.jpg`. **Status: rejected** (hare ≠ rabbit).

### Other rabbit plates seen (Conv 071) — not downloaded
- **Iconographia Zoologica, *Lepus cuniculus* (1867)** — European rabbit, single figure, high-res TIF (5272×3906).
  https://commons.wikimedia.org/wiki/File:Lepus_cuniculus_-_1867_-_Print_-_Iconographia_Zoologica_-_Special_Collections_University_of_Amsterdam_-_UBA01_IZ20600225.tif — Public domain. **Status: candidate** (1867 = past the pre-1850 soft bound).
- **Andrew Bell, "Lepus — Rabbits, Plate CCLXIX"** — **multi-animal** (several rabbit/hare forms: wild, hooded,
  domestic, Angora, silver, varying, common hare). Engraver Andrew Bell.
  https://commons.wikimedia.org/wiki/File:Lepus_-_Rabbits,_Plate_CCLXIX,_A._Bell.jpg — Public domain (per aggregator; **unverified** on Commons). **Status: candidate** (multi-figure).
- **"Le Lapin Sauvage" (wild rabbit), 1756** — P. E. Moitte after J. E. de Sève. Royal Society Picture Library.
  https://pictures.royalsociety.org/image-rs-13347 — **unverified** (no license shown). **Status: unverified.**
- **Jardine, *The Naturalist's Library* — "Rabbit or Burrowing Hare"** (hand-coloured, pre-1850), via Nicholas
  Rougeux's PD scans. https://c82.net/naturalists-library/illustrations/22-32 — PD per c82/Jardine; host blocks
  automated fetch (download by hand). **Status: candidate.**
