# UI-001 — Dashboard acadêmico

Referência visual: [concept original](../concepts/v1.0/approved/UI-001-dashboard.png) (arquivo pendente de importação até confirmação Git).

![Concept Dashboard acadêmico](../concepts/v1.0/approved/UI-001-dashboard.png)

Status: referência interna aprovada.

## Objetivo e acesso
Rota proposta: `/dashboard`. Público: Estudante. Aplicar design system e regras Beta 1; não considerar a imagem um contrato de dados.

## Hierarquia visual
Sidebar escura; header com saudação/busca; hero coral-rosa com ilustração robótica e CTA; cards de progresso e competências, trilha em andamento, próximos desbloqueios, labs e atividade recente.

## Interações
CTA continuar aponta para aula elegível; clicar em competência abre mapa; card de lab abre detalhes com requisitos; filtros de trilha; progresso global separado do publicado.

## Dados e permissões
Perfil, matrículas, módulos publicados, competências validadas, capabilities e atividade recente. Backend autoriza operações oficiais; não confiar em parâmetros do cliente.

## Estados e recuperação
Sem matrícula: explorar trilhas; sem progresso: começar M001; offline: dados cacheados rotulados; sem dados não simular gráfico.

## Responsividade
Desktop mantém regiões do concept; tablet recolhe sidebar e painéis secundários; mobile empilha conteúdo e abre inspector/contexto em drawer ou abas. Para labs pesados, informar requisitos e fornecer alternativa de leitura/demo. Garantir teclado e foco; sem overflow global.

## Critérios de aceite
Exibir dados reais, links válidos e bloqueio explicado. Não replicar percentuais, nomes ou números da imagem. Verificar loading, vazio, erro, acesso negado, mobile, teclado, contraste e links. Capturar evidência antes de marcar H13.

