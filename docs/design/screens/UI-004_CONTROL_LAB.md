# UI-004 — Lyap Control

Referência visual: [concept original](../concepts/v1.0/approved/UI-004-control-lab.png) (arquivo pendente de importação até confirmação Git).

![Concept Lyap Control](../concepts/v1.0/approved/UI-004-control-lab.png)

Status: referência interna aprovada.

## Objetivo e acesso
Rota proposta: `/labs/control`. Público: Estudante com gate. Aplicar design system e regras Beta 1; não considerar a imagem um contrato de dados.

## Hierarquia visual
Banner de experimento; editor de blocos central, paleta e parâmetros, gráficos de resposta, métricas e lateral contextual com ferramentas disponíveis/bloqueadas.

## Interações
Arrastar blocos autorizados, conectar portas tipadas, editar parâmetros SI, executar/cancelar/reset/exportar CSV, selecionar exemplo e comparar respostas.

## Dados e permissões
Model graph, solver version, simulation request/result, capability grants, project version. Backend autoriza operações oficiais; não confiar em parâmetros do cliente.

## Estados e recuperação
Loop algébrico inválido, erro numérico, saturação/instabilidade, worker cancelado; demo somente leitura.

## Responsividade
Desktop mantém regiões do concept; tablet recolhe sidebar e painéis secundários; mobile empilha conteúdo e abre inspector/contexto em drawer ou abas. Para labs pesados, informar requisitos e fornecer alternativa de leitura/demo. Garantir teclado e foco; sem overflow global.

## Critérios de aceite
PID funcional validado. LQR/Kalman da imagem são demonstrações, MPC/CTC/impedância não livres; gráficos calculados, não decorativos. Verificar loading, vazio, erro, acesso negado, mobile, teclado, contraste e links. Capturar evidência antes de marcar H13.

