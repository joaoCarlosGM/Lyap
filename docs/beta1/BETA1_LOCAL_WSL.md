# Ambiente local WSL2 — contrato obrigatório Beta 1

## Princípio
Uma única aplicação, mesmas migrations, RLS, Auth, Storage, RPCs, regras acadêmicas, UI e motores científicos em desenvolvimento e produção. Homologação usa instância real do Supabase local via Docker, com dados sintéticos persistidos no PostgreSQL. Não usar arrays estáticos, localStorage como banco acadêmico, endpoints mockados ou bypass de autorização. IndexedDB permanece para projetos/cache locais conforme arquitetura.

## Pré-requisitos
WSL2 Ubuntu, clone em ~/projetos/Lyap (filesystem Linux), Node LTS e npm com versões fixadas no projeto, Docker Engine acessível via WSL ou Docker Desktop integrado (verificar licença aplicável), Supabase CLI fixada, Chromium Playwright e dependências Linux. Não instalar globalmente nem solicitar sudo sem aprovação. Setup checa recursos, versões e portas; explicar correção de falhas. Primeiro download de imagens/pacotes requer internet; sem dependência paga. Não alterar outros projetos.

## Contrato de comandos
| Comando | Comportamento |
|---|---|
| npm run lyap:setup | Verificar requisitos, instalar dependências por lockfile, preparar configuração local e navegador de testes |
| npm run lyap:local | Preflight, iniciar Supabase, aplicar migrations pendentes sem reset, seed inicial idempotente, iniciar app, aguardar readiness e exibir URLs |
| npm run lyap:homolog | Executar homologação completa em instância/banco de testes dedicado, preservar ambiente manual, gerar relatório PASS/FAIL e exit code |
| npm run lyap:status | Health e portas do projeto, sem segredos |
| npm run lyap:seed | Inserir fixtures faltantes sem sobrescrever edições existentes |
| npm run lyap:backup | Backup consistente do DB, objetos Storage e manifesto local seguro |
| npm run lyap:reset | Reset exclusivamente local, confirmação explícita, backup prévio, restaurar fixtures |
| npm run lyap:stop | Encerrar apenas serviços Lyap, preservar volumes |
| npm run lyap:build | Build estático e verificação de configuração sem deploy |

Primeiro clone: npm ci após pré-requisitos; depois npm run lyap:setup. Uso diário: npm run lyap:local. O comando local deve funcionar novamente sem destruir conteúdo criado pelo administrador. Opcionalmente suportar npm run lyap:local -- --homolog para rodar testes isolados e deixar ambiente manual disponível. Sem intervenção manual entre passos normais. Falha de readiness interrompe com diagnóstico e logs. Scripts portáveis Bash/Node, set -euo pipefail quando aplicável, timeouts e trap; não matar processos de terceiros. Não executar reset/seed contra URL remota, mesmo mediante flag genérica.

## Endereços propostos
App http://localhost:3600 ; API http://127.0.0.1:54321 ; DB 127.0.0.1:54322 ; Studio http://localhost:54323 ; caixa de e-mail local 54324. São defaults configuráveis, validar colisões e integração Windows/WSL, não trocar porta silenciosamente. Instância E2E usa project_id, portas, volumes e configurações distintos. Bind loopback; não publicar na LAN sem decisão expressa. Acesso ao frontend e Studio pelo navegador Windows.

## Configuração e segurança
.env.example sem segredo; .env.local ignorado pelo Git. VITE_SUPABASE_URL, VITE_SUPABASE_ANON_KEY ou publishable key; service role somente no processo de bootstrap/seed local, nunca VITE_* ou browser. Seleção por configuração explícita, não por fallback remoto. Guardas de loopback, project_id e identidade da instância para seed/reset, verificação de schema e ambiente antes de operar. Senhas temporárias geradas localmente, armazenadas em arquivo ignorado com chmod 600 e exibidas apenas ao operador local mediante comando; nunca em commit, screenshot público ou log CI. Admin local autentica via Auth real, MFA/TOTP real onde exigido; e-mail de teste interceptado por serviço local, sem envio externo. OAuth externo não obrigatório no ambiente local; fluxo e-mail/senha local sem bypass, produção usa provedores aprovados. A política de autorização é a mesma.

## Persistência
Não usar supabase db reset no startup diário. Aplicar migrations locais pendentes por comando suportado da CLI fixada, verificado na PoC. Seed tem marcador/versão, identificadores determinísticos e inserção de faltantes; não restaura nota, senha, publicação ou matrícula alterada. Reset deliberado é separado. Backup/restore testados, inclui Storage e não publica segredos. Logs locais e relatórios em diretório gitignored; evidências sanitizadas versionáveis.

## Aceite B1-01/B1-02
Setup reproduzível em WSL limpo com pré-requisitos; uma linha inicia e apresenta readiness; restart preserva registros criados pela UI; stop não afeta terceiros; falha de Docker/porta/migration tem diagnóstico; guardas impedem operação remota; E2E não modifica banco manual.

## Comandos adicionais obrigatórios
npm run lyap:design (galeria local); npm run lyap:visual (regressão visual isolada); npm run lyap:test:backend (DB/API/Auth/RLS); npm run lyap:audit (gate agregado); npm run lyap:review (relatórios). Contratos em [auditoria backend](BETA1_BACKEND_AUDIT.md) e [Design Lab](../design/DESIGN_LAB_SPECIFICATION.md). Não resetar banco manual; resultados obrigatórios ausentes falham gate quando ativo.

