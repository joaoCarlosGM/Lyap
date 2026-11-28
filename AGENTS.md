# Instruções para desenvolvimento
Leia todos os documentos em docs/ antes de implementar. Preserve a marca Lyap e os concepts internos V1.0. Não trate números fictícios dos mockups como dados nem introduza planos pagos. Currículo V2.0 tem 96 módulos extensíveis. Não confunda leitura com domínio; valide competências no backend. Não exponha segredos, dados privados ou gabaritos. Não implemente alterações em produção sem testes. Use ADR para mudanças de arquitetura. Landing/login continuam experimentais. Entregue incrementos com critérios de aceite, testes e documentação; não apresente stubs como recursos reais.

## UI/UX Beta 1
Antes de alterar interface, ler docs/design/README.md, DESIGN_SYSTEM.md, UI_UX_GUIDELINES.md e a especificação da tela em screens/. Conferir PNG original e manifesto; se ausente, registrar bloqueio visual, não inventar substituto. Respeitar BETA1_UI_ACCEPTANCE.md. Concepts experimentais não são aprovados; não copiar dados fictícios ou logos divergentes.

## WSL e homologação imersiva (obrigatório)
Leia docs/beta1/BETA1_LOCAL_WSL.md, BETA1_IMMERSIVE_HOMOLOGATION.md e BETA1_ENVIRONMENT_PROMOTION.md. Implementar scripts de uma linha, Supabase local real e fixtures sintéticas persistentes. Admin deve criar conteúdo/atividades pela UI real. Testes isolados não alteram banco manual. Mesmas migrations e regras em produção; sem mocks, sem reset automático, sem seed fictício remoto e sem deploy não autorizado.
