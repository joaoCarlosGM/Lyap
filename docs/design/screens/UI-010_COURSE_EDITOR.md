# UI-010 — Cadastro e edição de curso

Referência visual: [concept original](../concepts/v1.0/complementary/UI-010-course-editor.png) (arquivo pendente de importação até confirmação Git).

![Concept Cadastro e edição de curso](../concepts/v1.0/complementary/UI-010-course-editor.png)

Status: concept complementar, sujeito à revisão.

## Objetivo e acesso
Rota proposta: `/admin/modulos/:id`. Público: Autor/revisor/admin. Aplicar design system e regras Beta 1; não considerar a imagem um contrato de dados.

## Hierarquia visual
Coluna principal de dados e editor, materiais, módulos/aulas ordenáveis; coluna de requisitos, competências, capabilities; preview aluno à direita.

## Interações
Salvar rascunho, anexar PDF/código/modelos, ordenar aulas, selecionar requisitos, pré-visualizar, enviar revisão e publicar conforme papel.

## Dados e permissões
ModuleVersion, lesson list, assets, DAG, rubric, roles, validation errors. Backend autoriza operações oficiais; não confiar em parâmetros do cliente.

## Estados e recuperação
Conflito de edição, ciclo, PDF ausente, ID duplicado, falha upload, revisão rejeitada; preservar rascunho.

## Responsividade
Desktop mantém regiões do concept; tablet recolhe sidebar e painéis secundários; mobile empilha conteúdo e abre inspector/contexto em drawer ou abas. Para labs pesados, informar requisitos e fornecer alternativa de leitura/demo. Garantir teclado e foco; sem overflow global.

## Critérios de aceite
Não liberar laboratório por toggle sem competência. Código de acesso não substitui gate. Publicação transacional e versionada. Verificar loading, vazio, erro, acesso negado, mobile, teclado, contraste e links. Capturar evidência antes de marcar H13.

