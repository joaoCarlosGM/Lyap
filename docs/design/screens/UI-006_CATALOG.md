# UI-006 — Catálogo

Referência visual: [concept original](../concepts/v1.0/complementary/UI-006-course-catalog.png) (arquivo pendente de importação até confirmação Git).

![Concept Catálogo](../concepts/v1.0/complementary/UI-006-course-catalog.png)

Status: concept complementar, sujeito à revisão.

## Objetivo e acesso
Rota proposta: `/catalogo`. Público: Todos. Aplicar design system e regras Beta 1; não considerar a imagem um contrato de dados.

## Hierarquia visual
Header busca e filtros nível/área, banner de trilha, grid de cards com arte, título, tags e progresso, coluna de jornada/atividade.

## Interações
Pesquisar, filtrar, ordenar, abrir módulo, continuar, favoritos quando persistidos; escolher trilha.

## Dados e permissões
Catálogo, estado editorial, matrícula/progresso, favoritos se implementados. Backend autoriza operações oficiais; não confiar em parâmetros do cliente.

## Estados e recuperação
Sem resultado oferece limpar filtros; planejados claramente rotulados; sem login não mostrar progresso inventado.

## Responsividade
Desktop mantém regiões do concept; tablet recolhe sidebar e painéis secundários; mobile empilha conteúdo e abre inspector/contexto em drawer ou abas. Para labs pesados, informar requisitos e fornecer alternativa de leitura/demo. Garantir teclado e foco; sem overflow global.

## Critérios de aceite
Sem plano Pro; catálogo 96, publicação real 18 somente após revisão; links de materiais válidos. Verificar loading, vazio, erro, acesso negado, mobile, teclado, contraste e links. Capturar evidência antes de marcar H13.

