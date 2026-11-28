# Arquitetura de software — baseline V2.0

## Objetivo e limites
Ambiente integrado de aprendizagem, modelagem, simulação e pesquisa. Acesso público à teoria e PDFs; autenticação para persistência, avaliações e laboratórios livres. Browser-first, sem servidor de simulação permanente. Código aberto; proposta Apache-2.0 para código e CC BY 4.0 para materiais originais, sujeita à decisão final e licenças de terceiros.

## Componentes
```mermaid
flowchart TD
 U[Visitante ou estudante] --> W[React Vite TypeScript]
 A[Administrador ou autor] --> W
 W --> C[Catálogo e grafo]
 W --> L[Laboratórios]
 W --> S[Supabase Auth / PostgreSQL / Storage]
 L --> P[Workers: Pyodide / WASM / MuJoCo]
 W --> T[Tutor local WebLLM]
 W --> E[Edge Function de IA opcional]
 E --> M[Provedor externo]
 G[GitHub Actions] --> H[GitHub Pages: frontend e conteúdo]
 H --> W
```

## Stack e contratos
React/Vite/TypeScript, Tailwind, shadcn/ui, Lucide, KaTeX, React Flow, Monaco, Plotly, Three.js/R3F. Pyodide com NumPy/SciPy/SymPy e teste de compatibilidade Python Control. MuJoCo WASM single-thread inicialmente; OpenCascade.js opcional. Web Workers com cancelamento, timeout, limites de memória e mensagens tipadas; IndexedDB para cache e projetos locais. C++ e ROS2 completos exigem PoC ou execução externa; não prometer execução nativa no Pages. Exportação URDF/MJCF, CSV, SVG, IPYNB e ZIP. Importações validadas por schema.

## Monorepo proposto
apps/web; packages/{ui,academic-engine,math-engine,control-engine,physics-engine,robot-modeler,code-runtime,ai-tutor,contracts}; content/{curriculum,assessments,experiments,projects}; assets; supabase/{migrations,functions,tests}; docs; tests; .github/workflows.

## Dados e segurança
Tabelas propostas: profiles, roles, learning_paths, enrollments, modules, module_versions, lessons, competencies, competency_dependencies, student_competencies, lesson_progress, assessments, assessment_attempts, lab_capabilities, unlock_requirements, student_unlocks, projects, project_versions, robot_models, control_models, simulation_runs, datasets, notebooks, academic_events, ai_sessions. UUID para usuários/projetos, IDs estáveis M001–M096 para catálogo; versões imutáveis publicadas, FKs, unicidade e timestamps UTC. Resultados extensos ficam em Storage privado ou IndexedDB, não uma linha por amostra. RLS deny-by-default: estudante acessa apenas seus registros; catálogo publicado público; autores editam rascunhos conforme atribuição; administradores gerenciam catálogo e usuários por funções autorizadas. Gabaritos e concessão de competência ficam no servidor. Service role nunca no browser. Registro de mudanças administrativas, MFA para admins, minimização de dados, exportação/exclusão de conta conforme LGPD. URLs assinadas para arquivos privados. Sanitizar Markdown, evitar HTML arbitrário, limitar uploads e IA.

## Fonte de verdade
Git versiona conteúdo acadêmico inicial e assets; Supabase guarda progresso e versões publicadas. Administração cria rascunhos no banco, publicação valida grafo e gera snapshot imutável; exportação para Git via fluxo revisado, nunca token GitHub no cliente. PDFs de conteúdo canônico via CI; para novas publicações administrativas usar pipeline autorizado ou geração local validada, sem duplicar texto. Definir sincronização e resolução de conflitos antes de implementar.

## Execução e deploy
Pages com base /Lyap/ e hash routing ou fallback documentado. Auth redirects permitidos para domínio real. CI: lint, typecheck, testes, validação de conteúdo, build estático, PDF via Pandoc/LaTeX, deploy após aprovação. Ambientes de desenvolvimento e produção separados. Segredos em backend/CI; chave pública Supabase com RLS. Backups e restauração testados. Monitorar cotas; nunca cobrar ou ativar serviço pago automaticamente.
