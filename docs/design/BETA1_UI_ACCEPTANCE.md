# Homologação visual Beta 1
Complementa H13/T17; nenhum teste executado nesta etapa. Capturar referência e implementação lado a lado, mesma viewport, registrar SHA, rota, papel, estado e divergências. Screenshots propostos: 1440×900 desktop, 1024×768 tablet, 390×844 mobile; verificar zoom 200% e teclado. Não exigir coincidência pixel a pixel de imagens geradas.

- UX01: marca correta, sidebar midnight, fundo claro, cartões/gradiente coerentes, legibilidade.
- UX02: dashboard real sem métricas inventadas, próxima ação e progresso com denominador.
- UX03: 96 módulos/12 níveis, 18 publicados apenas após revisão, estados editorial e acadêmico separados.
- UX04: mapa exibe requisitos faltantes e destino clicável, preview sem liberação indevida.
- UX05: aula com Markdown/KaTeX, PDF real, exercício, contexto tutor, navegação e estados.
- UX06: catálogo pesquisa/filtros e cards coerentes, sem plano Pro.
- UX07: labs mostram modos e limites, execução verificável, cancelar, exportar, erros e unidades.
- UX08: admin cria/edita/publica curso, usuários e permissões; preview aluno; sem autoelevação.
- UX09: tutor com fonte, consentimento, status local/externo e fallback real.
- UX10: acessibilidade, foco, contraste, teclado, zoom, reduced motion e mobile sem overflow global.
- UX11: landing/login funcionais com OAuth disponível; 3D cinematográfico experimental não é gate de acabamento.
- UX12: biblioteca, projetos e perfil funcionais; estados offline, vazios e erro.
- UX13: inventário de imagens, SHA256 e caminhos correspondentes no Git antes de implementar telas.
Divergência relevante exige registro e aprovação. Bugs que bloqueiam jornada, segurança, acesso ou legibilidade impedem release. Revisão visual não substitui testes científicos/RLS.


## Gates de fidelidade e regressão
Aplicar [contrato de fidelidade](VISUAL_FIDELITY_CONTRACT.md), [testes de regressão](VISUAL_REGRESSION_TESTS.md) e [homologação visual](VISUAL_HOMOLOGATION.md). Aprovação humana do dashboard antes de expandir padrão, baseline implementada versionada e ausência de regressões não aprovadas.

