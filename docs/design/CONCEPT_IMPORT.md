# Importação dos concepts originais

O pacote Lyap-concepts-v1.0.zip contém 18 PNGs originais, README e SHA256SUMS.txt, com caminhos relativos à raiz do repositório. O upload binário ainda depende do mantenedor/Codex. Não substituir por imagens geradas novamente.

1. Verificar git status e branch; preservar mudanças existentes.
2. Inspecionar ZIP e extrair em diretório temporário; rejeitar caminhos absolutos ou traversal.
3. Validar SHA256SUMS.txt conforme caminhos no manifesto. Conferir exatamente 18 PNGs.
4. Copiar somente docs/design/concepts/v1.0/ para a raiz do clone, preservando categorias approved, complementary, brand, experimental.
5. Validar links das especificações e inventário; atualizar status de upload no design/README.md somente depois de conferir.
6. git add docs/design/concepts docs/design/README.md; revisar staged diff; commit docs(design): import original Lyap concepts v1.0; push em branch autorizada pelo mantenedor.
7. Confirmar no GitHub a presença dos 18 PNGs e registrar SHA do commit. Não alterar aplicação, migrations ou designs originais.

Os arquivos EXP não são aprovados. A imagem de referência externa enviada pelo usuário não faz parte dos 18 PNGs gerados. Não incorporar conteúdo de terceiros sem revisão de licença.

