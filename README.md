# Minha carteira de vacinação

App web (PWA) em arquivos estáticos. Sem servidor, sem IA externa e sem login: os dados ficam no navegador de quem usa.

## Arquivos
`index.html` (o app inteiro), `manifest.webmanifest`, `sw.js` e `icon*` (instalação e uso offline).

## 1. Publicar no GitHub Pages
1. Em github.com, clique em **New repository**. Nome sugerido: `carteira-vacinacao`. Deixe **Public**.
2. Em **Add file > Upload files**, envie todos os arquivos deste pacote e clique em **Commit changes**.
3. Em **Settings > Pages > Build and deployment**, escolha **Deploy from a branch**, branch `main`, pasta `/ (root)` e salve.
4. Após 1 a 2 minutos o link será `https://SEU-USUARIO.github.io/carteira-vacinacao/`.

## 2. Ícone na tela inicial do celular
Abra o link do GitHub Pages (não o link do Claude) no celular:
- **Android, Chrome:** menu ⋮ > **Instalar app** (ou **Adicionar à tela inicial**) > confirmar.
- **Android, Samsung Internet:** menu ☰ > **Adicionar página a** > **Tela inicial**.
- **iPhone, Safari:** botão Compartilhar > **Adicionar à Tela de Início** > **Adicionar**.

## Atenção
- Limpar os dados do navegador apaga os registros. Use o backup (.json) da aba Relatório.
- Ao atualizar o app, abra-o duas vezes para o novo código substituir o cache.
- O calendário segue o Calendário Nacional de Vacinação 2026 (conferido em dez/2026). Atualize `CAL` no `index.html` quando mudar.
- Não substitui a caderneta oficial nem orientação de profissional de saúde.
