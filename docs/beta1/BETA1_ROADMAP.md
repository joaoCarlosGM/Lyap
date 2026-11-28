# Roadmap de implementação — Beta 1

| ID | Entrega | Dependências | Gate |
|---|---|---|---|
| B1-00 | inventário, docs, escopo | — | baseline e concepts identificados |
| B1-01 | monorepo, tokens, CI | 00 | build local/Pages |
| B1-02 | Supabase/Auth/RLS | 01 | T02–04 |
| B1-03 | dashboard/nav | 01,02 | T17 |
| B1-04 | admin | 02,03 | T05 |
| B1-05 | catálogo 96/DAG | 02,04 | T01 |
| B1-06 | competências/gates | 05 | T07–08 |
| B1-07 | aula/biblioteca | 04,05 | T06 |
| B1-08 | Math | 01,06,07 | T09–10 |
| B1-09 | Code | 01,06,07 | T11 |
| B1-10 | Control | 08,09 | T12 |
| B1-11 | Studio | 08,09 | T13 |
| B1-12 | AI | 07–11 | T16 |
| B1-13 | projetos | 10,11 | T14–15 |
| B1-14 | conteúdo 18 módulos | 05–11 | T22 |
| B1-15 | landing/login funcional | 03 | T02,17 |
| B1-16 | homologação/publicação | todas | T01–22 e aprovação |

Produção de conteúdo pode começar paralelamente após contratos. Primeiro entregar fatia vertical M001 (aula, avaliação, gate, plot), depois expandir. Não esperar 18 módulos para testar integração.

## Procedimento Codex
Para cada entrega: ler AGENTS e docs; inventariar branch e arquivos; criar branch feature/beta1-b1-XX; registrar plano e critérios; implementar menor incremento real; rodar testes; documentar resultados e limitações em evidências/B1-XX.md; revisar diff e abrir PR; merge somente após aprovação. Não executar deploy/migrations remotas automaticamente. Não mudar identidade visual, licenças ou escopo sem ADR. Não marcar PASS sem execução. Se bloqueado, preservar trabalho e informar motivo.

## PoCs prioritárias
Pyodide com bibliotecas e isolamento; React Flow + solver; MuJoCo WASM no Pages; WebLLM em hardware representativo; publicação administrativa e PDF; OAuth e RLS. Dependências incompatíveis exigem alternativa documentada, não mock.


## Documentos relacionados
[Escopo](BETA1_SCOPE.md) · [Roadmap](BETA1_ROADMAP.md) · [Homologação](BETA1_HOMOLOGATION.md)

## Gates operacionais adicionais
B1-01: setup WSL, comandos e readiness inicial; B1-02: Supabase real, seed idempotente, MFA admin e instância E2E isolada; B1-04/05/06/07: fluxo admin cria atividade/conteúdo e aluno conclui com gate real; B1-16: IH01–IH09 e revisão manual. Consultar [WSL](BETA1_LOCAL_WSL.md), [homologação imersiva](BETA1_IMMERSIVE_HOMOLOGATION.md) e [promoção](BETA1_ENVIRONMENT_PROMOTION.md). Não adiar a infraestrutura de testes até o final.

## Refinamento obrigatório B1-01 e gates contínuos
Seguir [plano mestre](BETA1_IMPLEMENTATION_MASTER_PLAN.md) para subetapas A–D. B1-01 inclui CI inicial e visual; B1-02 ativa auditoria backend real conforme [contrato BA](BETA1_BACKEND_AUDIT.md). Cada entrega amplia gates sem remover regressões anteriores. B1-16 exige todos os BA aplicáveis e V01–V07, além de IH e H existentes.

