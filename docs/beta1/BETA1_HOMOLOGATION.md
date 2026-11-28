# Homologação Beta 1 — checklist

Estado inicial: NÃO HOMOLOGADA. Preencher evidências e SHA do candidato a release. Aprovação do mantenedor necessária.

- [ ] H01 cadastro/login/logout/perfil — T02
- [ ] H02 admin cadastra/publica módulo e matrícula — T05
- [ ] H03 mapa 96 módulos e 12 níveis correto — T01
- [ ] H04 18 módulos completos revisados — T22
- [ ] H05 PDFs e materiais reais baixáveis — T06
- [ ] H06 avaliação valida competência no backend — T07
- [ ] H07 gates e pré-requisitos reais — T08
- [ ] H08 Math e Python executam cálculos reais — T09–11
- [ ] H09 Control produz respostas verificáveis — T12
- [ ] H10 Studio monta e movimenta 2DOF — T13
- [ ] H11 quatro projetos e exportação — T14–15
- [ ] H12 tutor contextual real em ambiente suportado; fallback explícito — T16
- [ ] H13 UI fiel ao concept e acessível — T17
- [ ] H14 RLS, MFA admin, sandbox, segredos e XSS — T03–04,18
- [ ] H15 Pages e rollback — T19
- [ ] H16 infraestrutura gratuita e degradação — T20
- [ ] H17 backup/restore — T21

## Bloqueadores
Falha de segurança, perda de dados, cálculos incorretos, avaliações fraudáveis por simples alteração do cliente, publicação sem revisão, cobrança obrigatória, recurso falso ou requisito obrigatório não cumprido impedem release. Limitações não críticas devem estar públicas nas notas de versão.

## Registro
Candidato SHA: pendente. Ambiente/URL: pendente. Data: pendente. Responsável: pendente. Testes/evidências: pendente. Cotas e licenças: pendente. Decisão GO/NO-GO: pendente.

## Publicação e retorno
Backup antes de migração, aplicar mudanças compatíveis, verificar smoke test visitante/aluno/admin, registrar release e rollback. Se falhar, restaurar frontend anterior e corrigir banco por procedimento revisado. Piloto com dados mínimos e canal de feedback. Não publicar credenciais, dados pessoais ou logs privados.


## Documentos relacionados
[Escopo](BETA1_SCOPE.md) · [Roadmap](BETA1_ROADMAP.md) · [Homologação](BETA1_HOMOLOGATION.md)

## Gates adicionais de homologação imersiva
- [ ] IH01–IH09 conforme [Homologação imersiva](BETA1_IMMERSIVE_HOMOLOGATION.md), incluindo jornada manual do administrador e aluno, persistência após restart e isolamento dos testes.
- [ ] Comandos WSL funcionais conforme [contrato local](BETA1_LOCAL_WSL.md).
- [ ] Paridade e procedimento de promoção verificados conforme [promoção de ambiente](BETA1_ENVIRONMENT_PROMOTION.md).
Não considerar fixture como revisão científica de conteúdo real.

## Gates contínuos adicionais
- [ ] BA01–BA17 aplicáveis, auditoria do SHA candidato e nenhum gate crítico ausente.
- [ ] V01–V07, comparação visual e aprovação humana.
- [ ] Bancada técnica admin autorizada, auditada e isolada de competências do aluno; atividade PID real com validação de evidências.
Consultar [backend](BETA1_BACKEND_AUDIT.md) e [visual](../design/VISUAL_HOMOLOGATION.md).

