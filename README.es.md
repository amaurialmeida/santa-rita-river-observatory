# 💧 Observatorio del Río Santa Rita — Fernandópolis, SP

[![Streamlit App](https://img.shields.io/badge/Streamlit-Live_App-FF4B4B?logo=streamlit&logoColor=white)](https://santa-rita-river-observatory.streamlit.app/)
[![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python&logoColor=white)](https://www.python.org/)
[![Languages](https://img.shields.io/badge/Languages-10-2ea44f)](#)
[![License: Academic](https://img.shields.io/badge/License-Academic-blue.svg)]()
[![Status](https://img.shields.io/badge/Status-Active-brightgreen)]()

🌐 **Idiomas:** [English](README.md) | [Português](README.pt-BR.md) | Español — la app habla 10 idiomas (ver abajo).

**Iniciación Científica — Agronomía**
Universidade Camilo Castelo Branco (UNICASTELO) · Fernandópolis, SP · 2015–2017 · Tablero actualizado en nov. 2026
**Autor:** Amauri Almeida de Souza Junior · **Orientador:** Prof. Dr. Luiz Sergio Vanzela

---

## ❓ Pregunta de investigación

> "¿El uso y manejo del suelo (pastura vs. caña de azúcar) tiene influencia estadísticamente significativa en el transporte de sedimentos y en el caudal específico de las subcuencas del Río Santa Rita, en Fernandópolis, SP?"

**Respuesta (del informe de la IC):** sí. La cuenca con caña (Cuenca 2, 1,309 km²) presentó mayor producción específica de sedimentos que la de pastura (Cuenca 1, 0,710 km²), sobre todo en los meses lluviosos, lo que indica que el manejo del suelo afecta la calidad y disponibilidad del agua superficial.

---

## 📊 Resumen de datos

| Indicador | Valor |
|---|---|
| Cuenca 1 — Pastura | 0,710 km² |
| Cuenca 2 — Caña de azúcar | 1,309 km² |
| Período de monitoreo | ago/2016 – jul/2017 (12 meses) |
| Puntos de recolección | 4 estacas (B1 inicio/fin · B2 inicio/fin) |
| Variables | 5 (caudal específico, sólidos totales, conductividad eléctrica, producción de sedimentos, coeficiente de escorrentía) |
| Presentación | XI Encuentro de Iniciación Científica — Universidade Brasil, oct. 2017 |

---

## 🔵 Hallazgos principales (informe de la IC)

- **La caña produce más sedimentos que la pastura**, sobre todo en la cosecha y la replantación, cuando la cobertura del suelo es menor.
- **Coeficientes de escorrentía (C) distintos:** la cobertura más continua de la pastura da un C menor.
- **Estacionalidad marcada:** más sedimentos en los meses lluviosos (oct–mar); valores similares entre cuencas en la estación seca.
- **Conductividad eléctrica:** mayor en la Cuenca 2, lo que sugiere mayor aporte de iones de insumos agrícolas.
- **Modelo replicable** en cuencas similares del interior paulista.

---

## 🗺️ Área de estudio

```
Cuenca 1 (Pastura) → 0,710 km² · 20°17'22,44" S / 50°16'45,41" O
Cuenca 2 (Caña)    → 1,309 km² · 20°17'27,36" S / 50°16'26,42" O
Clima (Köppen)     → Aw · media 23,5 °C · 1.321 mm/año
Suelo              → Argisoles Rojo y Rojo-Amarillo (PVA10)
```

---

## 🔬 Metodología (IC original)

```
Campo          →  Caudal mensual por el método del flotador integrador; 3 secciones transversales,
                  lecturas cada 10 cm, 5 repeticiones de velocidad; Q = v · Sm, v = 0,85 × (d / tm)
Laboratorio    →  Sólidos totales por gravimetría (105 °C / 24 h); conductividad con Digimed DM-31
Geoprocesamiento →  Uso del suelo con LANDSAT 8 (2015); MDE ASTER/NASA (30 m); coeficiente C
Estadística    →  Gravetter & Wallnau (1995) para comparar medias de las cuencas; Excel; ArcGIS 10
```

---

## 🖥️ Resumen del tablero

Cinco pestañas: **Mapa y Análisis** (mapa Folium de las dos cuencas; gráficos de caudal específico y producción de sedimentos) · **Metodología y Pipeline** (pipeline de seis etapas, gráfico de uso del suelo, ecuaciones) · **Qué encontramos** · **En el campo** (10 fotos de campo y el certificado de la IC) · **Fuentes y créditos**.

---

## 🌐 10 idiomas nativos

Português (`pt`) · English (`en`) · Italiano (`it`) · Español (`es`) · Français (`fr`) · Deutsch (`de`) · 中文 (`zh`) · العربية (`ar`) · Ελληνικά (`el`) · Afrikaans (`af`)

Selector de idioma en la parte superior de la app; la elección se guarda en la URL (`?lang=xx`). El árabe se muestra de derecha a izquierda y los separadores decimales/de miles siguen a cada idioma. Todos los textos están en `translations.py`. El mapa usa la base CARTO Voyager cuando hay una `CARTO_API_KEY` en los Secrets de Streamlit, con OpenStreetMap como alternativa.

---

## ⚠️ Limitaciones conocidas / Transparencia

- **Datos ilustrativos en el tablero:** las series mensuales de caudal y sedimentos y la división de uso del suelo (45/38/12/5 %) son **simuladas/ilustrativas**, no las mediciones originales. Los resultados reales (sedimentos, C, conductividad, estadística) están solo en el informe de la IC y no pueden reproducirse desde este repositorio.
- **Unidades:** el sedimento simulado se muestra en t/km²/mes, mientras que la variable se define como t/km²/año; el gráfico Cuenca 1 vs. Cuenca 2 mezcla unidades.
- **El caudal medio difiere entre pestañas** (6,2/8,8 en una, 6,5/9,4 en otra) y, en la estación seca, la serie simulada muestra la Cuenca 2 con casi el doble de la Cuenca 1, mientras el texto dice "valores similares".
- **Fuentes:** Carvalho (1994) se cita en la app pero no figura en la lista de Fuentes; versiones anteriores de este README citaban a Coby (1954), que no aparece en la app.
- El pie de página llama al autor "ingeniero agrónomo en formación" (época de la IC); su formación actual está en el portafolio.

---

## 🛠️ Tecnologías

Python 3.11 · Streamlit · Folium + streamlit-folium (CARTO Voyager basemap with OpenStreetMap fallback) · Plotly · Pandas / NumPy

---

## 📁 Estructura del repositorio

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

## 🚀 Ejecutar localmente

```bash
git clone https://github.com/amaurialmeida/santa-rita-river-observatory.git
cd santa-rita-river-observatory
pip install -r requirements.txt
streamlit run app.py
```

🔗 **App en vivo:** [santa-rita-river-observatory.streamlit.app](https://santa-rita-river-observatory.streamlit.app/)

---

## 📚 Referencias

- Porto (1999) · Carvalho (1994) — ecuaciones de sedimentos.
- Gravetter & Wallnau (1995) — comparación estadística de medias.
- Guía de clase — Prof. Dr. L. S. Vanzela (UNICASTELO).
- LANDSAT 8 (2015) · MDE ASTER/NASA.

## 🔗 Enlaces académicos / profesionales

| Plataforma | Enlace |
|---|---|
| Lattes | http://lattes.cnpq.br/9545242042800090 |
| Escavador | https://www.escavador.com/sobre/8577779/amauri-almeida-de-souza-junior |

## 🌿 Portafolio ambiental

Parte del portafolio de investigación ambiental del autor: 🔗 [amaurialmeida.github.io/environmental-portfolio](https://amaurialmeida.github.io/environmental-portfolio)

---

© 2015–2026 · Amauri Almeida de Souza Junior · Iniciación Científica · UNICASTELO
