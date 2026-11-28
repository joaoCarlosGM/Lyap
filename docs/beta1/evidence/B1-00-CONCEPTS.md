# B1-00 — Importação dos concepts V1.0

O pacote `Lyap-concepts-v1.0.zip` foi extraído em diretório temporário após a inspeção dos caminhos e tipos de arquivo. Foram importados os 18 PNGs originais, a galeria e o manifesto, com os nomes e caminhos do pacote.

| Categoria | PNGs | Classificação |
|---|---:|---|
| `approved` | 5 | Referências internas aprovadas, UI-001 a UI-005 |
| `complementary` | 5 | Referências complementares, UI-006 a UI-010 |
| `brand` | 1 | Logotipo oficial BRAND-001 |
| `experimental` | 7 | Estudos sem aprovação de layout, EXP-000 a EXP-006 |

O [inventário visual](../../design/concepts/v1.0/README.md) lista e incorpora cada PNG. O [manifesto original](../../design/concepts/v1.0/SHA256SUMS.txt) contém os 18 caminhos e seus hashes esperados.

## Verificações da importação

- `sha256sum --strict -c SHA256SUMS.txt`, executado em `docs/design/concepts/v1.0`: 18 de 18 imagens aprovadas.
- Conferência dos destinos locais da documentação e das referências de imagem: todos presentes.
- Cobertura da galeria: as 18 imagens do manifesto aparecem como visualizações Markdown.
- Escopo: imagens e arquivos auxiliares do pacote, índice de design, atualização dos avisos de importação e este registro.

A confirmação da publicação pode ser feita comparando o commit da importação com a referência `refs/heads/main` de `origin`. A importação de referências visuais é uma etapa anterior à homologação da interface Beta 1.
