# Lyap Admin — especificação funcional

## Papéis
Visitante: catálogo publicado. Estudante: próprios dados, avaliações e projetos. Autor/professor: rascunhos atribuídos e acompanhamento de alunos autorizados. Revisor: revisar conteúdo atribuído e registrar parecer. Admin: gerenciar catálogo, matrículas e papéis via RPC autorizada; MFA. Não permitir autoelevação nem leitura indiscriminada de projetos privados.

## Navegação
Visão geral, cursos/módulos, aulas, trilhas, competências, avaliações, laboratórios, materiais, alunos, professores/revisores, auditoria, configurações. Cards com dados reais ou estado vazio; não inventar estatísticas. Seguir UI-009/010 e design/README.

## Fluxos
1. Aluno: buscar por nome/e-mail autorizado, convidar por fluxo suportado, matricular, ativar/desativar, visualizar progresso, exportar dados autorizados. Senhas nunca visíveis; desativação impede ações protegidas e não apaga histórico.
2. Curso/módulo: título, ID estável, nível, ementa, objetivo, horas estimadas, dificuldade, versão, autor, pré-requisitos, competências, critérios, capacidades, ordem de aulas, materiais e referências. M097 deve funcionar sem código novo.
3. Aula: editor Markdown/LaTeX, preview sanitizado, anexos e metadados, rascunho automático com controle de conflito; publicar só com PDF coerente e avaliação definida quando obrigatória.
4. Grafo: editar arestas entre competências; prévia de impacto; rejeitar ciclos, órfãos e desbloqueios sem requisito.
5. Avaliação: questões, rubricas, casos de teste e revisão humana; gabaritos privados. Publicar nova versão sem alterar tentativas antigas.
6. Publicação: rascunho → em revisão → aprovado → publicado → arquivado. Rejeição volta a rascunho com motivo. Transação verifica permissões, completude, grafo e assets. Versão publicada imutável; edição clona nova versão. Arquivamento não apaga evidências.
7. Auditoria: ator, ação, recurso, versão, timestamp, motivo; sem senhas/tokens. Paginação e filtros.

## Aceite
Autor não publica sem autorização; estudante não acessa admin/RPC; revisor aprova conteúdo atribuído; admin publica curso e aluno vê versão correta; gabaritos não retornam em API pública; publicação inválida falha atomicamente; desativação preserva notas; exportação contém apenas escopo autorizado. Convites dependem de provedor configurado; OAuth pode permitir matrícula posterior sem e-mail transacional.


## Documentos relacionados
[Escopo](BETA1_SCOPE.md) · [Roadmap](BETA1_ROADMAP.md) · [Homologação](BETA1_HOMOLOGATION.md)
