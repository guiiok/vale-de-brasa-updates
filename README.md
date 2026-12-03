# Vale de Brasa — servidor de atualização

Este repositório é o servidor de atualização do launcher do **Vale de Brasa** para Windows, publicado pelo GitHub Pages.

- `manifest.json` diz a versão atual, as notícias do launcher e o SHA-256 de cada arquivo.
- O launcher baixa daqui apenas os arquivos que mudaram.
- O instalador (`ValeDeBrasa-Setup-x.y.z.exe`) fica na aba **Releases**.

Abrir o endereço do Pages no navegador também roda o jogo (versão solo).

Para publicar uma versão nova: rode `tools/make_release.py` no projeto, substitua o conteúdo deste repositório pelo de `release/updates/` e faça o push.
