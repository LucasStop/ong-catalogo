# Adote um Vira Lata — Catálogo público: brief

## Objetivo
Site público em Next.js com lista e página individual dos animais da ONG Adote um Vira Lata, consumindo a API do painel (repo irmão `ong-painel`).

## Stack
Next.js, TypeScript, consumindo a API do `ong-painel`.

## Escopo do MVP
- Lista e página de cada animal com fotos, história e botão de interesse por WhatsApp
- Visitantes veem o catálogo sem conta e só precisam se identificar para falar com a ONG

## Depois (v2)
- Filtros por porte e idade
- Página de animal compartilhável nas redes

## Decisões já tomadas
- O catálogo em Next.js consome a API do painel em Laravel (repo irmão `ong-painel`).
- Dados de adotantes ficam só no painel, nunca no catálogo público.
- A ONG decide o que é público: nada vai ao ar sem a coordenação aprovar o cadastro do animal.
- Visitantes veem o catálogo sem conta; só precisam se identificar para falar com a ONG.

## Marcos
- Semana 5: catálogo público no ar.
- Semana 9: entrega e treinamento da equipe.

## Definição de pronto
- Catálogo público no ar, painel de cadastro e doação por Pix em uso pela ONG.
