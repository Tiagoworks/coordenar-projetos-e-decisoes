# Auditoria, regressão e melhoria de skills

**Quando usar:** retrospectiva técnica, diagnóstico de falhas recorrentes de agentes ou auditoria/evolução controlada de skills.

Diagnostique defeitos recorrentes na execução de agentes, valide ajustes com bateria controlada antes e depois e mantenha o pacote de skills enxuto sem regressões.

## Quando abrir uma revisão de skill

Abra uma auditoria de skill apenas diante de evidência concreta de defeito sistêmico:

- A mesma falha, retrabalho ou ativação incorreta se repete em `>= 2` sessões independentes.
- Duas skills competem pelo mesmo pedido e injetam instruções conflitantes no prompt.
- Uma referência contextual carrega cedo demais e infla a janela sem contribuir para a resposta.
- Ocorre falha de segurança, vazamento de formato, violação de licença ou regressão de comportamento já corrigido.

Não edite uma skill para acomodar preferência pontual de uma única conversa, contornar instabilidade momentânea de API/ferramenta externa ou cobrir exceções raras que só aumentam ruído.

## Protocolo em 4 passos

1. **Reprodução isolada:** registre o prompt exato que disparou o problema, qual skill foi ativada, quais arquivos em `references/` foram carregados e o desvio concreto na saída.
2. **Isolamento de camada:** localize onde está a causa real (roteamento em `description`/`triggers`, regra geral no `SKILL.md`, detalhe técnico em `references/` ou ausência de portão de verificação antes da entrega).
3. **Bateria controlada (antes e depois):** monte uma suíte fixa com 3 blocos curtos: casos positivos (devem ativar e resolver), anti-triggers (não devem ativar) e casos de borda ambíguos. Rode antes da edição, proponha a mudança mínima e reexecute os mesmos 3 blocos após aprovação.
4. **Critério binário de aprovação e trava de confirmação:** aceite a alteração somente quando o defeito original desaparecer com **zero regressão** nos casos que já passavam. Exija confirmação humana explícita antes de aplicar edições definitivas em arquivos de outras skills.

## Diagnóstico rápido por camada

| Camada afetada | Defeito verificado | Correção cirúrgica |
| :--- | :--- | :--- |
| Frontmatter (`description` / `triggers`) | Falso positivo ou falso negativo na ativação | Ajustar escopo positivo, regra "Não acione para..." e lista inline `triggers: [...]` |
| Fronteira entre skills | Colisão de escopo entre duas skills do catálogo | Explicitar exclusão mútua nas duas skills e atualizar `references/indice-de-roteamento-de-skills.md` |
| Corpo do `SKILL.md` | Instruções longas diluindo regras essenciais | Manter só o orquestrador no `SKILL.md` e mover detalhes para `references/` sob demanda |
| Verificação de saída | Erro técnico ou de formato só percebido após entrega | Incluir portão objetivo de checagem antes de encerrar a resposta |
| Regressão em nova versão | Bug já corrigido volta a ocorrer após atualização | Incorporar o prompt que falhou na suíte fixa de regressão da skill |

## Ficha curta de auditoria

- **Prompt de referência:** resumo em 1 linha do pedido que reproduz o problema.
- **Esperado vs. obtido:** diferença factual entre o comportamento esperado e a saída gerada.
- **Camada da falha:** frontmatter, fronteira entre skills, corpo do `SKILL.md`, referência ou verificação.
- **Alteração mínima:** arquivo exato e mudança cirúrgica aplicada.
- **Evidência pós-ajuste:** resultado da bateria nos 3 blocos (positivos, anti-triggers e bordas) confirmando 0 regressão.
