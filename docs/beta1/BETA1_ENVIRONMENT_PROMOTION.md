# Promoção local → produção — paridade de ambientes

## Regra
Não criar duas aplicações. Mesmo código-fonte, migrations, schema, políticas RLS, Auth, Storage, RPCs, componentes, regras acadêmicas e engines. Trocar configuração de destino, não lógica de negócio. Supabase local é equivalente funcional desejado, não garantia de paridade automática com cloud. Vite injeta variáveis no build; portanto é necessário gerar build de produção com configuração correta (ou ADR de configuração pública runtime), não editar código. GitHub Pages hospeda frontend estático.

| Local | Produção |
|---|---|
| URL Supabase loopback | URL projeto cloud |
| Chave pública local | Chave pública cloud |
| Auth local e caixa de teste | OAuth/SMTP autorizado e redirects reais |
| Fixtures sintéticas e usuários de teste | Catálogo revisado, usuários reais, admin provisionado com MFA |
| Storage local | Buckets e policies equivalentes, materiais reais |
| URL localhost | URL Pages /Lyap/ |
| Logs e relatórios locais | Operação com minimização de dados |

## Passos antes de liberar
1. Homologação local completa e aprovação do mantenedor.
2. Verificar cotas gratuitas, licenças, versão dos serviços, redirects, CORS, Storage, CSP/sandbox, WebGPU/WASM, HTTPS e base path.
3. Provisionar projeto cloud separado apenas com autorização; aplicar mesmas migrations revisadas, verificar schema, RLS e RPCs; backup antes de alterar ambiente existente.
4. Importar somente catálogo acadêmico aprovado, competências, materiais e configurações necessárias; não copiar dump integral do ambiente fictício, usuários, senhas, sessões, tentativas, logs ou projetos sintéticos. Seed de produção separado, explicitamente allowlisted e revisado.
5. Provisionar admin real com MFA por operação segura. Configurar autenticação/SMTP se necessário e quotas. Verificar arquivos e links.
6. Build com env pública cloud; assert de ausência de fixtures, endpoints loopback e segredos no bundle. Verificar config de sandbox e assets. Nenhum secret no GitHub Pages.
7. Smoke tests em ambiente de destino com conta de teste autorizada e segregada, não contaminar registros reais; limpeza acordada. Testar visitante/aluno/admin, RLS, download, publicação, lab e rollback.
8. Aprovação GO/NO-GO, release e documentação de evidências. Rollback do frontend para release anterior e correção de DB por forward migration; não apagar dados.

O objetivo do usuário é mudar apenas o destino do backend do ponto de vista do código. Na prática também é necessário configurar Auth, Storage, migrations, conteúdo inicial e build/deploy. Proibir switch automático para cloud quando backend local falhar. Não permitir reset/seed fictício remoto. Não publicar antes da autorização explícita.
