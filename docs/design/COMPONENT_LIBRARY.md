# Componentes reutilizáveis

| Componente | Contrato visual e comportamento |
|---|---|
| AppShell / Sidebar / Topbar | navegação ativa, recolher, breadcrumb, menu de conta, acessível |
| GradientHero | título, subtítulo, CTA real, ilustração opcional, contraste |
| MetricCard | label, valor real, unidade, período; sem dados mostra — e motivo |
| ProgressRing / ProgressBar | numerador/denominador explícitos, aria-valuenow, não confundir leitura e domínio |
| StatusChip | ícone+texto: planejado, disponível, em estudo, revisão, dominado, bloqueado |
| ModuleCard | ID, título, dificuldade, status editorial, competências, CTA contextual |
| RequirementList | requisito, status, link, resumo atendidos/total; sem checkbox de concessão |
| UnlockPreview | capacidades futuras, imagem, pré-requisitos e modo demo |
| KnowledgeNode | status, ID, conexões; alternativa em lista acessível |
| LessonReader | Markdown sanitizado, KaTeX, sumário, recursos, navegação anterior/próxima |
| ResourceRow | nome, formato, versão, tamanho quando conhecido, download real |
| AssessmentPanel | tentativa, rubrica, validação, feedback, estado de envio |
| LabShell | toolbar, workspace central, inspector, resultados, contexto e gate |
| ParameterField | label, valor, unidade SI, min/max, erro, teclado |
| SimulationToolbar | executar/cancelar/reset/exportar conforme estado; não habilitar pausa falsa |
| PlotPanel | eixos/unidades, legenda, métricas, tabela/CSV, avisos |
| CodeEditor / Console | Monaco, stdout/stderr, execução em worker, foco e interrupção |
| RobotViewport | orbit/pan/zoom, frames, gizmo, seleção, fallback e aviso cinemático |
| TutorPanel | fontes, contexto autorizado, provider, cancelar, fallback explícito |
| AdminTable | filtro, paginação, ordenação, estado vazio, ações autorizadas |
| PublishStepper | rascunho/revisão/aprovado/publicado/arquivado, erros de validação |
| ConfirmDialog / Toast | confirmação destrutiva, foco restaurado; sucesso real |
| EmptyState / ErrorState / Skeleton | conteúdo contextual e recuperação |

Documentar props e variantes em packages/ui; fixtures de desenvolvimento claramente marcadas e não incluídas como dados de produção. Testar estados default/hover/focus/disabled/loading/error/empty e contraste. Não criar bibliotecas paralelas por página.

