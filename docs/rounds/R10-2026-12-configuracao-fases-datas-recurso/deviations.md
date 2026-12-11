# Deviations — R10: Configuração de fases — datas e recurso

> Registro de desvios da rodada. Cada entrada: tripla factual (planejado → implementado → motivo nas palavras de quem decidiu) + link do documento de referência atualizado. Criado em 2026-12-10; fechado na reconciliação.

## 1. Valor usado ao limpar a referência da fase de recurso (tarefa #176)

- **Planejado (Planned):** `deleteAppealPhase` chama `setAppealPhaseRef(null)` depois da exclusão bem-sucedida (design.md, seção 2.5).
- **Implementado (Implemented):** `setAppealPhaseRef(undefined)` — mesmo ponto e mesmo efeito nos leitores (todos tratam `undefined` como "sem recurso").
- **Motivo (Reason — palavras da revisão de código):** "`appealPhase` é metadado do tipo `entity`: `populate()` nunca grava `null`, então a linha de base 'sem recurso' é a ausência de valor; com `null`, o próximo autosave de qualquer campo da fase passaria a enviar `appealPhase: null` — inofensivo no servidor, mas ruído em toda requisição".
- **Decisão registrada em (Decision registered at):** revisão de código da tarefa #176 (2026-12-11), acolhida no PR único #181.
- **Documento de referência atualizado (Reference document updated):** `docs/rounds/R10-2026-12-configuracao-fases-datas-recurso/design.md` (seção 2.5) — 2026-12-11.
