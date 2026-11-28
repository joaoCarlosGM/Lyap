# Free First — orçamento e degradação

Meta R$ 0/mês de infraestrutura, não garantia ilimitada. Sem cartão/upgrade automático; mantenedor aprova qualquer mudança. Custo de hardware, internet, energia e autoria não incluído.

| Recurso | Estratégia |
|---|---|
| Frontend | GitHub Pages público; alternativa Cloudflare Pages somente após ADR |
| CI | GitHub Actions runners padrão; evitar jobs repetitivos e assets grandes |
| PDFs/modelos/datasets públicos | Releases versionadas, links e hashes; não usar DB para binários |
| Auth | Supabase Free, OAuth GitHub/Google; e-mail público exige SMTP adequado |
| DB | Progresso compacto, paginação, índices, sem telemetria por clique |
| Projetos | IndexedDB por padrão; sincronização compacta opcional |
| Computação | Pyodide/WASM/JS no dispositivo |
| IA | WebLLM local; Ollama opcional após PoC; API externa desligada por padrão |

Referências de cotas a reconfirmar antes de deploy: Supabase Free 500 MB DB, 1 GB Storage, 50 mil MAU, 500 mil Edge invocations, tráfego 5 GB cached + 5 GB uncached; Pages 1 GB site e limite indicativo 100 GB/mês. Valores não constituem garantia nem medição atual. Fontes: https://supabase.com/pricing ; https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits ; https://docs.github.com/en/repositories/releasing-projects-on-github/about-releases .

## Controles propostos
Alertas operacionais em 70%, 85%, 95% de cada cota medida; limite de projeto sincronizado 1 MiB inicial, ajustável após teste; resultados grandes exportados localmente. Não persistir cada amostra. Cache do catálogo por versão, buscar progresso em lote. Quando indisponível, teoria e PDFs públicos continuam acessíveis; sem falsificar conclusão offline. IA local exige consentimento para download e checagem WebGPU/RAM; fallback busca acadêmica explicitamente não generativa. API externa com limite diário por usuário e global, timeout e circuit breaker. Quota esgotada desativa recurso, não muda plano. Não usar tráfego artificial para impedir pausa do Supabase.

## Verificação
Registrar tamanho de build, DB e Storage, egress e invocações durante piloto. Testar indisponibilidade do backend e IA. Confirmar licença de cada dependência e asset. Runtime nativo futuro para cargas pesadas; não é entrega Beta 1.


## Documentos relacionados
[Escopo](BETA1_SCOPE.md) · [Roadmap](BETA1_ROADMAP.md) · [Homologação](BETA1_HOMOLOGATION.md)
