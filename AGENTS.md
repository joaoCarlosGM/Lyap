# Instruções para desenvolvimento
Leia todos os documentos em docs/ antes de implementar. Preserve a marca Lyap e os concepts internos V1.0. Não trate números fictícios dos mockups como dados nem introduza planos pagos. Currículo V2.0 tem 96 módulos extensíveis. Não confunda leitura com domínio; valide competências no backend. Não exponha segredos, dados privados ou gabaritos. Não implemente alterações em produção sem testes. Use ADR para mudanças de arquitetura. Landing/login continuam experimentais. Entregue incrementos com critérios de aceite, testes e documentação; não apresente stubs como recursos reais.

## UI/UX Beta 1
Antes de alterar interface, ler docs/design/README.md, DESIGN_SYSTEM.md, UI_UX_GUIDELINES.md e a especificação da tela em screens/. Conferir PNG original e manifesto; se ausente, registrar bloqueio visual, não inventar substituto. Respeitar BETA1_UI_ACCEPTANCE.md. Concepts experimentais não são aprovados; não copiar dados fictícios ou logos divergentes.

## WSL e homologação imersiva (obrigatório)
Leia docs/beta1/BETA1_LOCAL_WSL.md, BETA1_IMMERSIVE_HOMOLOGATION.md e BETA1_ENVIRONMENT_PROMOTION.md. Implementar scripts de uma linha, Supabase local real e fixtures sintéticas persistentes. Admin deve criar conteúdo/atividades pela UI real. Testes isolados não alteram banco manual. Mesmas migrations e regras em produção; sem mocks, sem reset automático, sem seed fictício remoto e sem deploy não autorizado.

## Contratos de fidelidade e auditoria (obrigatórios)
Ler docs/design/VISUAL_FIDELITY_CONTRACT.md, DESIGN_LAB_SPECIFICATION.md, VISUAL_REGRESSION_TESTS.md, VISUAL_HOMOLOGATION.md e docs/beta1/BETA1_IMPLEMENTATION_MASTER_PLAN.md, BETA1_BACKEND_AUDIT.md. Antes de merge, executar gates aplicáveis em instância local isolada, evidenciar SHA, não mascarar testes nem atualizar baselines sem aprovação. Backend real obrigatório a partir de B1-02; gates visuais e científicos quando entregues. Não usar mocks em homologação, nem resetar banco manual. Bancada técnica admin autorizada e auditada, sem alterar domínio do aluno. Nenhum merge com falha obrigatória ou deploy sem aprovação.

