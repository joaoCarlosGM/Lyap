# UI-009 — Administração acadêmica

Referência visual: [concept original](../concepts/v1.0/complementary/UI-009-admin-dashboard.png) (arquivo pendente de importação até confirmação Git).

![Concept Administração acadêmica](../concepts/v1.0/complementary/UI-009-admin-dashboard.png)

Status: concept complementar, sujeito à revisão.

## Objetivo e acesso
Rota proposta: `/admin`. Público: Admin e papéis autorizados. Aplicar design system e regras Beta 1; não considerar a imagem um contrato de dados.

## Hierarquia visual
Sidebar administrativa, header novo curso, métricas, atividade recente, ações rápidas, alertas, tabelas de cursos e alunos.

## Interações
Criar módulo, matrícula, trilha e avaliação; abrir registros, filtrar status, revisar pendências, navegar auditoria.

## Dados e permissões
Contagens autorizadas, versões, usuários, matrículas, eventos e revisão. Backend autoriza operações oficiais; não confiar em parâmetros do cliente.

## Estados e recuperação
Zero registros: estado vazio; falha de consulta com retry; ações não autorizadas ocultas e servidor nega.

## Responsividade
Desktop mantém regiões do concept; tablet recolhe sidebar e painéis secundários; mobile empilha conteúdo e abre inspector/contexto em drawer ou abas. Para labs pesados, informar requisitos e fornecer alternativa de leitura/demo. Garantir teclado e foco; sem overflow global.

## Critérios de aceite
Não copiar 23.450 alunos, cursos genéricos ou números fictícios; RLS/MFA e auditoria. Verificar loading, vazio, erro, acesso negado, mobile, teclado, contraste e links. Capturar evidência antes de marcar H13.

