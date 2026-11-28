# Arquitetura pedagógica e administrativa

## Progressão
12 níveis, 96 módulos; trilhas não lineares por DAG de competências. IDs permanentes de módulo, aula, competência e capacidade. Estados: bloqueado, disponível, em andamento, aguardando validação, dominado, certificado (interno, não diploma). Diagnóstico permite aproveitar conhecimento prévio. Teoria pública; demonstrações somente leitura; exercícios guiados limitados; laboratório livre requer todas as competências validadas. Backend calcula concessões transacionais e registra evidência, versão da rubrica, data e autor. Nenhuma caixa marcada no frontend concede acesso. Código aberto pode ser executado fora da experiência oficial; bloqueio pedagógico não é DRM.

## Dashboard e navegação
Visão geral, minha jornada, mapa de conhecimento, laboratórios, projetos, biblioteca, tutor IA, conquistas, comunidade e configurações. Exibir progresso real, recomendações, pré-requisitos faltantes, links para guias, capacidades futuras, estados de bloqueio e modo demo. Filtros por área e nível; navegação acessível por teclado e mobile. Grafo detecta ciclos e referências ausentes no build/publicação.

## Avaliações
Proposta inicial: teoria 25%, matemática 25%, código 30%, prática 20%; mínimo 80% mais atividades obrigatórias. Avançado: teoria 20%, demonstração 20%, código 25%, validação 25%, relatório 10%. Rubricas por módulo, critérios críticos não compensáveis pela média. Retentativas com feedback e questões alternativas. Testes de código isolados; avaliação humana quando provas formais ou pesquisa não forem automatizáveis. Tutor orienta sem entregar gabarito nem conceder competência.

## Conteúdo
Cada módulo: README, syllabus, prerequisites, competencies, unlocks, lessons, exercises, assessments, experiments, notebooks, assets, references. Cada aula: lesson.md, summary.md, glossary.md, exercises.md, assessment.yaml, experiment.yaml, references.md, code/, notebooks/, models/, datasets/, assets/. YAML frontmatter com id, título, módulo, idioma pt-BR, duração, dificuldade, prerequisitos, competências, labs guiados, rubrica, versão e status. Guia: motivação, intuição, hipóteses, formalismo, demonstração, exemplo, implementação, experimento, exercícios, avaliação, desbloqueios, referências. Download de apostila e resumo PDF, código, notebook, CSV, modelos e ZIP quando aplicável. Markdown fonte única; Pandoc/LaTeX e KaTeX. Vídeos apenas quando disponíveis e licenciados.

## Administração
Papéis propostos: visitante, estudante, autor/instrutor, revisor, administrador. Cadastro/convite de alunos, matrícula, ativação/desativação, progresso, exportação autorizada. Editor de níveis, módulos, aulas, competências, pré-requisitos, capacidades, rubricas, questões, notebooks e materiais. Fluxo rascunho → revisão → validação → publicação → arquivamento; prévia idêntica à visão do estudante. Publicação rejeita ciclos, dependências ausentes, IDs duplicados e materiais obrigatórios inválidos. Alterações em versões publicadas não apagam histórico; migração de competências explícita. Auditoria, relatórios agregados e filtros, sem dados fictícios. Nunca exibir senhas nem permitir autoelevação de papéis.
