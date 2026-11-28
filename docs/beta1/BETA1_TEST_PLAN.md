# Plano de testes Beta 1

Cada teste deve registrar ID, commit, ambiente, fixture, resultado esperado/obtido, evidência e responsável. Todos abaixo planejados, nenhum executado nesta especificação.

| ID | Cenário | Resultado esperado |
|---|---|---|
| T01 | Seed e DAG | 96 IDs, 12 níveis, 18 publicados só após revisão; sem ciclo |
| T02 | Auth OAuth/logout | sessão real, expirado bloqueia ações |
| T03 | RLS A/B | A não lê/escreve progresso, projeto, tentativa de B |
| T04 | Escalada | estudante não publica, não muda papel nem competência |
| T05 | Admin | rascunho, revisão, publicação, arquivo; M097 sem código |
| T06 | PDF | link real, versão correta, download abre e fórmulas renderizam |
| T07 | Avaliação | 79 falha, 80 com critérios passa; replay idempotente |
| T08 | Gate | deep link bloqueado; modo guiado limitado; requisitos exatos |
| T09 | Math | A=[[0,1],[-4,-2]] autovalores -1±i√3; derivada x²=2x |
| T10 | EDO | x'=-x, x(0)=1, comparar e^-t; erro diminui ao reduzir passo |
| T11 | Code | executar NumPy, stdout, gráfico, erro e loop infinito cancelado |
| T12 | Control | G=1/(s+1), degrau 1-e^-t; PID e saturação verificáveis |
| T13 | Studio | L1=L2=1, q=(0,0) → (2,0); q=(π/2,0) → (0,2); IK inalcançável sinalizado |
| T14 | Pêndulo demo | ganho Riccati validado, polos fechados estáveis, seed reproduzível |
| T15 | Projetos | salvar/restaurar/exportar/importar, schema inválido rejeitado |
| T16 | IA | fontes, cálculo, privacidade, quota, indisponibilidade |
| T17 | UI | desktop/mobile, teclado, contraste, loading/empty/error |
| T18 | Segurança | XSS Markdown, upload inválido, secrets scan, sandbox e RPC negativa |
| T19 | Deploy | build Pages /Lyap/, refresh, OAuth redirects, rollback |
| T20 | Free First | cota/pausa simulada, exportação local, nenhuma chamada paga obrigatória |
| T21 | Backup | dump e restore local, conferência de registros |
| T22 | Conteúdo | revisão científica e licença dos 18 módulos e 4 projetos |

## Tolerâncias propostas
Math determinístico erro absoluto/relativo 1e-8 em fixtures bem condicionadas; FK 1e-6 m; IK 1e-4 m em alvo alcançável; EDO e degrau erro máximo 1e-3 na configuração de referência (passo 0,01 s, método RK4), refinar conforme solver. Teste de estabilidade usa tolerância explicitada. Casos rígidos, mal condicionados e limites de atuador não devem ser escondidos. Métricas de desempenho definidas em requisitos são alvos, não resultados medidos.

## CI
Lint/typecheck, unitários, integração local Supabase, E2E Playwright, build estático, schema/DAG, validação de links/assets e PDFs, licença/segredos. Teste browser em Chromium e pelo menos outro navegador compatível; recursos WebGPU detectados, fallback validado. Nenhuma credencial real no log. Falhas críticas bloqueiam release.


## Documentos relacionados
[Escopo](BETA1_SCOPE.md) · [Roadmap](BETA1_ROADMAP.md) · [Homologação](BETA1_HOMOLOGATION.md)

## Suites adicionais
[Auditoria backend BA01–BA17](BETA1_BACKEND_AUDIT.md) e [regressão visual](../design/VISUAL_REGRESSION_TESTS.md) complementam T01–22. Testes reais de integração, migração e autorização são gates de mudanças. Resultados não executados não contam como PASS. Sem atualizar baseline ou expectativa para esconder defeito.

