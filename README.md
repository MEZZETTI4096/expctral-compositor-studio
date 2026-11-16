# Expctral Compositor (build)

Linha do tempo da Expctral para compor efeitos do Prism Studio, com reprodução determinística em WebGPU.

**No ar:** https://mezzetti4096.github.io/expctral-compositor-studio/

Este repositório guarda só o build estático publicado no GitHub Pages. O código-fonte não está aqui.

## O que dá para fazer

- Montar a cena: objetos, câmera e luz, com hierarquia e visibilidade.
- Animar posição, rotação, escala e opacidade com chaves (step, linear, bezier e hermite).
- Importar efeitos do Prism Studio (`.exp`): há dois exemplos na barra de cima.
- Exportar o código TypeScript da composição e um flipbook em PNG.

Precisa de um navegador com WebGPU (Chrome ou Edge atualizados).

## Terceiros

O runtime do Prism (`assets/prism-viewer-*.js`) inclui o [three.js](https://github.com/mrdoob/three.js), licença MIT, Copyright © 2010-2026 three.js authors.
