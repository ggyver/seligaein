# Blog da turma (repositório seligaein)

Blog em Jekyll para o GitHub Pages, com painel de edição (Pages CMS).

## Formatos de post
- **texto**: só título e texto.
- **foto**: campos `imagem` e `legenda`.
- **video**: campo `video_id` (a parte depois de `v=` no link do YouTube).

Para criar um formato novo: copie um arquivo de `_layouts/`, ajuste o HTML e acrescente o nome na lista `Formato` do `.pages.yml`.

## Publicar no GitHub (passo a passo)
1. Crie o repositório público `seligaein` em github.com.
2. Envie todo o conteúdo desta pasta (botão *Add file → Upload files*; arraste os arquivos, incluindo as pastas e o `.pages.yml`).
3. Em *Settings → Pages*, escolha *Deploy from a branch*, branch `main`, pasta `/ (root)`.
4. Edite `_config.yml` (título, descrição e `url`).
5. Aguarde alguns minutos e abra `https://ggyver.github.io/seligaein`.

## Painel de edição
1. Entre em app.pagescms.org com o GitHub e autorize o repositório.
2. Em *Settings → Collaborators* do repositório, convide os amigos.

## Comentários (Giscus)
1. Em *Settings → General*, ative *Discussions*.
2. Em giscus.app, informe o repositório e copie `repo_id` e `category_id` para o `_config.yml`.
