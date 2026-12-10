# Site da nutricionista Daniela Klein

Site institucional, agendamento online e painel administrativo para uma nutricionista.

- **Base técnica:** mesma stack do projeto Áurea Head Spa (`clinica-aurea`): Laravel 13, PHP 8.4, Blade + Tailwind 4 + Alpine.js, MySQL na Hostinger.
- **Plano:** [docs/PLANO.md](docs/PLANO.md) (versão editável: https://claude.ai/artifact/2T8L9JJAKZZ3FqhaqkvPPm)
- **Protótipo navegável:** abra `prototipo/index.html` no navegador (dados de exemplo, nada é salvo).
- **Status:** protótipo **v0.1 pronto para avaliação da cliente** (09/12/2026). Link público: https://sandromachiniski-se.github.io/Site-Nutri/prototipo/

## Decisões tomadas (01/12/2026)

- Uma nutricionista só (agenda única).
- Mesma stack e hospedagem do Áurea (Hostinger).
- Ela organiza tudo hoje em planilhas Excel: o prontuário fica no site, com importação e exportação de Excel.

## Próximo passo

Fase 1: trazer o código do `clinica-aurea` para este repositório, trocar identidade visual e textos, e adaptar serviços, agendamento (presencial/online), pacientes e financeiro.

## Paleta de cores (definida em 07/12/2026)

Tons de abacate: `#0E2010` (texto e fundos escuros), `#253C1B`, `#3E5B2E` (cor principal, botões), `#5B7F49`, `#83A56D` (principal no modo escuro), `#E5EDDE` (fundos suaves). Acento: marrom do caroço `#8A4A2A`.

## Layout de referência (07/12/2026)

A página inicial segue o template em [docs/referencias/template-home.png](docs/referencias/template-home.png): hero verde-escuro com foto, cards de serviços, seção Sobre com foto e lista, depoimentos e rodapé verde. As fotos do protótipo foram recortadas do template e são provisórias.
