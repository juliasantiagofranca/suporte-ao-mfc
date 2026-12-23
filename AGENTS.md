# Suporte ao MFC — instruções permanentes

## Identidade e finalidade

O Suporte ao MFC é uma biblioteca digital de apoio à prática da Medicina de Família e Comunidade, criada por Júlia Santiago França, médica de Família e Comunidade e preceptora da residência em MFC da UFOP. O painel reúne ferramentas, referências, registros, orientações e atalhos usados na assistência e no ensino em Atenção Primária.

## Arquitetura e fonte canônica

- O painel é uma aplicação estática e autocontida em `index.html`, com HTML, CSS, dados e JavaScript no mesmo arquivo. A versão canônica é a que está na raiz da branch `main` deste repositório.
- Não há etapa de build nem servidor de aplicação. O GitHub Pages publica a raiz da branch `main`; `.nojekyll` permanece no repositório.
- O objeto de dados `db` dentro do HTML contém os 12 grupos temáticos, assuntos, recursos, associações, atalhos, pendências e fontes. Os identificadores dos recursos são estáveis; preserve IDs e associações existentes.
- Não reintroduza cópias antigas, arquivos de fontes, temporários, exportações ou dependências externas de build.

## Categorias, tipos e classificação

Grupos temáticos atuais:

1. Clínica Médica
2. Saúde cardiovascular e DM
3. Dor, musculoesquelético, exercícios e reabilitação
4. Saúde mental
5. Dermatologia e feridas
6. Saúde da criança e do adolescente
7. Saúde da mulher e saúde sexual
8. Saúde da pessoa idosa, cuidados paliativos e domiciliares
9. Fundamentos e ferramentas da MFC
10. MBE e pesquisa
11. Ensino e preceptoria
12. Coordenação do cuidado, registro e burocracias

Tipos de recurso, nesta ordem na navegação e nos resultados: **Ferramentas clínicas**, **Registros**, **Materiais de referência**, **Rede e serviços**, **Orientações ao paciente**. Os títulos recebem cores discretas por tipo: ferramentas em teal; registros em rosa/vermelho; referência em azul acinzentado; rede e serviços em marrom; orientação em amarelo ocre. O ícone de formato/subtipo fica à direita, próximo à ação.

Classifique por assunto e tipo de recurso, não apenas por tags. Use subcategorias quando um tema contiver recursos distintos (por exemplo, Contracepção → implante contraceptivo). Tags complementam a classificação e servem para cruzamentos, não substituem os assuntos. Escalas são Ferramentas clínicas; não crie uma categoria separada para escalas.

Atalhos operacionais recorrentes ficam em **Sistemas e atalhos**, agrupados e pesquisáveis. Evite converter esse espaço em catálogo de referências clínicas. Não duplicar atalhos já existentes ao atualizar URLs.

## Organização dos materiais

- Cada material com finalidade de consulta própria é um recurso. Reúna no mesmo recurso o texto, imagens disponíveis e todos os links relacionados; não cadastre cada link de uma bibliografia como recurso independente.
- Use títulos curtos e fiéis à fonte. Para conteúdos extensos, use subtítulos dentro do recurso. Separe em recursos quando um tópico tiver uso independente ou volume que dificulte a leitura.
- Em listas bibliográficas, capítulos e artigos podem ser recursos separados quando esse for o título útil de busca. A tag **Preceptoria** identifica os recursos dessa área.
- Preserve links e atribuições. Não copie integralmente conteúdo protegido de terceiros para redistribuição; prefira descrição própria breve e link para a fonte. Só publique imagens e materiais cuja licença ou autorização permita redistribuição pública.
- Não invente conteúdo clínico ou referências. Preserve o texto-fonte do acervo quando a tarefa for apenas organização; mudanças clínicas exigem pedido explícito.

## Busca, navegação e preferências locais

- A busca global considera títulos, texto, assuntos, tags, formatos e atalhos. Mantenha a busca tolerante a acentos/termos clínicos e a associação correta dos novos recursos.
- Resultados são agrupados por tipo e cada grupo pode ser recolhido. Favoritos que correspondem à consulta aparecem primeiro em **Favoritos nesta busca** e continuam também na categoria regular.
- Preserve navegação por temas/assuntos, filtros, ação de abrir/visualizar e links externos em nova aba.
- Favoritos, atalhos fixados, tema claro/escuro, histórico e demais preferências são locais no navegador. Não os migre para servidores nem os apague em atualizações. Não use dados clínicos ou de pacientes no armazenamento local.

## Contribuições e curadoria

- Formulário público de contribuições: https://docs.google.com/forms/d/e/1FAIpQLSfId1E-OiWmaLNUN5hgrr7ucffaQajss4vfg58wK-n_V0iwpw/viewform
- A ação **Sugerir correção ou atualização** deve abrir o mesmo formulário em nova aba, com ação, ID estável e título preenchidos dinamicamente via `URLSearchParams`.
- A planilha de curadoria e quaisquer URLs privadas de administração nunca entram no HTML público, neste arquivo ou em logs. Não crie outro formulário ou planilha. Contribuições são revisadas por Júlia antes de incorporação; não automatize aprovação ou importação.

## Boas-vindas e versões

- A apresentação institucional completa aparece apenas no primeiro acesso de cada navegador. Usuários recorrentes recebem aviso separado apenas para versão relevante configurada para notificação.
- Estado de exibição e última versão vista ficam no `localStorage`; não usar servidor, autenticação, cookies de rastreamento ou APIs externas.
- Centralize versão pública, data, novidades e decisão de notificar em `releaseHistory`/`releaseConfig`. O identificador público inicial foi **Versão 1.0 Beta**; a numeração não precisa acompanhar commits. Não notifique correções pequenas ou manutenção rotineira.
- **Sobre o projeto** deve manter apresentação, versão atual e histórico. A versão aparece discretamente na interface. Preserve preferências locais ao atualizar.

## Visual e acessibilidade

Mantenha identidade acolhedora e profissional, leitura confortável, hierarquia clara, cores por tipo discretas, responsividade e estados de foco acessíveis. Não reintroduza ícone de tipo à esquerda em cada resultado; o título usa cor do tipo e o ícone de subtipo/formato fica à direita junto à ação. Preserve modo claro/escuro, navegação compacta e componentes existentes.

## Privacidade, segurança e direitos

- Nunca publique credenciais, tokens, dados de pacientes, dados pessoais, documentos privados, links de edição/administração ou dados da planilha de curadoria.
- Não adicione analytics, rastreadores, login, backend, servidor, API paga ou consumo de créditos de IA por visitantes.
- Verifique os destinos externos e sinalize links HTTP inseguros; nunca envie dados de pacientes a esses serviços.
- Considere o repositório, o HTML e o Pages públicos. Não inclua arquivos originais usados como fonte, conteúdo com redistribuição proibida, temporários ou versões antigas desnecessárias.

## Validação obrigatória antes de publicar

1. Confirme branch, checkout, estado limpo ou mudanças esperadas e sincronização com `origin/main`. Não sobrescreva trabalho remoto concorrente; integre-o e revise conflitos.
2. Rode `git diff --check`, valide o JSON embutido em `db` e rode `node --check` no JavaScript extraído do HTML.
3. Abra o painel localmente em navegador desktop e viewport móvel; verifique carregamento sem erros de JavaScript, navegação, busca, favoritos, filtros, preferências, atalhos, links externos e diálogos afetados pela mudança.
4. Faça uma auditoria de privacidade/links públicos no diff. Teste especificamente os fluxos alterados, incluindo preenchimento de correção quando aplicável.
5. Só então faça commit e push para `main`. Confirme a conclusão do GitHub Pages e compare a versão pública com o arquivo publicado. Se qualquer validação falhar, não publique e relate o erro concreto.

## Fluxo de hospedagem e manutenção

Site: https://juliasantiagofranca.github.io/suporte-ao-mfc/ . Repositório: https://github.com/juliasantiagofranca/suporte-ao-mfc . Publique pelo GitHub Pages configurado em `main`/raiz. Não há upload manual: commits enviados à `main` atualizam o site após o build do Pages. Use novas conversas com o repositório anexado/selecionado para que cada sessão clone a versão atual do GitHub; não dependa de arquivos ou contexto de uma conversa anterior.
