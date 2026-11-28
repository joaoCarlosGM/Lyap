# Homologação local imersiva — cenários e dados sintéticos

## Propósito
Avaliar a experiência completa como administrador, professor, revisor e estudante, na mesma aplicação que irá à produção. Dados fictícios são registros reais em Auth/Postgres/Storage, nunca respostas mockadas. Faixa de teste discreta "Ambiente local • dados sintéticos" no shell, sem alterar design aprovado. A UI funciona normalmente e não depende de fixture para implementar uma função.

## Fixture proposta, ajustável
- 1 admin, 2 professores, 1 revisor, 12 estudantes sintéticos (iniciante, intermediário, avançando, sem matrícula, desativado), visitante sem conta. Identidades @lyap.test, sem dados de pessoas reais. Cada conta tem login real, papéis atribuídos no servidor e MFA admin configurável pelo fluxo real.
- 12 níveis, 96 IDs do currículo oficial. 18 módulos-alvo Beta 1, com conteúdo demonstrativo suficiente para exercitar todos os labs; demais 78 planejados. Não marcar guias fictícios como cientificamente revisados para publicação real.
- Trilhas de matemática, programação, robótica e controle; alunos com progresso diverso, tentativas aprovadas/reprovadas e competências derivadas de evidências válidas, não grants arbitrários.
- Aulas Markdown, equações LaTeX, figuras licenciadas ou originais, PDFs reais e válidos, código executável, notebooks, CSV, modelos 2DOF e experiências com parâmetros. Criar rascunho, conteúdo em revisão, publicado e arquivado; IDs/versões e referências coerentes.
- Atividades: múltipla escolha, verdadeiro/falso, exercícios matemáticos, programação e experimentos conforme rubricas. Gabaritos privados, critérios críticos, feedback e retentativa. Correção servidor ou revisão humana quando necessário.
- Projetos massa-mola, motor DC, manipulador 2DOF e pêndulo LQR/Kalman demonstrativo; resultados calculados pelos motores. Não inventar séries, métricas, logs ou estatísticas.
- Eventos administrativos e atividade acadêmica derivada de operações reais ou seed consistente e identificado como sintético. Inclui vazios, bloqueios, erros recuperáveis, histórico e diferentes estados de progresso.
- Tutor com base nos guias e ferramentas reais; modelo local quando suportado, fallback de busca explícito se indisponível. Não simular respostas de IA.

## Jornada manual obrigatória
1. Entrar como admin real, configurar MFA quando exigido. Ver métricas provenientes do DB.
2. Cadastrar aluno, professor, matrícula e curso de teste, incluindo novo ID M097 sintético sem alterar código; editar dados e conferir auditoria.
3. Criar aula no editor Markdown/LaTeX com figura e PDF, anexar material, criar questões e atividade com rubrica, nota e requisitos; salvar rascunho, recarregar e conferir persistência.
4. Definir competência e capacidade de laboratório existente, configurar pré-requisitos; tentar ciclo e confirmar rejeição. Enviar revisão, aprovar com papel autorizado, publicar. Conferir versão e visibilidade pública/estudante.
5. Entrar como aluno em perfil de navegador separado; localizar conteúdo novo, estudar, baixar PDF, realizar atividade, reprovar e observar bloqueio/feedback; retentar e aprovar; verificar desbloqueio e evento.
6. Abrir laboratório liberado, executar cálculo/programa/simulação/3D reais, exportar e salvar projeto; voltar ao admin e conferir resultado e progresso permitido. Testar aluno não autorizado e deep link; nenhum acesso indevido.
7. Editar conteúdo publicado criando nova versão, arquivar atividade/curso sem apagar tentativas; testar isolamento entre estudantes e desativação.
8. Reiniciar serviços e navegador, confirmar persistência de tudo criado. Backup e restore em instância isolada; nunca destruir o ambiente manual para rodar testes.
9. Verificar modo visitante, mobile, teclado, PDF, erros de conexão, tutor indisponível, gráficos e estados vazios. Capturar imagens sanitizadas em viewport de referência.

## Homologação automatizada
Playwright em contextos independentes admin/autor/revisor/aluno A/aluno B/visitante; sem autenticação falsificada, sem route mocks nos testes de aceite. Vitest para contratos/solvers, testes SQL/RLS/RPC com JWT real, migrations do zero e upgrade, build. E2E usa banco dedicado e fixtures determinísticas, não toca no banco de exploração. Relatório HTML/JSON e resumo com SHA, versões, duração, cenários, evidências, pass/fail/blocked, exit code não zero para falha obrigatória. Não marcar PASS para teste pulado; hardware indisponível gera BLOCKED/limitação, avaliada pelo mantenedor. Salvar relatórios localmente e evidências sanitizadas em docs/beta1/evidence/.

## Gates adicionais
IH01: startup WSL em uma linha e health real.
IH02: seed idempotente, dados reais no DB, isolamento de instâncias.
IH03: admin cria conteúdo/atividade/aluno e publicação aparece na visão estudante.
IH04: correção, competências e desbloqueio transacionais, negativas RLS.
IH05: quatro labs e projetos dentro do escopo, cálculos verificados, arquivos válidos.
IH06: persistência após restart, backup/restore.
IH07: paridade local/produção, ausência de seed/contas de teste no build de produção.
IH08: execução isolada dos testes, relatório completo, sem chamadas pagas obrigatórias.
IH09: revisão visual imersiva contra concepts e fluxos manuais pelo mantenedor.

Homologação de software com fixture não substitui revisão científica dos 18 módulos reais. Nenhuma funcionalidade pode ser declarada pronta com base apenas neste documento.
