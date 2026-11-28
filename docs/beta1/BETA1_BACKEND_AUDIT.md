# Auditoria obrigatória de backend e regressão

## Objetivo
Toda alteração de código, schema, RLS, Auth, Storage, RPC, Edge Function, avaliação, desbloqueio, contratos, dependências ou configuração deve atravessar auditoria reproduzível. Frontend também executa gate backend já disponível para impedir regressões indiretas. Docs-only pode usar validação documental explícita sem simular execução de backend. Antes de B1-02, gates de infraestrutura e contratos; depois, suíte backend real obrigatória, ampliada a cada entrega. Não confundir auditoria de alterações do software com log de operações do usuário: ambos são exigidos.

## Comandos WSL
- npm run lyap:test:backend — testes de DB/API/Auth/RLS/RPC/Storage/Edge aplicáveis.
- npm run lyap:audit — lint, typecheck, unitários, backend real, regressão científica, E2E/visual disponíveis, segurança, build e relatório.
- npm run lyap:homolog — auditoria completa + jornadas imersivas; revisão humana permanece pendente até aprovada.
- npm run lyap:review — agrega evidências e resultados visuais/funcionais.
Scripts falham com exit code !=0 quando gate obrigatório falha, não executado ou bloqueado. Não usar || true para esconder erros. Testes manuais recebem status PENDING_REVIEW. Todos os comandos são contratos a implementar, não scripts já existentes.

## Isolamento
Instância Supabase de teste dedicada, project_id/portas/volumes exclusivos e guardas de loopback; usar migrations reais, fixtures sintéticas determinísticas e JWT de Auth real para operações de teste. Service role apenas bootstrap/setup, nunca para mascarar RLS nos assertions. Validar identidade da instância antes de reset, cleanup ou seed; proibir cloud e banco manual. Capturar logs sanitizados, teardown somente de recursos próprios, preservar banco manual. Teste paralelo somente com isolamento por execução. Edge IA externa desativada por padrão; testar limites com adaptador controlado separado de aceite real, sem pagar.

## Matriz mínima (BA)
| ID | Área | Verificação obrigatória quando implementada |
|---|---|---|
| BA01 | Migrations | bootstrap vazio e upgrade da versão anterior com registros e arquivos preservados; constraints, índices, FKs, schema esperado e drift |
| BA02 | Auth | login/logout, sessão inválida/expirada, refresh, usuário desativado, MFA/AAL2 admin |
| BA03 | RLS | anon/aluno A/aluno B/autor/revisor/admin: select/insert/update/delete e acesso direto a API; cross-tenant e propriedade negados |
| BA04 | Papéis | autoelevação, falsificação de user_id/role, RPC privilegiada sem autorização, grants e search_path seguros |
| BA05 | Admin | criar aluno/matrícula/módulo/aula/atividade, revisão/publicação/arquivo, versão imutável e auditoria; transação e rollback em falha |
| BA06 | Catálogo/DAG | 96 IDs, ciclo, referência ausente, M097, mudança de versão, visibilidade publicada vs rascunho |
| BA07 | Avaliações | gabaritos privados, 79/80, critério crítico, retentativa, replay, concorrência, falsificação de nota, avaliação prática por evidência verificável ou revisão humana |
| BA08 | Competências | gate no backend, pré-requisitos múltiplos, concessão transacional/idempotente, deep link e alteração client-side não concedem acesso |
| BA09 | Storage | buckets/policies, upload permitido, MIME/tamanho, path traversal, URLs assinadas, leitura indevida, vínculo à versão |
| BA10 | Projetos | CRUD por dono, importação inválida, versões, concorrência e persistência após restart |
| BA11 | Edge/IA | JWT, quota por usuário/global, timeout, consentimento, dados mínimos, falha/fallback e ausência de segredos |
| BA12 | Integridade | eventos de auditoria com ator/ação/recurso/versão/data, alteração direta não autorizada negada; sem senha/token/gabarito em logs |
| BA13 | Resiliência | indisponibilidade de DB/API, transações atômicas, retry idempotente, backup/restore local com Storage |
| BA14 | Supply chain | lockfile, scan de secrets, dependências vulneráveis com severidade e decisão; sem exposição de service role no bundle |
| BA15 | Paridade | contrato API/schema, tipos gerados sincronizados, build público sem fixture/loopback/segredo; configuração local/cloud sem mudança de negócio |
| BA16 | Bancada admin | acesso técnico apenas papel autorizado e MFA; eventos auditados; preview não altera competência do aluno; estudante não acessa bancada |
| BA17 | PID e simulação | submissão de parâmetros e versão do solver, validação de métricas independente do cliente ou revisão humana; testes analíticos/numericos, saturação, anti-windup, exportação e persistência |

Ferramentas candidatas: pgTAP/Supabase CLI para SQL, Vitest para serviços/contratos, cliente Supabase com sessões reais para integração, Playwright para E2E. Testes negativos devem confirmar ausência de alteração/retorno indevido, não depender exclusivamente de status HTTP (RLS pode retornar lista vazia). Cobertura de cenários críticos é obrigatória; cobertura percentual não substitui assertions. Meta inicial proposta de 80% branches para módulos críticos testáveis, calibrar e documentar sem reduzir cobertura para ocultar falhas.

## Auditoria de alteração
PR registra arquivos, riscos, impacto em dados/API/permissões, migrations e plano de rollback/forward-fix. Comparar schema esperado, diff de políticas e grants; testar migração de banco com dados existentes e preservar histórico. Atualizar testes junto com feature/fix; reproduzir bug antes da correção quando possível. Proibir apagar/skip de teste ou mudar expectativa sem justificativa e revisão. Evidências em artifacts/audit/{run-id}/: resumo JSON, JUnit, schema diff, logs sanitizados, relatório visual/E2E associado; SHA, versões, cenário, esperado/obtido, duração e PASS/FAIL/BLOCKED/PENDING. Somente evidências sanitizadas versionadas.

## CI / gate de merge
Criar workflow .github/workflows/beta1-audit.yml em B1-01, evoluir backend em B1-02. Executar em pull_request e push main, com permissões mínimas, actions fixadas, concorrência e timeout; sem segredos de produção em PR. Checks nomeados lyap-quality, lyap-backend-audit, lyap-scientific, lyap-visual, lyap-build, lyap-audit-gate conforme ativação. Gate agregador verifica status real, incluindo skips inesperados; branches protegidas/ruleset com checks obrigatórios e revisão do mantenedor quando disponível, configurar apenas com autorização e confirmar configuração. Não afirmar proteção ativa sem verificação. Se plano/permissão impedir enforcement, bloquear merge por procedimento manual e registrar limitação. CI não executa deploy nem migrations remotas automaticamente. Falha crítica ou gate obrigatório ausente impede merge/release. Publicação exige auditoria do mesmo SHA, homologação e aprovação humana.

## Auditoria operacional
Eventos administrativos append-only para clientes comuns, restrição de leitura e escrita, retenção definida, sem segredo ou PII desnecessária; registrar publicação, matrícula, alteração de papel, correção, concessão, bancada técnica e arquivamento. Auditoria não é imutabilidade absoluta contra administrador do banco; proteção e backup conforme threat model. Acesso técnico admin não concede competências acadêmicas nem permite atuar como outro usuário sem fluxo explicitamente autorizado.

