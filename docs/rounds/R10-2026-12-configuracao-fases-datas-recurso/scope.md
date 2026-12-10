# Scope — R10: Configuração de fases — datas e recurso

> Editável dentro da rodada; imutável após o fechamento. Épico #167 (variante Condensed). Briefing: `mini-briefing.md` (aprovado em 2026-12-10).

## Requisitos introducidos

- **RF-A37** — Organização da tela de Configuração de fases: bloco de datas no topo (fase, publicação e recurso quando ativo), ativação de recurso por checkbox e seções internas recolhíveis com Expandir/Diminuir.
- **CA-22 a CA-27** — critérios de aceite de RF-A37 (os seis da demanda original).
- **Jornada J8** (montagem do edital), passo 3 — descreve a nova organização da aba em `docs/reference/jornadas.md`.

## Requisitos alterados

- **RF-A15 / J4** (fase de recurso) — **antes:** na configuração, o gestor cria a fase de recurso pelo botão "Adicionar recurso", dentro do corpo da fase de avaliação ou da publicação final. **agora:** pela checkbox do bloco de datas (marcar = criar; desmarcar = confirmar e excluir). O endpoint `POST(opportunity.createAppealPhase)` e o fluxo do proponente não mudam.
- **RF-A31** (termo de execução) — **antes:** seção "Termo de execução" no corpo da fase final, depois de status, publicação, recurso e selos. **agora:** continua no corpo da fase final, abaixo do bloco de datas; toggle e campos inalterados (muda apenas a posição relativa, porque a configuração de publicação sobe para o bloco de datas).

## Descontinuados

- Botão "Adicionar recurso" na aba de configuração (substituído pela checkbox do bloco de datas).
- Campos de data do recurso dentro dos accordions "Recurso" e "Resposta do recurso" (sobem para o bloco de datas; os títulos mantêm o resumo das datas).

## Fora de escopo da rodada

1. Comportamento da aba "Inscrições e Resultados" (usa o mesmo componente de recurso — não muda).
2. Mini-cards recolhidos da lista de fases (recurso e termo de execução), salvo ajuste mínimo de sincronização que a mudança de datas/recurso exigir.
3. Refatoração ampla, mudança de schema ou de API; regras de negócio de sincronização e de validação de datas entre fases; API de criação/exclusão do recurso.
4. Tema BaseV1.
