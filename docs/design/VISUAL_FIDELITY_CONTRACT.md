# Contrato de fidelidade visual — Lyap Beta 1

## Fonte de verdade
Os PNGs originais em concepts/v1.0, seus SHA-256, DESIGN_SYSTEM.md, UI_UX_GUIDELINES.md e screens/ são referências obrigatórias. UI-001–005 aprovados; UI-006–010 complementares a revisar; EXP-000–006 experimentais, não aprovados. BRAND-001 é a marca. Em conflito, requisitos funcionais, segurança e acessibilidade prevalecem sobre dados ilustrativos ou aparência incidental. Não usar screenshot como fundo da aplicação nem copiar textos, valores ou planos Pro fictícios.

## Processo por tela
1. Abrir o PNG original e a especificação; verificar manifesto. Registrar composição, regiões, hierarquia, densidade, proporções, assets, estados e diferenças necessárias.
2. Implementar com componentes compartilhados e tokens; não usar template genérico. Preservar sidebar midnight, fundo warm gray, contraste, gradiente coral/rosa, identidade orbital, arte robótica e linguagem de engenharia.
3. Capturar desktop 1440x900, tablet 1024x768, mobile 390x844 com dados sintéticos identificados. Comparar com concept em escala equivalente, sem distorcer proporções. Mostrar antes/depois e divergências.
4. Revisar com mantenedor, corrigir e registrar baseline aprovada. Não expandir o padrão visual antes da aprovação do dashboard inicial; telas posteriores têm revisão própria.
5. Revalidar com dados do backend real, incluindo vazios, erros, bloqueios e conteúdo longo.

## Rubrica manual (proposta)
Composição 25%; identidade/paleta 15%; tipografia 15%; proporção/espaçamento 15%; componentes/ícones 10%; arte/3D 10%; motion/interações 10%. Notas 0–5 por dimensão com evidência e justificativa; total ponderado em 0–100. Alvo >=85 e nenhuma dimensão abaixo de 3; aprovação explícita do mantenedor continua obrigatória. Não usar similaridade de pixels com PNG generativo como prova de qualidade. Ausência de referência, marca incorreta, navegação quebrada, dados falsos apresentados como reais, falta de acessibilidade ou violação de segurança são bloqueadores independentemente da nota.

## Assets e mudança
Extrair somente elementos de marca utilizáveis com qualidade suficiente, sem redesenhar símbolo arbitrariamente. Produzir ilustrações separadas, licenciadas, otimizadas e com fallback; nunca recortar a UI inteira para fingir implementação. Registrar origem e licença. Novos assets e mudanças significativas de tokens/layout exigem aprovação; atualizar baseline apenas em PR explícito com comparação. Não alterar PNGs originais. Nenhuma ferramenta paga obrigatória.

