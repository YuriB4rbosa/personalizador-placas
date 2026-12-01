# Personalizador de placas de homenagem

Protótipo de personalização visual para placas de homenagem em aço inoxidável, pensado para lojas Nuvemshop.

**Demo:** https://yurib4rbosa.github.io/personalizador-placas/

## O que faz

- **Variantes por medida** (10×15, 15×20, 20×30 cm), cada uma com limite rígido de caracteres
- **Auto-fit de fonte**: reduz o tamanho da letra até o texto caber na área de gravação, respeitando um tamanho mínimo legível; se não couber, bloqueia e avisa
- **Galerias** de estojos, bordas e textos prontos por tema
- **Upload de logotipo** (PNG, JPG ou SVG) com prévia em tempo real
- **Arquivo de produção**: gera um SVG vetorial em escala real (mm), só com a camada de gravação e a linha de corte

## Tecnologias

HTML, CSS e JavaScript puro, sem dependências. A prévia é desenhada em SVG, e a quebra de linha e o ajuste de fonte são calculados com `CanvasRenderingContext2D.measureText`.

## Como rodar

Abra o `index.html` no navegador.
