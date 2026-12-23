# Suporte ao MFC

Biblioteca digital de apoio à prática da Medicina de Família e Comunidade, criada por Júlia Santiago França. O painel é uma aplicação estática em `index.html`, hospedada gratuitamente pelo GitHub Pages, sem backend, build ou APIs pagas.

- Site: https://juliasantiagofranca.github.io/suporte-ao-mfc/
- Repositório: https://github.com/juliasantiagofranca/suporte-ao-mfc
- Orientações permanentes para o Codex: [AGENTS.md](AGENTS.md)

## Iniciar uma sessão no Codex

Abra uma nova conversa no Codex e selecione ou anexe o repositório `juliasantiagofranca/suporte-ao-mfc` no seletor de repositório da tarefa. Não escolha uma conversa genérica sem repositório se pretende editar/publicar este projeto. Peça a alteração normalmente; o Codex deve ler `AGENTS.md`, clonar/atualizar a branch `main` e seguir as validações antes de publicar.

Se a interface oferecer **Save for future chats** / **Salvar para conversas futuras** para o ambiente Cloud, use essa opção depois de configurar o repositório. A configuração precisa ser publicada no seletor de ambientes para novas conversas. A conexão GitHub pode ser reutilizada; só refaça a autorização se a interface ou uma operação confirmar que ela expirou ou não tem acesso.

## Executar localmente

Não é necessário instalar dependências. Na raiz do checkout:

```bash
python -m http.server 3000
```

Abra http://localhost:3000/ . Alternativamente, abra `index.html` diretamente no navegador. Interações que usam recursos de navegador podem funcionar melhor via servidor HTTP local.

## Validar e publicar

Antes do push, confira o diff, JSON embutido e sintaxe JavaScript; abra o painel em desktop e celular e teste os fluxos alterados, conforme a lista em `AGENTS.md`. Não publique se algum teste falhar. Após validação, faça commit e push para `main`. O GitHub Pages publica a raiz da branch; não há renomeação, upload manual ou etapa de build. Confirme o build do Pages e a versão no endereço público.

## Ambiente Cloud atual

O checkout desta sessão estava sincronizado com `origin/main` no commit `64e7906`; o repositório é público e um `git push --dry-run` autenticado respondeu `Everything up-to-date`. Porém, o status do Cloud retornou `source_config_id: null`, `source_config_version_id: null` e `latest_published_config_version_id: null`. Isso indica que a sessão atual não veio de uma configuração Cloud reutilizável publicada. Se novas conversas não encontrarem o checkout, abra **Settings → Codex Cloud → Environments**, configure/seleciona uma cópia privada do ambiente e inclua o repositório oficial; aplique e teste, então escolha **Save for future chats**. A disponibilidade e os rótulos exatos podem variar conforme a versão do Codex.
