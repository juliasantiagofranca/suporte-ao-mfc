# Suporte ao MFC

Painel estático de apoio à prática da Medicina de Família e Comunidade. O site é servido como um único arquivo HTML autocontido, sem servidor de aplicação e sem chamadas de API pelo painel.

## Publicação no GitHub Pages

1. Em **Settings → Pages**, selecione **Deploy from a branch**.
2. Escolha a branch `main` e a pasta `/(root)`.
3. Salve. O arquivo `index.html` será o ponto de entrada em `https://juliasantiagofranca.github.io/suporte-ao-mfc/`.

## Manutenção

`index.html` é o artefato canônico para desenvolvimento e publicação. Para uma atualização, altere este arquivo, revise a mudança, envie o commit para `main` e aguarde o GitHub Pages concluir a publicação. Não há etapa de build nem dependências externas para compilar.

O painel contém links para serviços externos; o acesso a esses serviços e seus materiais depende das permissões e condições definidas por cada titular.

As instruções de continuidade para o Codex estão em [`AGENTS.md`](AGENTS.md).
