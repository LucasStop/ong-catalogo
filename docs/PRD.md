# PRD — Adote um Vira Lata: Catálogo

Catálogo público em Next.js da ONG Adote um Vira Lata, consumindo a API do `ong-painel`.

## Problem Statement
Interessados em adotar dependem de conversas soltas e postagens dispersas para conhecer os animais disponíveis na ONG.

## Solution
Site público em Next.js que consome a API do `ong-painel` para exibir lista e página individual de cada animal aprovado pela coordenação, com botão de interesse por WhatsApp.

## User Stories
Cada história tem critério de aceite, que vira teste (ver [TESTING.md](TESTING.md), seção Rastreabilidade).
Se a história envolve tela, ela aparece em [../design/telas.md](../design/telas.md).

| ID | História | Critério de aceite (dado / quando / então) |
|---|---|---|
| US-01 | Como <papel>, quero <ação>, para <benefício> | Dado <contexto>, quando <ação>, então <resultado> |

## Implementation Decisions
- Plataforma e stack: Next.js, TypeScript, API do `ong-painel`
- Partes do sistema: ver [ARCHITECTURE.md](ARCHITECTURE.md).
- Decisões técnicas e de produto: ver [decisoes.md](decisoes.md).

## Design Decisions
- Design system: [../DESIGN.md](../DESIGN.md). Telas e aprovação: [../design/telas.md](../design/telas.md).
- <PREENCHER: decisões de experiência: plataforma, tema claro/escuro, idiomas>

## Testing Decisions
- Estratégia e matriz por parte: [TESTING.md](TESTING.md).
- <PREENCHER: o que torna um bom teste aqui, módulos que merecem teste mais pesado>

## Out of Scope
- Filtros por porte e idade (v2), página de animal compartilhável nas redes (v2), gestão interna e dados de adotantes (repo irmão `ong-painel`).

## Further Notes
- Marcos: Semana 5 (catálogo público no ar), Semana 9 (entrega e treinamento da equipe). Pronto quando: catálogo público no ar, painel de cadastro e doação por Pix em uso pela ONG.
