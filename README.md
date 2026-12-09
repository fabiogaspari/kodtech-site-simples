# Site institucional KodTech

Site estático feito com HTML, CSS e JavaScript puro. Não requer build, framework ou dependências.

## Arquivos

- `index.html` — conteúdo e estrutura.
- `styles.css` — identidade visual, layout responsivo e animações leves.
- `script.js` — menu mobile e ano automático no rodapé.

## Antes de publicar

1. Abra `index.html`.
2. Procure `SEU_EMAIL_AQUI` e substitua pelo e-mail oficial de contato da KodTech.
3. Revise os textos do Rubah para refletirem exatamente o posicionamento e as funcionalidades que você deseja divulgar.
4. Se tiver domínio, logo ou links oficiais, adicione-os ao cabeçalho/rodapé e às meta tags.

## Publicar no GitHub

Crie um repositório (por exemplo, `kodtech-site`) e envie os três arquivos do site e este README para a raiz:

```bash
git init
git add .
git commit -m "Adiciona site institucional da KodTech"
git branch -M main
git remote add origin https://github.com/SEU_USUARIO/kodtech-site.git
git push -u origin main
```

## Publicar no Cloudflare Pages

1. Entre no painel da Cloudflare e abra **Workers & Pages**.
2. Selecione **Create application** → **Pages** → **Connect to Git**.
3. Autorize o GitHub e selecione o repositório.
4. Em configurações de build:
   - Framework preset: **None**
   - Build command: deixe vazio
   - Build output directory: `/` (raiz do repositório)
5. Clique em **Save and Deploy**.

A cada `git push` na branch configurada, o Cloudflare Pages fará um novo deploy automaticamente.

## Testar localmente

Basta abrir `index.html` no navegador. Opcionalmente, rode um servidor local:

```bash
python3 -m http.server 8000
```

Acesse `http://localhost:8000`.
