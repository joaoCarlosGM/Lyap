# UI-005 — Lyap Studio

Referência visual: [concept original](../concepts/v1.0/approved/UI-005-robot-studio.png) (arquivo pendente de importação até confirmação Git).

![Concept Lyap Studio](../concepts/v1.0/approved/UI-005-robot-studio.png)

Status: referência interna aprovada.

## Objetivo e acesso
Rota proposta: `/labs/studio`. Público: Estudante com gate. Aplicar design system e regras Beta 1; não considerar a imagem um contrato de dados.

## Hierarquia visual
Viewport 3D central, árvore de componentes/elos e juntas, toolbar, inspector de propriedades, painéis de cinemática e simulação, contexto e requisitos.

## Interações
Adicionar elos/juntas autorizados, selecionar, editar dimensões/frames, orbit/pan/zoom, FK/IK, executar movimento, exportar JSON/URDF.

## Dados e permissões
Modelo versionado, frames, juntas, dimensões, limites, pose, capabilities. Backend autoriza operações oficiais; não confiar em parâmetros do cliente.

## Estados e recuperação
Alvo fora do alcance, singularidade, dimensão inválida, WebGL ausente; fallback; propriedades dinâmicas futuras somente preview.

## Responsividade
Desktop mantém regiões do concept; tablet recolhe sidebar e painéis secundários; mobile empilha conteúdo e abre inspector/contexto em drawer ou abas. Para labs pesados, informar requisitos e fornecer alternativa de leitura/demo. Garantir teclado e foco; sem overflow global.

## Critérios de aceite
2DOF real com validação FK/IK; não apresentar animação cinemática como dinâmica física. MuJoCo condicionado à PoC. Verificar loading, vazio, erro, acesso negado, mobile, teclado, contraste e links. Capturar evidência antes de marcar H13.

