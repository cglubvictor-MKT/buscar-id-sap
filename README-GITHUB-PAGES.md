# Publicar o Buscar ID SAP no GitHub Pages

Este guia explica como hospedar o app PWA no GitHub Pages e enviar o link aos vendedores.

> **Importante:** O GitHub Pages transforma o `index.html` em um **site acessível por link**. Ele não serve para baixar o arquivo HTML. Se você quer enviar um arquivo para abrir direto no celular, use o `Buscar_ID_SAP.html` (arquivo único) em vez do GitHub Pages.

---

## O que você precisa

- Uma conta no GitHub.
- Os arquivos desta pasta (`app-pwa/`).

---

## Passo 1 — Subir os arquivos no GitHub

Você pode fazer de duas formas:

### Opção A: arrastar pelo site do GitHub (mais fácil)

1. Acesse [github.com](https://github.com) e faça login.
2. Clique no botão **+** (canto superior direito) → **New repository**.
3. Dê um nome ao repositório, por exemplo: `buscar-id-sap`.
4. Deixe **Public** marcado e clique em **Create repository**.
5. Na tela do repositório, clique em **uploading an existing file**.
6. Arraste todos os arquivos desta pasta (`index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png`) para a área de upload.
7. Clique em **Commit changes**.

### Opção B: pelo terminal (se já usa Git)

```bash
# Crie uma pasta vazia e copie os arquivos do app-pwa/
mkdir buscar-id-sap
cd buscar-id-sap
cp /caminho/para/app-pwa/* .

# Inicie o repositório e envie
git init
git add .
git commit -m "Adiciona app Buscar ID SAP"
git branch -M main
git remote add origin https://github.com/SEU_USUARIO/buscar-id-sap.git
git push -u origin main
```

---

## Passo 2 — Ativar o GitHub Pages

1. No repositório, clique em **Settings** (última aba).
2. No menu lateral esquerdo, clique em **Pages**.
3. Em **Source**, selecione:
   - **Branch**: `main`
   - **Folder**: `/ (root)`
4. Clique em **Save**.

O GitHub vai mostrar uma mensagem como:

```text
Your site is ready to be published at https://seu-usuario.github.io/buscar-id-sap/
```

Aguarde de 30 segundos a 2 minutos até o site ficar no ar.

---

## Passo 3 — Pegar o link correto

O link que você deve enviar aos vendedores é o do GitHub Pages, não o do repositório.

- ❌ Errado: `https://github.com/seu-usuario/buscar-id-sap`
- ✅ Certo: `https://seu-usuario.github.io/buscar-id-sap/`

> Substitua `seu-usuario` pelo seu nome de usuário do GitHub e `buscar-id-sap` pelo nome do repositório.

---

## Passo 4 — Enviar aos vendedores

Envie o link pelo WhatsApp, Telegram ou e-mail. Exemplo de mensagem:

```text
Olá! Aqui está o app de consulta de ID SAP. Abra o link no Chrome do celular:
https://seu-usuario.github.io/buscar-id-sap/

Depois do primeiro carregamento, ele funciona offline. Para deixar na tela inicial, toque no menu ⋮ do Chrome → "Adicionar à tela inicial".
```

---

## Passo 5 — Instalar no Android (PWA)

1. O vendedor abre o link no Chrome do Android.
2. Toque no menu **⋮** (três pontinhos) no canto superior direito.
3. Toque em **"Adicionar à tela inicial"** ou **"Instalar app"**.
4. Confirme. O app aparecerá como um ícone na tela inicial e abrirá em tela cheia.

---

## Atualizar a base de produtos

Sempre que quiser atualizar os produtos:

1. Substitua o conteúdo do `index.html` pelo novo arquivo que contenha a lista atualizada.
2. Faça commit/push no GitHub.
3. Peça aos vendedores para abrir o app com internet para o service worker atualizar o cache.

---

## Por que o link foi para o site do GitHub?

Isso acontece quando:

- Você copiou o link do repositório (`github.com/...`) em vez do link do GitHub Pages (`seu-usuario.github.io/...`).
- O GitHub Pages ainda não foi ativado em **Settings → Pages**.
- O arquivo `index.html` foi aberto clicando nele dentro do repositório, e o GitHub mostrou o código-fonte.

Siga os passos acima para obter o link correto do app funcionando.
