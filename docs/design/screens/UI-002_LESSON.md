# UI-002 — Ambiente de estudos

Referência visual: [concept original](../concepts/v1.0/approved/UI-002-lesson.png) (arquivo pendente de importação até confirmação Git).

![Concept Ambiente de estudos](../concepts/v1.0/approved/UI-002-lesson.png)

Status: referência interna aprovada.

## Objetivo e acesso
Rota proposta: `/aulas/:id`. Público: Visitante/estudante. Aplicar design system e regras Beta 1; não considerar a imagem um contrato de dados.

## Hierarquia visual
Breadcrumb, título, duração, dificuldade e progresso; banner didático e equações; área principal de teoria, exemplos, prática e exercícios; coluna de materiais e Tutor IA.

## Interações
Sumário, anterior/próxima, baixar apostila/resumo, abrir notebook e código, experimento guiado, salvar nota, iniciar avaliação; tutor recebe aula e trecho autorizado.

## Dados e permissões
LessonVersion, materiais, progresso, rubrica, capabilities, fontes. Backend autoriza operações oficiais; não confiar em parâmetros do cliente.

## Estados e recuperação
Visitante lê/baixa, login para progresso; aula planejada mostra previsão de conteúdo sem data; arquivo indisponível informa falha; avaliação bloqueada explica requisitos.

## Responsividade
Desktop mantém regiões do concept; tablet recolhe sidebar e painéis secundários; mobile empilha conteúdo e abre inspector/contexto em drawer ou abas. Para labs pesados, informar requisitos e fornecer alternativa de leitura/demo. Garantir teclado e foco; sem overflow global.

## Critérios de aceite
PDF corresponde à versão. Concept LQR é referência de layout: M027 não publicado na Beta 1; usar aula M001–M022 selecionada. Verificar loading, vazio, erro, acesso negado, mobile, teclado, contraste e links. Capturar evidência antes de marcar H13.

