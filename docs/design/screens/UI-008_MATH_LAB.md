# UI-008 — Lyap Math

Referência visual: [concept original](../concepts/v1.0/complementary/UI-008-math-lab.png) (arquivo pendente de importação até confirmação Git).

![Concept Lyap Math](../concepts/v1.0/complementary/UI-008-math-lab.png)

Status: concept complementar, sujeito à revisão.

## Objetivo e acesso
Rota proposta: `/labs/math`. Público: Estudante com gate. Aplicar design system e regras Beta 1; não considerar a imagem um contrato de dados.

## Hierarquia visual
Header e abas funções/álgebra/EDO/otimização; card resumo gradiente; editor de equações e resultado simbólico, gráficos, experimento, painel requisitos e tutor.

## Interações
Editar equação/matriz, calcular, visualizar, alterar parâmetros guiados, exportar e consultar explicação.

## Dados e permissões
Expressão validada, matriz, solver, resultado, unidade, capability. Backend autoriza operações oficiais; não confiar em parâmetros do cliente.

## Estados e recuperação
Expressão inválida, dimensão incompatível, solução inexistente, solver não convergiu; mostrar erro sem inventar resultado.

## Responsividade
Desktop mantém regiões do concept; tablet recolhe sidebar e painéis secundários; mobile empilha conteúdo e abre inspector/contexto em drawer ou abas. Para labs pesados, informar requisitos e fornecer alternativa de leitura/demo. Garantir teclado e foco; sem overflow global.

## Critérios de aceite
Cálculo real, autovalores/EDO comparados com referência. Exemplo avançado da imagem não implica acesso livre. Verificar loading, vazio, erro, acesso negado, mobile, teclado, contraste e links. Capturar evidência antes de marcar H13.

