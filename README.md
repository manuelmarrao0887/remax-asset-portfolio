# YIELD/PROOF — Portfolio Imobiliário

> Prova do que cada imóvel entrega.

Gestão de portfolio de investimento imobiliário para **Alojamento Local (AL)** e **Arrendamento de Longa Duração (ALD)**. Cálculo de rentabilidade real com alavancagem bancária — yield bruto, cashflow anual e ROI cash-on-cash em tempo real.

Identidade visual desenvolvida a partir da paleta cromática vermelho-branco-azul, aplicada com sistema original (logotipo, tipografia e layout próprios).

---

## Demo

Após o deploy em GitHub Pages a app fica disponível em:

```
https://<user>.github.io/<repo>/
```

## Deploy (GitHub Pages)

1. Cria um repositório novo no GitHub.
2. Faz upload do ficheiro `index.html` e do `README.md` para a raiz do repositório.
3. Vai a **Settings → Pages**.
4. Em **Source**, escolhe a branch `main` e a pasta `/ (root)`.
5. Guarda. Em 1–2 minutos a app fica online no URL indicado acima.

Em alternativa, via linha de comandos:

```bash
git init
git add index.html README.md
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/<user>/<repo>.git
git push -u origin main
```

## Stack

- **HTML + CSS + JavaScript vanilla.** Zero build, zero dependências npm.
- **Leaflet** + CartoDB Light para o mapa.
- **Nominatim** (OpenStreetMap) para geocoding — sem API key.
- **Google Fonts** (Barlow, Barlow Condensed, Oswald, JetBrains Mono).
- **`localStorage`** para persistência. Sem backend.

Tudo carregado por CDN; basta servir o `index.html` estaticamente.

## Funcionalidades

- Adicionar e editar imóveis (AL ou ALD)
- Geocoding automático a partir da morada
- Mapa interactivo com marcadores por tipo de arrendamento
- KPIs agregados do portfolio: valor, investimento, cashflow anual, ROI
- Cálculo por imóvel: yield bruto, cashflow mensal e anual, cash-on-cash
- Import/export do portfolio em JSON
- Estado persistido em `localStorage`

## Métricas

- **Yield bruto** — renda anual / valor imóvel.
- **Cashflow anual** — renda efectiva menos prestação menos custos.
- **ROI Cash-on-Cash** — cashflow anual / entrada inicial. Métrica principal quando há financiamento.

## Limitações conhecidas

- Não calcula IRS. Os valores são antes de impostos.
- Não guarda histórico — só o estado actual de cada imóvel.
- Sem alertas ou estados críticos.

## Privacidade

Todos os dados ficam no `localStorage` do browser do utilizador. Nada é enviado para servidores excepto:

- **Geocoding:** `nominatim.openstreetmap.org`
- **Tiles do mapa:** `basemaps.cartocdn.com`
- **Fonts:** `fonts.googleapis.com`

Export/Import em JSON para levar os dados entre dispositivos ou navegadores.

## Estrutura

```
.
├── index.html   # App completa (HTML + CSS + JS num único ficheiro)
└── README.md    # Este ficheiro
```

## Nota sobre identidade visual

A paleta cromática (vermelho, branco e azul escuro) segue a convenção clássica de sinalética imobiliária. Logotipo, tipografia e layout são originais e não representam nenhuma marca ou agência imobiliária real.

---

YIELD/PROOF · CASE 001 · v1.0
