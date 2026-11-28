# Plano mestre de implementação Beta 1

Uma aplicação, duas frentes coordenadas: design e engenharia. Este plano refina B1-01 sem eliminar B1-00–16 nem antecipar deploy.

| Etapa | Entrega e gate |
|---|---|
| B1-00 | Inventário e documentação; concepts importados; confirmar baseline atual |
| B1-01A | Monorepo, WSL preflight, lockfile, tokens e assets |
| B1-01B | Design Lab, componentes, testes unitários/visuais e CI inicial |
| B1-01C | Dashboard visual com fixture apenas em preview de desenvolvimento |
| B1-01D | Comparação, revisão e aprovação do mantenedor; baseline visual |
| B1-02 | Supabase local real, migrations, RLS, Auth/MFA, seeds e runner backend isolado |
| B1-03 | Dashboard integrado ao DB, revalidar visual e dados |
| B1-04–07 | Admin, catálogo, progressão, aulas/PDF; primeira fatia vertical M001 |
| B1-08–11 | Math, Code, Control PID e Studio; auditoria científica e visual |
| B1-12–15 | Tutor, projetos, 18 módulos revisados, landing/login funcional |
| B1-16 | Homologação imersiva, auditoria completa, aprovação de release |

Trabalho de backend pode avançar em paralelo após contratos; gate visual não impede infraestrutura/testes. Não misturar fixtures de Design Lab com rotas oficiais. Cada incremento usa branch, PR, teste de regressão, evidência e revisão. Gates progressivos são ativados quando a capacidade entra no escopo implementado; registrar testes futuros como PENDING, não PASS. Após B1-02 o gate backend real é obrigatório em mudanças de código; antes disso testar contratos, scripts, build e componentes disponíveis. Nunca fingir Supabase funcional.

## Procedimento
Ler AGENTS, docs e referência original; inventariar estado; definir impacto e testes; implementar incremento mínimo; rodar npm run lyap:audit (ou gates existentes antes da implementação completa); revisar diffs, screenshots e migrations; abrir PR; aguardar checks e aprovação; não fazer force push, deploy ou migration remota sem autorização. Mudança de requisito exige ADR. Não relaxar teste para passar. Nenhum serviço pago obrigatório.

