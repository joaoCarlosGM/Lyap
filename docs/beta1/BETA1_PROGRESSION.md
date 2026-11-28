# Motor de progressão e desbloqueios

## Modelo
DAG de competências com aresta requisito → dependente. Níveis são agrupamentos, não bloqueios globais. Separar disponibilidade editorial (planejado/rascunho/revisão/publicado/arquivado), estado do estudante (não iniciado/em estudo/aguardando validação/dominado) e acesso à capacidade (demo/guiado/livre/bloqueado). Conteúdo teórico publicado permanece aberto; avaliações oficiais requerem requisitos. Percentual de leitura não equivale a domínio.

## Algoritmo
Publicação valida unicidade e existência dos nós, topological sort, ausência de ciclos. Ao finalizar avaliação, servidor verifica identidade, versão, matrícula quando exigida, pré-requisitos, resultado e critérios críticos. Em transação grava tentativa/evidência e competência, recalcula capacidades elegíveis, grava concessões idempotentes e evento. Requisições concorrentes não duplicam concessão. Falha não altera domínio. Diagnóstico usa mesma rubrica. Revisão humana para código/prática que não possa ser validada de forma confiável; resultado do cliente é evidência, não prova autoritativa.

## Rubrica
Base proposta: teoria 25%, matemática 25%, código 30%, prática 20%; aprovação >=80/100 e critérios obrigatórios cumpridos. Redistribuição documentada quando componente não aplicável. Retentativas preservam histórico; não mostrar gabarito de avaliação ativa. Revisão de versão não revoga automaticamente competência; incompatibilidades geram revalidação explicitamente.

## Capacidades iniciais
M001 plot; M002 matrizes; M003 cálculo; M004 EDO; M005 solver; M006 estatística/otimização básica; M007 Python livre; M009 mecânica; M010 modelo eletromecânico; M011 componentes; M013 montagem; M014 frames; M015 FK; M016 IK; M019 blocos; M020 scope; M021 polos; M022 PID. Requisitos cumulativos conforme CURRICULUM. LQR/Kalman demo somente; CTC/impedância/MPC bloqueados. Demonstrações somente leitura; guiado permite parâmetros definidos em aula; livre permite edição/salvamento/exportação oficial.

## UI
Cada card informa motivo exato (conteúdo ainda não publicado, requisito pendente ou capacidade indisponível), lista requisitos atendidos/faltantes com links, capacidades futuras e exemplos. Dashboard calcula progresso por módulos dominados no denominador da trilha publicada; progresso global de 96 separado. Sem internet, não conceder progresso oficial. Proteção do fluxo oficial via backend; código open source fora da plataforma não é restringível.

## Aceite
Testar grafo cíclico, nó faltante, pré-requisito múltiplo, 79/80 pontos, critério crítico falho, diagnóstico, repetição idempotente, dois usuários, acesso direto, alteração de versão e indisponibilidade de rede.


## Documentos relacionados
[Escopo](BETA1_SCOPE.md) · [Roadmap](BETA1_ROADMAP.md) · [Homologação](BETA1_HOMOLOGATION.md)
