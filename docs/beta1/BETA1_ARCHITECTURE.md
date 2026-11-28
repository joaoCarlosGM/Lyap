# Arquitetura técnica Beta 1

Complementa ../ARCHITECTURE.md. Todas as escolhas são propostas de implementação até PoC.

```mermaid
flowchart TD
 A[GitHub Pages: React Vite TS] --> B[Academy / Admin / Library]
 A --> C[Workspace e labs]
 B --> D[Supabase Auth + PostgreSQL + RLS]
 C --> E[IndexedDB]
 C --> F[Web Workers: Python e solvers]
 C --> G[Three.js / MuJoCo WASM opcional]
 A --> H[WebLLM local]
 A --> I[Edge Function opcional de IA]
 I --> J[Provedor com cota gratuita]
 K[GitHub Actions] --> A
 K --> L[Releases: PDFs e materiais]
```

## Organização
apps/web; packages/ui, contracts, academic-engine, math-engine, code-runtime, control-engine, robot-modeler, physics-engine, ai-tutor; content/curriculum, experiments, projects; supabase/migrations, functions, tests; tests/e2e; docs/beta1. TS strict, lockfile, módulos desacoplados e sem dependências cíclicas. Vite base /Lyap/; hash routing para Pages; configurar redirect OAuth com URL real.

## Contratos mínimos
CatalogModule {id,levelId,title,status,version,requiredCompetencies,grants}; Lesson {id,moduleId,version,markdown,assets}; Capability {id,labId,requirements,mode}; Project {id,ownerId,schemaVersion,kind,payload}; SimulationRequest {modelVersion,parametersSI,initialState,input,solver,stepSeconds,durationSeconds,seed}; SimulationResult {time,signals,units,metrics,warnings,solverVersion}. Validar schemas e limites na importação. Mensagens worker: start/cancel/progress/result/error com requestId. Nunca executar código no thread principal.

## Supabase
Tabelas: profiles, user_roles, learning_paths, enrollments, levels, modules, module_versions, lessons, competencies, competency_dependencies, lesson_progress, assessments, assessment_attempts, student_competencies, lab_capabilities, unlock_requirements, student_unlocks, projects, project_versions, academic_events, materials. Gabaritos separados em schema privado. UUID para usuários e projetos; IDs de catálogo estáveis; FK, unique, timestamps UTC. Índices por user_id, module_id e versão. RLS por dono ou atribuição; permissões de publicação verificadas em RPC; funções privilegiadas com search_path fixo e grants mínimos. Não confiar em papel enviado pelo cliente. Bootstrap de admin fora da UI via operação autenticada do mantenedor.

## Publicação e fonte de verdade
Git fornece seed curricular versionado e materiais públicos; Supabase é fonte de catálogo publicado em operação. Rascunho DB → revisão → validação → snapshot imutável → publicação. PDF precisa existir e corresponder à versão antes de publicar. Exportação de conteúdo para Git por workflow autorizado/revisão humana, sem token no cliente. Idempotência por ID/versão e hash; conflitos não sobrescrevem automaticamente. Conteúdo inicial pode ser gerado no CI via Pandoc/LaTeX; conteúdo admin usa PDF anexado revisado ou pipeline autorizado. Bundle estático inclui fallback público marcado com versão, nunca permissões locais como oficiais.

## Segurança de execução
Python em worker sem credenciais, idealmente sandbox em origem separada sem acesso ao armazenamento de auth; worker sozinho não é fronteira de segurança. Bloquear rede arbitrária quando possível por CSP/origem; se não for possível isolar código livre, não executar junto ao contexto autenticado. Limitar arquivos, runtime e memória de forma verificável; terminate como fallback. Sanitizar Markdown, links, SVG e uploads; impedir XSS. Edge IA recebe JWT, verifica usuário e quota, sem acesso a segredos do projeto. Sem execução de comandos do SO.

## Ambientes e deploy
Dev local Supabase CLI/Docker; produção free separada. Variáveis públicas VITE_SUPABASE_URL e chave publishable/anon; segredos apenas no servidor. CI valida lint/typecheck/test/build/DAG e assets, gera PDFs e publica Pages somente após gates. Backup lógico seguro de banco e Storage; testar restore local. Rollback de frontend por release anterior; migrações forward-fix, não apagar dados.


## Documentos relacionados
[Escopo](BETA1_SCOPE.md) · [Roadmap](BETA1_ROADMAP.md) · [Homologação](BETA1_HOMOLOGATION.md)

## Paridade e ambiente local obrigatório
Adotar [contrato WSL](BETA1_LOCAL_WSL.md), [homologação imersiva](BETA1_IMMERSIVE_HOMOLOGATION.md) e [promoção](BETA1_ENVIRONMENT_PROMOTION.md). Instância Supabase local real com fixtures persistentes, mesma aplicação e mesmas migrations de produção. Seleção explícita por ambiente, sem fallback remoto nem reset automático.
