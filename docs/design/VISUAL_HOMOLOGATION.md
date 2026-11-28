# Homologação visual e aprovação humana

npm run lyap:review agrega resultados de visual, acessibilidade e homologação funcional, sem declarar aprovação humana automaticamente. Cada tela tem ficha: ID, concept/hash, SHA implementado, rota, papel, viewport, estado, screenshots, rubrica, divergências justificadas, acessibilidade, testes funcionais associados, decisão e responsável. Use PASS/FAIL/BLOCKED/PENDING_REVIEW; teste não executado não é PASS.

## Gates
- V01: marca, tokens e Design Lab revisados.
- V02: dashboard UI-001 aprovado antes de expandir padrão.
- V03: screenshots desktop/tablet/mobile e comparação visual das telas implementadas.
- V04: ausência de regressão não aprovada e acessibilidade verificada.
- V05: fluxo imersivo com dados reais sintéticos, inclusive admin, erros e permissões.
- V06: revisão humana final e baseline versionada.
- V07: build público sem galeria/fixtures/segredos.

Rubrica e limiares definidos no contrato de fidelidade; acessibilidade e funcionalidade são gates independentes. Se não houver hardware para 3D/IA, registrar BLOCKED e validar fallback; não inventar evidência. Landing/login experimental não exige acabamento cinematográfico para Beta 1, mas exige fluxo funcional. Aprovação visual não implica aprovação de backend ou científica. Evidência em docs/beta1/evidence/ por etapa; relatório completo local em artifacts/.

