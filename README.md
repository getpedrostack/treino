# PWR / PEDRO

Planejador de treino adaptativo (powerlifting, hipertrofia e HYROX), feito como app web instalável (PWA) num arquivo só.

- `index.html`: o app inteiro (telas, regras de treino, planejador, registro).
- `sw.js`: service worker, para o app abrir sem internet e se atualizar sozinho.
- `manifest.webmanifest` e ícones: instalação no celular.

Os dados (cargas, séries, prontidão, histórico) ficam só no aparelho, no armazenamento local do navegador. Use o backup em Ajustes antes de trocar de aparelho.

## Publicar uma versão nova

1. Mude `PWR_BUILD` e acrescente a entrada em `PWR_CHANGELOG` no `index.html`.
2. Mude `CACHE_VERSION` no `sw.js` (ex.: `v27.4` → `v27.5`), senão o app instalado continua com a versão antiga.
3. Envie para a branch `main`: o GitHub Pages publica e o app instalado se atualiza na próxima abertura.

A versão e o histórico de mudanças aparecem em Ajustes → Versão.
