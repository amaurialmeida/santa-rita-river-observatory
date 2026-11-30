# 💧 Observatório do Rio Santa Rita — Fernandópolis, SP

[![Streamlit App](https://img.shields.io/badge/Streamlit-Live_App-FF4B4B?logo=streamlit&logoColor=white)](https://santa-rita-river-observatory.streamlit.app/)
[![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python&logoColor=white)](https://www.python.org/)
[![Languages](https://img.shields.io/badge/Languages-10-2ea44f)](#)
[![License: Academic](https://img.shields.io/badge/License-Academic-blue.svg)]()
[![Status](https://img.shields.io/badge/Status-Active-brightgreen)]()

🌐 **Idiomas:** [English](README.md) | Português | [Español](README.es.md) — o app em si fala 10 idiomas (veja abaixo).

**Iniciação Científica — Agronomia**
Universidade Camilo Castelo Branco (UNICASTELO) · Fernandópolis, SP · 2015–2017 · Painel atualizado em nov/2026
**Autor:** Amauri Almeida de Souza Junior · **Orientador:** Prof. Dr. Luiz Sergio Vanzela

---

## ❓ Pergunta de pesquisa

> "O uso e manejo do solo (pastagem vs. cana-de-açúcar) tem influência estatisticamente significativa no transporte de sedimentos e na vazão específica nas sub-bacias do Rio Santa Rita, em Fernandópolis, SP?"

**Resposta (do relatório da IC):** sim. A bacia com cana (Bacia 2, 1,309 km²) apresentou maior produção específica de sedimentos que a bacia de pastagem (Bacia 1, 0,710 km²), sobretudo nos meses chuvosos, indicando que o manejo do solo afeta a qualidade e a disponibilidade da água superficial.

---

## 📊 Resumo dos dados

| Indicador | Valor |
|---|---|
| Bacia 1 — Pastagem | 0,710 km² |
| Bacia 2 — Cana-de-açúcar | 1,309 km² |
| Período de monitoramento | ago/2016 – jul/2017 (12 meses) |
| Pontos de coleta | 4 estacas (B1 início/fim · B2 início/fim) |
| Variáveis | 5 (vazão específica, sólidos totais, condutividade elétrica, produção de sedimentos, coeficiente de escoamento) |
| Apresentação | XI Encontro de Iniciação Científica — Universidade Brasil, out/2017 |

---

## 🔵 Principais achados (relatório da IC)

- **A cana produz mais sedimentos que a pastagem**, sobretudo na colheita e no replantio, quando a cobertura do solo é menor.
- **Coeficientes de escoamento (C) distintos:** a cobertura mais contínua da pastagem resulta em C menor.
- **Sazonalidade marcada:** mais sedimentos nos meses chuvosos (out–mar); valores semelhantes entre as bacias na estação seca.
- **Condutividade elétrica:** maior na Bacia 2, sugerindo maior aporte de íons de insumos agrícolas.
- **Modelo replicável** em bacias semelhantes do interior paulista.

---

## 🗺️ Área de estudo

```
Bacia 1 (Pastagem)  → 0,710 km² · 20°17'22,44" S / 50°16'45,41" O
Bacia 2 (Cana)      → 1,309 km² · 20°17'27,36" S / 50°16'26,42" O
Clima (Köppen)      → Aw · média 23,5 °C · 1.321 mm/ano
Solo                → Argissolos Vermelho e Vermelho-Amarelo (PVA10)
```

---

## 🔬 Metodologia (IC original)

```
Campo          →  Vazão mensal pelo método do flutuador integrador; 3 seções transversais,
                  leituras a cada 10 cm, 5 repetições de velocidade; Q = v · Sm, v = 0,85 × (d / tm)
Laboratório    →  Sólidos totais por gravimetria (105 °C / 24 h); condutividade com Digimed DM-31
Geoprocessamento →  Uso do solo com LANDSAT 8 (2015); MDE ASTER/NASA (30 m); coeficiente C
Estatística    →  Gravetter & Wallnau (1995) para comparar médias das bacias; Excel; ArcGIS 10
```

---

## 🖥️ Visão geral do painel

Cinco abas: **Mapa e Análise** (mapa Folium das duas bacias; gráficos de vazão específica e produção de sedimentos) · **Metodologia e Pipeline** (pipeline de seis etapas, gráfico de uso do solo, equações) · **O que encontramos** · **Em campo** (10 fotos de campo e o certificado da IC) · **Fontes e créditos**.

---

## 🌐 10 idiomas nativos

Português (`pt`) · English (`en`) · Italiano (`it`) · Español (`es`) · Français (`fr`) · Deutsch (`de`) · 中文 (`zh`) · العربية (`ar`) · Ελληνικά (`el`) · Afrikaans (`af`)

Seletor de idioma no topo do app; a escolha fica na URL (`?lang=xx`). O árabe é exibido da direita para a esquerda e os separadores decimais/milhares seguem cada idioma. Todos os textos ficam em `translations.py`. O mapa usa a base CARTO Voyager quando há uma `CARTO_API_KEY` nos Secrets do Streamlit, com OpenStreetMap como alternativa.

---

## ⚠️ Limitações conhecidas / Transparência

- **Dados ilustrativos no painel:** as séries mensais de vazão e sedimentos e a divisão de uso do solo (45/38/12/5 %) são **simuladas/ilustrativas**, não as medições originais. Os resultados reais (sedimentos, C, condutividade, estatística) estão apenas no relatório da IC e não podem ser reproduzidos a partir deste repositório.
- **Unidades:** o sedimento simulado aparece em t/km²/mês, enquanto a variável é definida como t/km²/ano; o gráfico Bacia 1 vs. Bacia 2 mistura unidades.
- **A vazão média difere entre abas** (6,2/8,8 em uma, 6,5/9,4 em outra) e, na estação seca, a série simulada mostra a Bacia 2 com quase o dobro da Bacia 1, enquanto o texto diz "valores semelhantes".
- **Fontes:** Carvalho (1994) é citado no app mas não consta na lista de Fontes; versões anteriores deste README citavam Coby (1954), que não aparece no app.
- O rodapé chama o autor de "agrônomo em formação" (época da IC); a formação atual está no portfólio.

---

## 🛠️ Tecnologias

Python 3.11 · Streamlit · Folium + streamlit-folium (CARTO Voyager basemap with OpenStreetMap fallback) · Plotly · Pandas / NumPy

---

## 📁 Estrutura do repositório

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

## 🚀 Executar localmente

```bash
git clone https://github.com/amaurialmeida/santa-rita-river-observatory.git
cd santa-rita-river-observatory
pip install -r requirements.txt
streamlit run app.py
```

🔗 **App ao vivo:** [santa-rita-river-observatory.streamlit.app](https://santa-rita-river-observatory.streamlit.app/)

---

## 📚 Referências

- Porto (1999) · Carvalho (1994) — equações de sedimentos.
- Gravetter & Wallnau (1995) — comparação estatística de médias.
- Roteiro de aula — Prof. Dr. L. S. Vanzela (UNICASTELO).
- LANDSAT 8 (2015) · MDE ASTER/NASA.

## 🔗 Links acadêmicos / profissionais

| Plataforma | Link |
|---|---|
| Lattes | http://lattes.cnpq.br/9545242042800090 |
| Escavador | https://www.escavador.com/sobre/8577779/amauri-almeida-de-souza-junior |

## 🌿 Portfólio ambiental

Parte do portfólio de pesquisa ambiental do autor: 🔗 [amaurialmeida.github.io/environmental-portfolio](https://amaurialmeida.github.io/environmental-portfolio)

---

© 2015–2026 · Amauri Almeida de Souza Junior · Iniciação Científica · UNICASTELO
