# Requisitos funcionais e não funcionais

| ID | Requisito | Aceite observável |
|---|---|---|
| RF01 | Catálogo público | 96 IDs únicos em 12 níveis, estados reais e busca |
| RF02 | Auth e perfil | Login/logout/recuperação compatível com provedor; sessão expirada tratada |
| RF03 | Dashboard | Progresso calculado, próxima ação, competências e labs; estados vazios e erro |
| RF04 | Grafo | Exibir dependências e motivos de bloqueio, link para estudo |
| RF05 | Aula | Markdown seguro, LaTeX, exemplo, exercício, materiais PDF e contexto IA |
| RF06 | Avaliação | Tentativa versionada, resultado validado e evidência persistida |
| RF07 | Desbloqueio | Backend decide; acesso direto por URL não concede permissão oficial |
| RF08 | Admin | Criar aluno, matrícula, módulo, aula, rubrica, revisão/publicação/arquivo |
| RF09 | Biblioteca | Download verificável de PDF, código e notebook aplicáveis |
| RF10 | Math | Operações simbólicas e numéricas reais |
| RF11 | Code | Python, stdout/stderr, gráficos, interrupção e exportação |
| RF12 | Control | Editor e solver, PID e métricas calculadas |
| RF13 | Studio | Montagem parametrizada 3D, FK/IK, movimento e exportação |
| RF14 | AI | Consulta contextual com fonte; cálculos via ferramentas; indisponibilidade tratada |
| RF15 | Projetos | Criar, versionar, restaurar e exportar; privados por padrão |
| RF16 | Auditoria | Registrar publicação, alterações de papéis e concessões |
| RF17 | Acessibilidade | Navegação teclado, foco visível, rótulos, contraste e modo reduzido |
| RF18 | Expansão | Cadastrar M097 sem alteração de frontend; grafo validado |

## Requisitos não funcionais
- RNF01: RLS deny-by-default; sem service_role ou gabaritos no bundle; MFA para administração, autorização no servidor.
- RNF02: carregamento preguiçoso dos motores; não baixar WASM/modelos IA na abertura do dashboard. Proposta: medir p95 de abertura em perfil de rede/dispositivo documentado; alvo inicial 3 s em conexão 20 Mbps sem motores.
- RNF03: workers canceláveis; limitar tempo, passos e tamanho de saída; recuperar após erro sem perder workspace.
- RNF04: cálculos com unidades SI, solver/versão, tolerâncias e condições iniciais explícitas; precisão verificada conforme TEST_PLAN.
- RNF05: zero dependência paga obrigatória; degradar recursos com cota esgotada, sem cobrança automática.
- RNF06: interface pt-BR, glossário técnico EN, responsiva; laboratório pesado pode exigir desktop e deve informar isso.
- RNF07: testes unitários, integração, E2E, segurança e build; dados reais do usuário jamais em fixtures.
- RNF08: consentimento contextual de IA externa, minimização, exclusão/exportação de dados pessoais.
- RNF09: versões imutáveis de conteúdo publicado e projetos; backup e restauração testados.
- RNF10: sem promessas de resultados acadêmicos equivalentes a diploma ou controle seguro de robô real.


## Documentos relacionados
[Escopo](BETA1_SCOPE.md) · [Roadmap](BETA1_ROADMAP.md) · [Homologação](BETA1_HOMOLOGATION.md)
