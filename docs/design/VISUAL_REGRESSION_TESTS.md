# Regressão visual automatizada

Comando npm run lyap:visual. Playwright com navegador/versão, fontes locais, viewport, device scale, locale pt-BR, timezone, dados sintéticos determinísticos, motion reduzido e readiness fixados. Executar em ambiente E2E isolado; nunca resetar banco manual. Capturar estado após fontes, imagens e gráficos prontos; esperar condições reais, não sleeps arbitrários. Mascarar somente elementos voláteis documentados (timestamp, por exemplo), nunca conteúdo que pode esconder falhas.

## Dois tipos de comparação
A. Concept original vs screenshot: avaliação humana da composição, sem exigir igualdade de pixels.
B. Screenshot implementado aprovado vs screenshot atual: regressão automática com Playwright toHaveScreenshot ou equivalente. Baselines por rota, papel, estado, viewport e browser de referência. Limite inicial proposto maxDiffPixelRatio 0.005 em ambiente fixo, sujeito a calibração documentada; não aumentar para esconder defeitos. Diferença de geometria, overflow, foco, textos cortados e falhas de interação exigem testes independentes.

## Matriz
Dashboard, aula, mapa, catálogo, Control, Studio, Code, Math, Admin e editor de curso; telas de apoio conforme entregues. Estados bloqueado/guiado/livre, visitante, aluno e admin; loading/empty/error, formulário inválido, conteúdo longo. Testar desktop/tablet/mobile, teclado, zoom 200%, reduced motion; acessibilidade automatizada por axe-core mais revisão manual.

## Evidências
artifacts/visual/UI-XXX/{actual,expected,diff,review.md}; relatórios Playwright e resumo JSON com SHA, config, fixtures e resultado. Artifacts locais ignorados pelo Git; baselines aprovadas versionadas em tests/visual/baselines/ ou mecanismo equivalente revisado. Não gravar credenciais/PII. CI publica artifacts sanitizados em retenção limitada; sem atualização automática de baseline em CI. Falhas bloqueiam merge quando gate ativo; alterações intencionais exigem revisão visual e aprovação.

