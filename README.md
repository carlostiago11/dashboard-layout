# AI Productivity Glass — layout em JSON para dashboards

Layout e sistema visual de um dashboard com efeito de **vidro azul-escuro** (glassmorphism), descritos num único arquivo JSON. Com ele, uma IA como o Claude Code, ou você mesmo, consegue gerar dashboards novos que mantêm o mesmo visual: painel translúcido com blur, cards arredondados, brilho ciano, fonte Inter e ícones SVG de traço fino.

![Preview do dashboard](docs/preview.png)

> O arquivo não é um tema de nenhuma ferramenta específica. É uma **especificação**: cores, fontes, tamanhos, materiais, componentes e uma grade de exemplo. Serve para HTML/CSS puro, React, Vue, Grafana (painéis HTML) ou como contexto para uma IA gerar o código.

---

## O que tem no `ai-productivity-layout.json`

| Seção | Para que serve |
|---|---|
| `meta` | Nome, versão e stack recomendada (HTML + CSS + JS puro) |
| `stage` | Tamanhos de tela prontos (retrato 1536×2080, TV/NOC 1920×1080, desktop 1536×864) e a fórmula para escalar o dashboard na janela |
| `scene` | Camadas de fundo: imagem desfocada, gradiente de reserva e vinheta |
| `tokens` | Cores, uso de cada cor (sucesso, alerta, erro), escala de fontes, raios, espaçamentos, tamanhos, sombras e tempos de animação |
| `materials` | Receita do vidro do painel e dos cards (blur, gradiente, borda, brilho) e gradientes dos botões |
| `effects` | Inclinação 3D opcional do painel, com hover que endireita |
| `components` | Cerca de 25 componentes com medidas e estados (normal, hover, ativo, marcado): card, menu lateral, botões, input, checkbox, radio, linha do tempo, barras de progresso, anel de progresso, gráfico de barras, legenda… |
| `icons` | Como montar o sprite SVG, o estilo de traço e a lista de ícones |
| `layout` | Grade de exemplo (sidebar + 3 colunas) com 14 áreas posicionadas |
| `interactions` | O que deve funcionar de verdade (hover, checkboxes, timer, relógio, inputs) |
| `rules` | Regras do estilo que mantêm o visual consistente |

---

## Como usar

### Opção 1 — Com IA (Claude Code, Cursor, Copilot…)

1. Baixe o `ai-productivity-layout.json` para a pasta do seu projeto.
2. Peça à IA para seguir o arquivo. Exemplo de prompt:

```text
Crie um dashboard de <ASSUNTO> seguindo exatamente o design system em
ai-productivity-layout.json:

- Use os tokens (cores, fontes, raios, sombras) como variáveis CSS em :root.
- Use os materiais "panelGlass" e "cardGlass" para o painel e os cards.
- Monte os cards com os componentes descritos em "components"
  (card-head com ícone, título e meta; linhas, barras, anéis etc.).
- Palco: preset "noc_tv" (1920×1080), sem tilt3d.
- Stack: HTML + CSS + JS puro, sem framework. Ícones em sprite SVG inline.
- Respeite as "rules" e a escala de tipografia (corpo 13.5 px, nada abaixo de 11 px).

Conteúdo do dashboard:
- <descreva aqui os cards, os dados e as interações que você quer>
```

**Dicas:**
- Descreva o **conteúdo** (que cards, que dados). O **visual** já vem do JSON.
- Se tiver um print de um dashboard que já existe (Grafana, Zabbix, Power BI), anexe junto e peça para "recriar este conteúdo no estilo do JSON".
- A seção `layout` é só um exemplo de grade. Peça para a IA adaptar o número de colunas ao seu conteúdo.

### Opção 2 — Manualmente (gerar as variáveis CSS)

Este script Node lê o JSON e gera um `tokens.css` com as variáveis prontas:

```js
// tokens-to-css.mjs  →  node tokens-to-css.mjs
import { readFileSync, writeFileSync } from "node:fs";

const { tokens, materials } = JSON.parse(readFileSync("ai-productivity-layout.json", "utf8"));
const lines = [];

for (const [k, v] of Object.entries(tokens.color)) lines.push(`  --${k}: ${v};`);
for (const [k, v] of Object.entries(tokens.radius)) lines.push(`  --r-${k}: ${typeof v === "number" ? v + "px" : v};`);
for (const [k, v] of Object.entries(tokens.shadow)) lines.push(`  --shadow-${k}: ${v};`);
lines.push(`  --font: ${tokens.typography.fontFamily};`);

const css = `:root {\n${lines.join("\n")}\n}

.panel {
  background: ${materials.panelGlass.background};
  backdrop-filter: ${materials.panelGlass.backdropFilter};
  border: ${materials.panelGlass.border};
  border-radius: var(--r-panel);
  box-shadow: var(--shadow-panel);
}

.card {
  background: ${materials.cardGlass.background};
  border: ${materials.cardGlass.border};
  border-radius: var(--r-card);
  box-shadow: var(--shadow-card);
  padding: 18px 20px;
}
`;

writeFileSync("tokens.css", css);
console.log("tokens.css gerado");
```

Depois é só importar a fonte e usar as classes:

```html
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet">
<link rel="stylesheet" href="tokens.css">

<body style="background:#0a1022; color:var(--ink); font-family:var(--font)">
  <section class="panel">
    <article class="card">
      <header class="card-head">
        <span class="card-ic">★</span>
        <div>
          <h3>Top Priorities</h3>
          <p class="card-meta">Today</p>
        </div>
      </header>
      <!-- conteúdo -->
    </article>
  </section>
</body>
```

---

## Adaptando para o seu caso

| Quero… | O que mudar no JSON / no pedido |
|---|---|
| Tela de NOC / TV | `stage.presets.noc_tv` e `effects.tilt3d.enabled: false` |
| Dashboard em tela cheia, sem cena de fundo | Use só a camada `scene-fallback` (gradiente) |
| Outra cor de destaque | Troque `tokens.color.cyan` e `tokens.semantic.accent` |
| Status online/offline | Use `success` (verde) e `danger` (vermelho) e um ponto de status (`statusDot`) com pulse |
| Visual mais claro/transparente | Reduza o alfa de `tokens.color.glass` (ex.: `0.42` → `0.30`) |

---

## Regras do estilo (resumo)

- Texto e controles sempre em HTML, nunca dentro de imagem.
- Cor só para status, destaque e séries de dados. O resto é vidro e tons de texto (`ink`, `ink-2`, `ink-3`).
- Tipografia: corpo de 13.5 px, títulos de card de 17 px, KPIs de 22 a 28 px, e nada abaixo de 11 px.
- Um único estilo de ícone: traço de 1.6 px, pontas arredondadas e sem preenchimento.
- Gráficos em SVG puro, sem biblioteca.
- Para preencher espaço, prefira mais linhas do mesmo padrão a criar blocos novos.

---

## Estrutura do repositório

```
.
├── ai-productivity-layout.json   # o design system / layout
├── README.md
└── docs/
    └── preview.png               # print do dashboard de referência
```

---

## Créditos e licença

- Fonte **Inter**, de Rasmus Andersson, licença SIL Open Font License, servida pelo Google Fonts.
- Ícones desenhados em SVG simples, no estilo de traço fino.
- Layout e especificação: **Bueno Tecnologia** — [buenotecnologia.net.br](https://buenotecnologia.net.br)

Distribuído sob a licença MIT. Veja o arquivo `LICENSE`. Pode usar, modificar e distribuir, inclusive em projetos comerciais.
