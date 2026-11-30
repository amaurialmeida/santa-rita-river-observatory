# 💧 Santa Rita River Observatory — Fernandópolis, SP

[![Streamlit App](https://img.shields.io/badge/Streamlit-Live_App-FF4B4B?logo=streamlit&logoColor=white)](https://santa-rita-river-observatory.streamlit.app/)
[![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python&logoColor=white)](https://www.python.org/)
[![Languages](https://img.shields.io/badge/Languages-10-2ea44f)](#)
[![License: Academic](https://img.shields.io/badge/License-Academic-blue.svg)]()
[![Status](https://img.shields.io/badge/Status-Active-brightgreen)]()

🌐 **Languages:** English | [Português](README.pt-BR.md) | [Español](README.es.md) — the app itself speaks 10 languages (see below).

**Undergraduate Research (Iniciação Científica) — Agronomy**
Universidade Camilo Castelo Branco (UNICASTELO) · Fernandópolis, SP · 2015–2017 · Dashboard updated Nov 2026
**Author:** Amauri Almeida de Souza Junior · **Advisor:** Prof. Dr. Luiz Sergio Vanzela

---

## ❓ Research Question

> "Does land use and management (pasture vs. sugarcane) have a statistically significant influence on sediment transport and specific discharge in the Santa Rita River sub-basins, in Fernandópolis, SP?"

**Answer (from the IC report):** Yes. The sugarcane basin (Basin 2, 1.309 km²) showed higher specific sediment production than the pasture basin (Basin 1, 0.710 km²), especially in rainy months, indicating that land management affects the quality and availability of surface water.

---

## 📊 Data Summary

| Indicator | Value |
|---|---|
| Basin 1 — Pasture | 0.710 km² |
| Basin 2 — Sugarcane | 1.309 km² |
| Monitoring period | Aug/2016 – Jul/2017 (12 months) |
| Collection points | 4 stakes (B1 start/end · B2 start/end) |
| Variables | 5 (specific discharge, total solids, electrical conductivity, sediment production, runoff coefficient) |
| Presentation | XI Scientific Initiation Meeting — Universidade Brasil, Oct/2017 |

---

## 🔵 Key Findings (IC report)

- **Sugarcane produces more sediment than pasture**, especially during harvest and replanting, when soil cover is reduced.
- **Distinct runoff coefficients (C):** the more continuous cover of pasture gives a lower C.
- **Marked seasonality:** higher sediment in the rainy months (Oct–Mar); similar values between basins in the dry season.
- **Electrical conductivity:** higher in Basin 2, suggesting more ion loading from agricultural inputs.
- **Replicable model** for similar basins in the São Paulo interior.

---

## 🗺️ Study Area

```
Basin 1 (Pasture)   → 0.710 km² · 20°17'22.44" S / 50°16'45.41" W
Basin 2 (Sugarcane) → 1.309 km² · 20°17'27.36" S / 50°16'26.42" W
Climate (Köppen)    → Aw · avg. 23.5 °C · 1,321 mm/year
Soil                → Red and Red-Yellow Argisols (PVA10)
```

---

## 🔬 Methodology (original IC)

```
Field          →  Monthly discharge by the integrating-float method; 3 cross-sections,
                  readings every 10 cm, 5 velocity repetitions; Q = v · Sm, v = 0.85 × (d / tm)
Laboratory     →  Total solids by gravimetry (105 °C / 24 h); conductivity with Digimed DM-31
Geoprocessing  →  LANDSAT 8 (2015) land use; ASTER/NASA DEM (30 m); runoff coefficient C
Statistics     →  Gravetter & Wallnau (1995) for comparing basin means; Excel; ArcGIS 10
```

---

## 🖥️ Dashboard Overview

Five tabs: **Map & Analysis** (Folium map of both basins; charts of specific discharge and sediment production) · **Methodology & Pipeline** (six-step pipeline, land-use chart, equations) · **What We Found** · **In the Field** (10 field photos and the IC certificate) · **Sources & Credits**.

---

## 🌐 10 native languages

Português (`pt`) · English (`en`) · Italiano (`it`) · Español (`es`) · Français (`fr`) · Deutsch (`de`) · 中文 (`zh`) · العربية (`ar`) · Ελληνικά (`el`) · Afrikaans (`af`)

Language selector at the top of the app; the choice is kept in the URL (`?lang=xx`). Arabic is rendered right-to-left and decimal/thousand separators follow each language. All texts live in `translations.py`. The map uses the CARTO Voyager basemap when a `CARTO_API_KEY` is set in Streamlit Secrets, falling back to OpenStreetMap.

---

## ⚠️ Known Limitations / Transparency

- **Illustrative data in the dashboard:** the monthly discharge and sediment series and the land-use split (45/38/12/5 %) are **simulated/illustrative**, not the original measurements. The real results (sediments, C, conductivity, statistics) are only in the IC report and cannot be reproduced from this repository.
- **Units:** simulated sediment is shown in t/km²/month, while the variable is defined as t/km²/year; the Basin 1 vs. Basin 2 chart mixes units.
- **Mean discharge differs between tabs** (6.2/8.8 in one tab, 6.5/9.4 in another), and in the dry season the simulated series shows Basin 2 with almost twice Basin 1 while the text says "similar values".
- **Sources:** Carvalho (1994) is cited in the app but not listed under Sources; earlier README versions cited Coby (1954), which does not appear in the app.
- The footer calls the author an "agronomist in training" (his IC period); his current background is in the portfolio.

---

## 🛠️ Tech Stack

Python 3.11 · Streamlit · Folium + streamlit-folium (CARTO Voyager basemap with OpenStreetMap fallback) · Plotly · Pandas / NumPy

---

## 📁 Repository Structure

```
santa-rita-river-observatory/
├── streamlit_app.py     # Dashboard (5 tabs, 10 languages)
├── translations.py      # All texts in 10 languages
├── setup_folders.py     # One-time script to create the field-photos folder
├── requirements.txt
├── README.md · README.pt-BR.md · README.es.md
└── assets/campo/        # 10 field photos + IC certificate (01_… to 11_certificado_ic_2017.jpg)
```

---

## 🚀 Run Locally

```bash
git clone https://github.com/amaurialmeida/santa-rita-river-observatory.git
cd santa-rita-river-observatory
pip install -r requirements.txt
streamlit run app.py
```

🔗 **Live app:** [santa-rita-river-observatory.streamlit.app](https://santa-rita-river-observatory.streamlit.app/)

---

## 📚 References

- Porto (1999) · Carvalho (1994) — sediment equations.
- Gravetter & Wallnau (1995) — statistical comparison of means.
- Class handout — Prof. Dr. L. S. Vanzela (UNICASTELO).
- LANDSAT 8 (2015) · ASTER/NASA DEM.

## 🔗 Academic / Professional Links

| Platform | Link |
|---|---|
| Lattes | http://lattes.cnpq.br/9545242042800090 |
| Escavador | https://www.escavador.com/sobre/8577779/amauri-almeida-de-souza-junior |

## 🌿 Environmental Portfolio

Part of the author's environmental research portfolio: 🔗 [amaurialmeida.github.io/environmental-portfolio](https://amaurialmeida.github.io/environmental-portfolio)

---

© 2015–2026 · Amauri Almeida de Souza Junior · Scientific Initiation · UNICASTELO
