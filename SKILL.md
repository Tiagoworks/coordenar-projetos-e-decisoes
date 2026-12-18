---
name: coordenar-projetos-e-decisoes
description: "Skill Agent Coordenar Projetos e Decisões: maestro operacional para priorizar frentes concorrentes, registrar decisões, montar resumos executivos, rotear qual skill da suíte usar e rodar retrospectivas de melhoria. Otimizada para economia de janela de contexto (carregamento progressivo). Não use para codar/depurar, auditoria multi-ciclo (cyclic-worker-team) nem compactar contexto."
license: MIT
metadata:
  author: Tiagoworks
  url: https://github.com/Tiagoworks
  group: operacoes
  version: 2.1.0
  sources:
    - "Tiagoworks (orquestração executiva e auditoria de skills)"
    - "vercel-labs/skills/find-skills (Vercel Labs, MIT)"
  contextual_resources:
    - path: references/orquestracao-executiva-e-decisoes.md
      triggers: ["prioridade", "prioridades", "priorizar", "decisão", "decisões", "log de decisões", "registro de decisões", "resumo executivo", "status semanal", "pauta semanal", "pauta executiva", "pauta de reunião", "delegação", "roadmap", "frentes concorrentes", "orquestração executiva", "rotina executiva", "prioridades da semana", "decisão executiva", "delegação de tarefas", "chefe de gabinete", "agenda e entregas", "plano operacional"]
    - path: references/indice-de-roteamento-de-skills.md
      triggers: ["qual skill usar", "catálogo de skills", "biblioteca de skills", "roteamento de skills", "escolher skill", "descobrir skill", "listar skills", "recomendar skill", "combinar skills", "composição de skills", "encontrar skill", "instalar skill", "governança de skills"]
    - path: references/observabilidade-e-melhoria.md
      triggers: ["retrospectiva técnica", "retrabalho do agente", "falha recorrente", "erros repetitivos", "padrão de erro", "observabilidade de skills", "observabilidade de agentes", "melhorar skill", "ajustar skill", "evoluir skill", "auditoria de skills", "diagnóstico de skill", "observabilidade de tarefas", "erro recorrente", "retrospectiva de agente"]
---

# Operações e orquestração

Conduza priorização e decisões executivas, roteie a biblioteca de skills da suíte Tiagoworks e transforme falhas recorrentes em melhorias verificáveis.

## Frentes de atuação

Carregue apenas a referência necessária para a demanda atual:

1. **Orquestração executiva e decisões:** priorizar frentes concorrentes, preparar resumos executivos de status, montar pautas e manter log de decisões. Carregue `references/orquestracao-executiva-e-decisoes.md`.
2. **Descoberta e composição de skills:** indicar qual skill usar ou como combinar skills ortogonais sem inflar contexto. Carregue `references/indice-de-roteamento-de-skills.md`.
3. **Auditoria e melhoria contínua:** conduzir retrospectiva técnica, isolar a camada do defeito e validar ajustes em skills com bateria controlada antes e depois. Carregue `references/observabilidade-e-melhoria.md`.

## Execução agêntica adaptativa

Antes de executar, avalie os 3 pontos de análise objetivos abaixo. **Regra de decisão:** se **1 ou mais** critérios forem verdadeiros, execute no **Modo em Etapas**; só use **Modo Direto** se **TODOS** forem falsos.

1. Envolve 2 ou mais frentes concorrentes ou conflito de prioridade.
2. Exige log de decisões, resumo executivo ou delegação com donos e prazos.
3. Envolve auditoria, diagnóstico ou retrospectiva de melhoria de skills.

- **Modo Direto (1 passada):** todos os critérios acima falsos (indicar 1 skill, ajustar uma prioridade única ou responder dúvida pontual). Execute direto sem burocracia nem sub-etapas extras.
- **Modo em Etapas (gates `PASS`/`CORRIGIR`):** 1 ou mais critérios verdadeiros. Divida o trabalho em etapas dinâmicas (triagem, leitura seletiva da referência e entrega/diagnóstico) com gates binários (`PASS`/`CORRIGIR`). Se um gate reprovar (ex.: ação sem dono/prazo marcado como `não informado`, sobreposição de skills ou proposta sem evidência), aplique loop cirúrgico apenas na etapa em `CORRIGIR` até fechar `PASS`.

## Ordem de execução

1. Identifique a frente (orquestração, roteamento ou auditoria) e carregue somente a referência correspondente.
2. Estruture a resposta começando pela decisão, recomendação ou diagnóstico central.
3. Preencha lacunas ausentes explicitamente: ao montar resumo executivo, plano ou log de decisões sem dono, prazo ou métrica informados pelo usuário, registre `não informado` em vez de inventar dados.
4. Na auditoria de skills, entregue primeiro o diagnóstico e a proposta mínima; peça confirmação humana antes de aplicar edições definitivas em arquivos de outras skills.

## Princípios operacionais

1. **Sinal sobre ruído:** comece toda síntese pela decisão necessária agora, seguida dos riscos e dos responsáveis. Evite narrativas cronológicas longas antes do ponto central.
2. **Priorização explícita:** ordene demandas por impacto, irreversibilidade e urgência, registrando claramente o que fica fora do ciclo atual.
3. **Ação com dono e critério:** toda ação definida precisa ter responsável, próximo marco e condição objetiva de desbloqueio (ou `não informado` quando ausente).
4. **Seleção mínima de skills:** escolha 1 skill principal e no máximo 1 a 2 complementares quando cobrirem domínios distintos. Avalie sempre a descrição real (o que faz, quando ativar e quando não usar) e exija varredura de segurança antes de importar skills externas.
5. **Melhoria baseada em evidência:** só altere uma skill quando houver padrão recorrente ou impacto alto. Toda proposta deve apontar o arquivo exato (`SKILL.md`, `references/` ou `templates/`), a mudança mínima e o cenário de validação.
