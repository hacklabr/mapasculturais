# Deviations — R10: Configuração de fases — datas e recurso

> Registro de desvios da rodada. Cada entrada: tripla factual (planejado → implementado → motivo nas palavras de quem decidiu) + link do documento de referência atualizado. Criado em 2026-12-10; fechado na reconciliação.

## 1. Valor usado ao limpar a referência da fase de recurso (tarefa #176)

- **Planned:** `deleteAppealPhase` chama `setAppealPhaseRef(null)` depois da exclusão bem-sucedida (design.md, seção 2.5).
- **Implemented:** `setAppealPhaseRef(undefined)` — mesmo ponto e mesmo efeito nos leitores (todos tratam `undefined` como "sem recurso").
- **Reason (palavras da revisão de código):** "`appealPhase` é metadado do tipo `entity`: `populate()` nunca grava `null`, então a linha de base 'sem recurso' é a ausência de valor; com `null`, o próximo autosave de qualquer campo da fase passaria a enviar `appealPhase: null` — inofensivo no servidor, mas ruído em toda requisição".
- **Decision registered at:** revisão de código da tarefa #176 (2026-12-11), acolhida no PR único #181.
- **Reference document updated:** `docs/rounds/R10-2026-12-configuracao-fases-datas-recurso/design.md` (seção 2.5) — 2026-12-11.

## 2. Estilo do bloco "Datas": sobrescrita com escopo da base do accordion (tarefa #177)

- **Planned:** `style.css` local mínimo, sem sobrescrita da base do `mc-accordion`; header e conteúdo limitados a `size(870)`, "igual aos accordions já existentes na página" (design.md, seção 2.6).
- **Implemented:** sobrescrita com escopo no `style.css` do bloco, espelhando os accordions vizinhos (Selos certificadores, Termo de execução): largura total, fundo transparente, linha fina no cabeçalho e coluna de 7.75rem para o rótulo Expandir/Diminuir. O arquivo da base segue intocado.
- **Reason (palavras da revisão de código):** "o bloco seria o único accordion da página usando a base sem sobrescrita: 870px com uma faixa cinza à direita, desalinhado das linhas abaixo, e o rótulo 'Diminuir/Expandir' com a seta numa coluna de 30px; os quatro accordions vizinhos sobrescrevem a base".
- **Decision registered at:** revisão de código da tarefa #177 (2026-12-11), acolhida no PR único #181; a conferir em tela no passo R5 do teste final.
- **Reference document updated:** `docs/rounds/R10-2026-12-configuracao-fases-datas-recurso/design.md` (seção 2.6) — 2026-12-11.
