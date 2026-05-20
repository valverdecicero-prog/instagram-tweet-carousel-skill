# Instagram Tweet-Style Carousel Skill

Skill para **Claude Code** que gera carrosséis do Instagram no formato visual de posts do X (Twitter).

Cada slide é uma réplica fiel de um post do X (com header de perfil, body, engagement bar e contador). O resultado é exportado como PNGs individuais 1080×1350px prontos pra subir no Instagram.

## O que ela faz

- Gera HTML interativo (swipe/click) pra revisar o carrossel antes de exportar
- Suporta modo claro (X padrão) e modo escuro (X dark)
- Avatar, nome de exibição, handle e badge de verificado configuráveis
- Cuida da exportação automática em 1080×1350px via Playwright
- Embed automático da foto de perfil em base64 (sem caminhos relativos quebrados)
- Linguagem padrão: Português (BR)

## Instalação

### 1. Pré-requisitos

- [Claude Code](https://claude.com/claude-code) instalado
- Python 3 + pip
- Playwright (a skill instala automaticamente quando necessário)

### 2. Baixar a skill

Opção A — clone:
```bash
git clone https://github.com/valverdecicero-prog/instagram-tweet-carousel-skill.git
```

Opção B — download ZIP:
[Baixar como ZIP](https://github.com/valverdecicero-prog/instagram-tweet-carousel-skill/archive/refs/heads/main.zip)

### 3. Instalar no Claude Code

Coloca o `SKILL.md` em uma das pastas reconhecidas pelo Claude Code:

```bash
# pasta global de skills do usuário
mkdir -p ~/.claude/skills/instagram-tweet-carousel
cp SKILL.md ~/.claude/skills/instagram-tweet-carousel/
```

Reinicie o Claude Code. A skill aparece automaticamente.

## Como usar

### Acionamento

Em qualquer conversa no Claude Code, peça:

- "Cria um carrossel estilo tweet sobre [tema]"
- "Carrossel X-style sobre [assunto]"
- "/instagram-tweet-carousel"
- "Faz um carrossel no formato de tweet"

A skill é acionada automaticamente por essas frases.

### Fluxo típico (5 passos)

1. **Modo de fundo** — Claude pergunta: claro (branco, X padrão) ou escuro (preto, dark mode)?

2. **Dados da marca** — nome de exibição, handle (@), badge verificado, foto de perfil
   - Se houver imagem em `./assets/` ou `./ASSETS/` na pasta do projeto, é usada automaticamente

3. **Conteúdo + número de slides** — tema do carrossel e quantidade (padrão: 7)

4. **Revisão** — Claude gera o HTML, abre o preview, e pergunta:
   > "Quais slides precisam de ajuste antes de exportar?"
   
   Você itera em slides específicos sem regenerar tudo.

5. **Aprovação + export** — quando você confirmar ("pode exportar"), Claude roda Playwright e gera os PNGs em `./slides/`

### Estrutura típica de saída

```
seu-projeto/
├── ASSETS/              # foto de perfil (opcional)
│   └── foto.jpg
├── generate_carousel.py # script Python que monta o HTML
├── carousel.html        # preview interativo
├── export_slides.py     # script Python que exporta os PNGs
└── slides/              # output final
    ├── slide_1.png      # 1080x1350px
    ├── slide_2.png
    └── ...
```

### Exemplo de prompt

> "Cria um carrossel estilo tweet com 5 slides sobre estratégias de marketing digital. Fundo escuro, nome 'Marketing Hoje', @marketinghoje, com badge azul."

A skill vai:
1. Confirmar fundo escuro
2. Perguntar pela foto de perfil
3. Gerar 5 slides com hook → 3 insights → CTA
4. Mostrar preview pra você revisar
5. Exportar PNGs após aprovação

## Sequências de slides suportadas

A skill aplica narrativa automática conforme o número de slides:

| Tipo | Slides | Estrutura |
|---|---|---|
| **Thread padrão** | 7 | Hook → Problema → 3 insights → Deep dive → CTA |
| **Listicle** | 5–10 | Hook → itens numerados → CTA |
| **Tutorial** | 6 | Hook → Por quê → Passos 1/2/3 → CTA |

Regras universais:
- Mesmo header (avatar + nome) em todos os slides
- Mesmo background (sem alternância)
- Hook na slide 1 obrigatório
- CTA no último slide obrigatório

## Customização visual

Cores e tamanhos seguem o design system real do X:

**Modo claro:**
- Background: `#FFFFFF`
- Texto: `#0F1419`
- Muted: `#536471`
- Azul X: `#1D9BF0`

**Modo escuro:**
- Background: `#000000`
- Texto: `#E7E9EA`
- Muted: `#71767B`
- Azul X: `#1D9BF0`

Tipografia: Inter (substituto pro system font do X).

## Especificações de export

- Formato: PNG
- Dimensões: 1080×1350px (4:5, padrão Instagram carousel)
- Layout interno: 420×525px com `device_scale_factor=2.571` no Playwright (sem reflow)
- Background nunca escapa do slide (overflow controlado)

## Troubleshooting

**Foto de perfil não aparece no export?**
- Confirme que ela está em `./ASSETS/` ou `./assets/` no projeto
- A skill sempre embeda como base64 — caminhos relativos quebram

**Playwright dá erro de chromium?**
```bash
python3 -m playwright install chromium
```

**Texto cortado no slide?**
- Reduza a quantidade de texto (cada slide ≈ 12 linhas com font 19–20px)
- Use bullets curtos em vez de parágrafos

**Hook fraco?**
- Peça "refaz o slide 1" no chat — Claude itera apenas naquele slide

## Licença

MIT

## Autor

Mantido por [@valverdecicero-prog](https://github.com/valverdecicero-prog).

Contribuições e issues são bem-vindas.
