# UI-003 — Mapa de conhecimentos

Referência visual: [concept original](../concepts/v1.0/approved/UI-003-knowledge-map.png) (arquivo pendente de importação até confirmação Git).

![Concept Mapa de conhecimentos](../concepts/v1.0/approved/UI-003-knowledge-map.png)

Status: referência interna aprovada.

## Objetivo e acesso
Rota proposta: `/conhecimentos`. Público: Todos. Aplicar design system e regras Beta 1; não considerar a imagem um contrato de dados.

## Hierarquia visual
Hero de jornada, cartões de progresso, níveis em sequência visual, nós e dependências, coluna de requisitos e próximos desbloqueios.

## Interações
Zoom/pan ou navegação por níveis, filtro por área/estado, selecionar nó, abrir requisitos e guias, alternar lista acessível.

## Dados e permissões
96 módulos, 12 níveis, DAG de competências, estado editorial, domínio e permissões. Backend autoriza operações oficiais; não confiar em parâmetros do cliente.

## Estados e recuperação
Planejado diferente de bloqueado; dependência ausente erro de catálogo; grafo grande agrupado por nível; modo visitante sem progresso pessoal.

## Responsividade
Desktop mantém regiões do concept; tablet recolhe sidebar e painéis secundários; mobile empilha conteúdo e abre inspector/contexto em drawer ou abas. Para labs pesados, informar requisitos e fornecer alternativa de leitura/demo. Garantir teclado e foco; sem overflow global.

## Critérios de aceite
Mostrar os 96 IDs; não conceder competência por clique; evidenciar requisitos faltantes e capacidades futuras. Verificar loading, vazio, erro, acesso negado, mobile, teclado, contraste e links. Capturar evidência antes de marcar H13.

