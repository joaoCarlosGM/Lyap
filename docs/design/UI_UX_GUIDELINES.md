# Experiência e navegação Beta 1

## Princípio
A interface deve ensinar a próxima ação. Acesso livre ao conteúdo publicado, prática guiada e laboratório livre condicionados à competência. Separar estado editorial, progresso individual e autorização. Não confundir módulo planejado com bloqueado. Nunca oferecer pagamento para desbloquear.

## Shell
Sidebar escura com logo e navegação persistente: Visão geral, Minha jornada, Conhecimentos, Catálogo, Laboratórios, Projetos, Biblioteca, Tutor IA, Perfil/configurações. Conquistas integradas ao perfil; comunidade futura identificada sem botão inerte. Admin em shell separado com seletor de contexto apenas para papel autorizado. Header com breadcrumb, busca global, notificações reais ou ocultas, avatar e menu. Busca filtra título, ID e termos, distingue publicado/planejado. Rotas propostas via hash para Pages: /, /login, /catalogo, /trilha, /conhecimentos, /modulos/:id, /aulas/:id, /labs/:lab, /projetos, /biblioteca, /tutor, /perfil, /admin/*.

## Jornadas
Visitante: home → catálogo → aula pública/PDF → login para progresso. Estudante: dashboard → próxima competência → aula → exercício guiado → avaliação → resultado → desbloqueio → projeto. Diagnóstico opcional, mesma rubrica. Reprovação apresenta critérios e revisão, nunca perde competência anterior. Admin: módulo → rascunho → revisão → validação → publicação → visualização como aluno. Navegação não concede permissão: backend valida ação oficial.

## Estados de interface
Loading com skeleton, erro com motivo e retry, vazio com próximo passo, offline com leitura cacheada marcada e sem concessões oficiais. Bloqueado mostra cadeado, motivo, requisitos atendidos/faltantes e link para aprender, além de preview somente leitura. Planejado mostra conteúdo futuro sem promessa de data. Demo com etiqueta permanente; guiado mostra limites; livre habilita edição conforme capacidade. Mensagens de sucesso após confirmação real. Desabilitar duplo envio e informar progresso de operações longas. Formulários com labels, erros junto aos campos, resumo de erros e preservação de rascunho. Confirmar arquivamento/exclusão, não confirmar ações reversíveis triviais.

## Layout responsivo
Desktop mantém hierarquia visual dos concepts, não apenas réplica de pixels. Tablet sidebar recolhida e painéis em abas/drawer. Mobile conteúdo acadêmico completo, labs pesados informam requisitos de desktop e oferecem demonstração/alternativa, sem prometer paridade. Dialogs com trap de foco e retorno ao acionador. Atalhos não interferem com editor; Escape fecha drawer/dialog, não cancela cálculo sem intenção.

## Precedência
BETA1_SCOPE e requisitos governam funcionalidade; design system governa componentes; concepts governam direção visual. Em caso de divergência (logo errado, 48 módulos, plano Pro, dados fictícios, LQR livre), corrigir para baseline Beta 1. Não criar telas inexistentes como se fossem aprovadas. Imagens são referência, não screenshots de aplicação funcional.

