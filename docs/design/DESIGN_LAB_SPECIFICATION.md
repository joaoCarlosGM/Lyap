# Lyap Design Lab — especificação

Rota /design-lab (hash routing se necessário) e comando npm run lyap:design. Disponível somente em desenvolvimento/preview local; excluído do bundle público por configuração de build e import condicional verificável. Usar os mesmos componentes da aplicação, sem segunda UI. Fixtures estáticas permitidas exclusivamente na galeria de componentes e claramente rotuladas; não em rotas funcionais ou homologação imersiva. Nenhum acesso privilegiado a DB a partir da galeria.

## Catálogo
Tokens (cores, contraste, tipografia, spacing, radius, sombras, motion), logo e assets, AppShell/Sidebar/Topbar, cards/hero, progresso, chips, requisitos, grafo, aulas/material, formulários/validação, tabelas, diálogos, feedback, editores, gráficos/unidades, viewport 3D e tutor. Para cada componente: variantes, tamanhos, props, exemplos, keyboard/focus, loading/empty/error/disabled, conteúdo longo, tema e responsividade. Storybook opcional gratuito ou galeria Vite própria; evitar dependências pagas.

## Preview e aceite
Seleção de viewport e estado, sem mudar dados oficiais. Página de comparação concept ↔ implementação, referência por ID e links de especificação. A galeria pode demonstrar gráficos com fixtures rotuladas, mas não substituir execução do solver. Capturar screenshots determinísticas; testar acessibilidade; documentar componentes aprovados e pendentes. Build de produção não contém rota/fixtures do Design Lab. Integração posterior deve usar Supabase real e componentes já revisados.

