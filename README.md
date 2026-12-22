# Alledaagse nachten

Deze repository bevat de code voor de dataverwerking, analyse, figuren en tabellen van het proefschrift
*Alledaagse nachten. Een digitale geschiedenis van de straat na zonsondergang (Antwerpen, 1876–1939)*
(Lith Lefranc, Universiteit Antwerpen, 2027).

## Data
De ruwe data staan op Zenodo: https://zenodo.org/records/12805005. De bewerkte data waarop de notebooks draaien, staan niet in deze repository; daarvoor kan je contact opnemen met Lith.Lefranc@UAntwerpen.be.

De notebooks verwachten die data in een map `data/` naast `src/`, met per hoofdstuk een submap (`data/H2`, `data/H3`, …) en een map `data/algemeen` met de gebeurtenisdata in hun opeenvolgende verwerkingsstappen (`gebeurtenisdata_ruw`, `gebeurtenisdata_NER_XML`, `gebeurtenisdata_astro`, `gebeurtenisdata_macro`, `gebeurtenisdata_meso`) en de GIS-lagen (`gis`).

De modellen waarmee de data verwerkt werden:
- HTR-modellen (ARletta): https://doi.org/10.5281/zenodo.11191457
- NER-modellen: https://huggingface.co/emanjavacas/robbert-2023-dutch-large-adapted-coarse.ner
  (NER-coarse) en https://huggingface.co/emanjavacas/robbert-2023-dutch-large-adapted-fine.ner
  (NER-fine)

## Installatie
De notebooks zijn gedraaid met Python 3.11. De gebruikte pakketversies staan in `requirements.txt` (installeren met `pip install -r requirements.txt`) en in `environment.yml` (installeren met `conda env create -f environment.yml`).

## Structuur
De notebooks zijn geordend per hoofdstuk uit het proefschrift. Figuren komen in `fig/`, tabellen in `tab/`, telkens met het nummer uit het proefschrift in de bestandsnaam.

| Notebook | Figuren | Tabellen | Andere |
|---|---|---|---|
| `src/H2/2.1_wijkgrenzen` | 2.1 |  |  |
| `src/H2/2.1_processen_verbaal` | 2.2 |  |  |
| `src/H2/2.1_vervolgingen_per_wijk` | 2.3 |  |  |
| `src/H3/3.6_data_in_vogelvlucht` | 3.5, 3.6, 3.8, 3.9 | 3.6 |  |
| `src/H3/3.6_taalherkenning` | 3.7 |  |  |
| `src/H4/4.1_ner_scores` | 4.1 |  |  |
| `src/H5/5.1-5.3_gender_leeftijd_klasse` | 5.1–5.6 | 5.1, 5.2 |  |
| `src/H6/6.1_kaarten_straatverlichting` | 6.6, 6.7 |  |  |
| `src/H6/6.1-6.3_lantaarns_en_nachtaandeel` | 6.3, 6.10 |  |  |
| `src/H6/6.2_nachtaandeel_per_wijk` | 6.11, 6.12 |  |  |
| `src/H6/6.2_infrastructuurmodel` | 6.13, 6.14 |  |  |
| `src/H6/6.3_twee_straten` | 6.15–6.17 |  |  |
| `src/H7/7.0_inleiding` |  |  | cijfers in de inleiding van H7 |
| `src/H7/7.1_gender_leeftijd_zichtbaarheid` | 7.1 | 7.1 |  |
| `src/H7/7.1b_aandeel_vrouwen_spline` | 7.2 |  |  |
| `src/H7/7.2_grenzen_nachtelijke_beweging` | 7.3, 7.4 |  |  |
| `src/H7/7.3_gender_en_sociabiliteit` | 7.6 | 7.2, 7.3 |  |
| `src/H7/7.4_nachtelijke_praktijken` | 7.7 |  |  |
| `src/H8/8.1_wordembeddings/8.1_semantisch_veld` | 8.2–8.4 | 8.1, 8.2 | annex 10.3 |
| `src/H8/8.1_wordembeddings/8.1_variantenlijst` |  |  | variantenlijst |
| `src/H8/8.2_evaluatie_taalmodel` |  | 8.3 |  |
| `src/H8/8.2_vergelijking_taalmodel_variantenlijst` |  |  | cijfers in §8.2 |
| `src/H8/8.2_zeroshottoets/8.2_zeroshottoets` |  | 8.4 | prompts in `prompts/` (bijlagen 10.4 en 10.5) |
| `src/H8/8.3_tijdstip_geluidsoverlast` | 8.5–8.7 |  |  |
| `src/H8/8.3_geluidsoverlast_per_wijk_en_pv` | 8.8, 8.9 |  |  |
| `src/H8/8.3_sociale_verschillen` | 8.10 |  |  |
| `src/H8/8.4_geluidspraktijken` | 8.11, 8.12 |  |  |
| `src/H8/8.5_klankruimtes` | 8.13 |  |  |

Afbeelding 6.8 en 8.1 zijn niet met deze notebooks gemaakt; ze staan wel in `fig/`. De overige afbeeldingen in het proefschrift zijn archiefstukken, foto's en schermafbeeldingen.

## Volgorde van de verwerking
1. **NER-nabewerking** (`src/H4/4.1_ner_nabewerking/`, Python-scripts 1–4): van getagde XML naar tabellen.
2. **Normalisering en disambiguering** (`src/H4/4.2_normalisering/`): datum, tijd, leeftijd,
   beroep (HISCO/HISCLASS), geboorteplaats, locatie en gender. `TIME_ASTRO-correct` voegt de
   astronomische tijd toe (dag, schemering, nacht).
3. **Analyses en figuren**: de notebooks per hoofdstuk hierboven.
