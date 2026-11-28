# UI-007 — Lyap Code

Referência visual: [concept original](../concepts/v1.0/complementary/UI-007-code-lab.png) (arquivo pendente de importação até confirmação Git).

![Concept Lyap Code](../concepts/v1.0/complementary/UI-007-code-lab.png)

Status: concept complementar, sujeito à revisão.

## Objetivo e acesso
Rota proposta: `/labs/code`. Público: Estudante com gate. Aplicar design system e regras Beta 1; não considerar a imagem um contrato de dados.

## Hierarquia visual
Banner do projeto, árvore de arquivos, Monaco central, visualização/resultado ao lado, console inferior, contexto da aula/tutor/materiais.

## Interações
Criar/editar arquivo, executar Python, interromper, salvar, baixar .py/.ipynb, ver gráfico e stderr.

## Dados e permissões
Workspace isolado, runtime state, stdout/stderr, arquivos, projeto e capability. Backend autoriza operações oficiais; não confiar em parâmetros do cliente.

## Estados e recuperação
Carregando runtime, dependência incompatível, timeout, erro Python, sem memória; recuperar sem perder código.

## Responsividade
Desktop mantém regiões do concept; tablet recolhe sidebar e painéis secundários; mobile empilha conteúdo e abre inspector/contexto em drawer ou abas. Para labs pesados, informar requisitos e fornecer alternativa de leitura/demo. Garantir teclado e foco; sem overflow global.

## Critérios de aceite
Execução real em sandbox; C++ da imagem bloqueado/futuro; sem acesso a credenciais do app. Verificar loading, vazio, erro, acesso negado, mobile, teclado, contraste e links. Capturar evidência antes de marcar H13.

