<div align="center">

<img src="public/logo.png" alt="Logo: PyTrack Desktop" width="120" />

# PyTrack Desktop: estude Python no Windows, no Mac e no Linux

**As trilhas, os exercícios e uma IDE de Python numa janela só.**

Aplicativo oficial da PyTrack feito com Tauri 2 e React. Usa a mesma conta e os mesmos dados do site e roda Python no próprio computador com o Pyodide.

🔗 **PyTrack:** [www.pytrack.com.br](https://www.pytrack.com.br) · **Instaladores:** [github.com/estevam5s/pytrack-desktop/releases](https://github.com/estevam5s/pytrack-desktop/releases)

> 🤝 **Vai continuar o projeto (você ou outro agente/dev)?** No aplicativo vai só a chave pública do Supabase; quem protege os dados é o RLS. Uma tag `desktop-vX.Y.Z` dispara a montagem dos instaladores.

<br/>

![Tauri 2](https://img.shields.io/badge/Tauri_2-24C8DB?style=for-the-badge&logo=tauri&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-CE422B?style=for-the-badge&logo=rust&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white)
![Pyodide](https://img.shields.io/badge/Pyodide-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)

</div>

---

## 📑 Sumário

1. [O que é](#-o-que-é)
2. [É um SaaS ou Micro-SaaS?](#-é-um-saas-ou-micro-saas)
3. [Visão geral em números](#-visão-geral-em-números)
4. [Stack](#-stack)
5. [Estrutura](#-estrutura)
6. [Segurança](#-segurança)
7. [Desenvolvimento](#-desenvolvimento)
8. [Build (instaladores)](#-build-instaladores)
9. [Distribuição na plataforma](#-distribuição-na-plataforma)
10. [Implementado](#-implementado)
11. [Próximos](#-próximos)
12. [Docker](#-docker)
13. [Instalação via CLI / curl](#-instalação-via-cli--curl)
14. [Perguntas frequentes](#-perguntas-frequentes)
15. [Licença](#-licença)

---

## 🎯 O que é

App desktop oficial da PyTrack, plataforma de ensino de Python, para Windows, macOS e Linux. Tauri 2, React, TypeScript, Tailwind CSS e Supabase, com atualização automática e instaladores distribuídos também pelo Homebrew.

---

## 🏷 É um SaaS ou Micro-SaaS?

O **PyTrack é um SaaS** de ensino de Python. Este repositório é o aplicativo de computador dele.

---

## 📊 Visão geral em números

| Item | Quantidade |
|---|---|
| Arquivos no repositório | 109 |
| Linhas de código | 1.285 |
| Linguagens principais | TypeScript (telas), TypeScript, Rust, Shell |
| Fluxos do GitHub Actions | 3 |

Contagem de 25/12/2026, sem dependências nem arquivos gerados pela instalação.

---

## 🧱 Stack

- **Tauri 2** (Rust), binários nativos pequenos e seguros, cross-platform.
- **React 18 + Vite + TypeScript + Tailwind** (tokens da marca) + **react-router**.
- **@supabase/supabase-js** (auth/dados), **@tanstack/react-query** (cache).
- **Pyodide** (WebAssembly via CDN) para a **IDE Python** rodando localmente.
- **@tauri-apps/plugin-shell** para abrir links externos (Stripe/registro) no navegador.

---

## 📂 Estrutura

```
src/                       # frontend React
  lib/        supabase, billing (tiers), trilhas (17)
  hooks/      useAuth (sessão, perfil, tier, MFA, unread)
  components/ Sidebar, ui (Card/Button/Input/Badge)
  screens/    Login, Mfa, Inicio, Trilhas, TrilhaDetalhe, Exercicios,
              Comunidade, Notificacoes, Perfil, Plano, Ia, Conteudos, Ide, Placeholder
src-tauri/                 # shell Rust (Tauri 2)
  Cargo.toml, tauri.conf.json (CSP p/ Pyodide+Supabase+Stripe), src/, capabilities/
.github/workflows/build.yml  # build cross-OS (matriz win/mac/linux) → GitHub Release
```

---

## 🔐 Segurança

- **CSP** na webview liberando só Pyodide (`cdn.jsdelivr.net` + `wasm-unsafe-eval`), Supabase (`*.supabase.co` + `wss`), Stripe e o site.
- Só a **anon key pública** no bundle, autorização por **RLS**. Sem `service_role`.
- **2FA (TOTP)** bloqueia o app até `aal2`. Pagamentos abrem o navegador (sem cartão no app).
- `shell:allow-open` restrito; sem segredos de servidor.

---

## 📌 Desenvolvimento

```bash
cd pytrack-desktop
npm install
cp .env.example .env     # preencha VITE_SUPABASE_ANON_KEY
npm run tauri:dev        # app desktop com hot-reload
```

---

## 📦 Build (instaladores)

```bash
npm run tauri:build
```

Gera em `src-tauri/target/release/bundle/`:
- **macOS**: `.dmg` + `.app` (use `--target universal-apple-darwin` para Intel+ARM).
- **Windows**: `.msi` + `.exe` (NSIS).
- **Linux**: `.AppImage` + `.deb`.

> Cada OS gera seus próprios instaladores. Para os 3 de uma vez, use o **GitHub Actions** (`.github/workflows/build.yml`): dê push numa tag `desktop-v1.0.0` e a matriz (windows/macos/ubuntu) compila e anexa os artefatos numa Release. Configure os secrets `VITE_SUPABASE_URL` e `VITE_SUPABASE_ANON_KEY` no repo.

---

## 🚀 Distribuição na plataforma

Os instaladores vão para a rota **`/aplicativo`** (tabela `app_releases`, `platform` = `windows`/`macos`/`linux`). Como o Supabase free limita 50MB/arquivo, hospede-os em **GitHub Releases** e registre a `download_url` em `app_releases` (mesmo fluxo do APK Android).

---

## ✅ Implementado

- Login e-mail/senha + GitHub OAuth + 2FA; sem cadastro.
- Sidebar com grupos (Estudar/Carreira/Conta/Admin), badge de notificações.
- Início (XP/nível/atalhos/upgrade), Trilhas (17 + detalhe), Exercícios (busca real nos +5.000),
  Comunidade (feed Markdown, gating Completo+), Notificações, Perfil, Plano, IA (BYOK), Conteúdos.
- **IDE Python (Pyodide)** rodando localmente com Ctrl/Cmd+Enter.
- Rotas premium (currículo/extensão/entrevista) abrem a experiência completa na web.

---

## 🔜 Próximos

Command palette (Ctrl+K), multi-painel (lição + IDE), notificações nativas, updater assinado, i18n, tutorial/cookies na 1ª abertura.

---

## 🐳 Docker

Rode o app desktop **no navegador** (sem instalar nada localmente) via noVNC:

```bash
docker run --rm -p 6080:6080 ghcr.io/estevam5s/pytrack-desktop:latest
```

Depois abra **http://localhost:6080** no navegador. A imagem empacota a versão Linux
(`.deb`) num ambiente X virtual (Xvfb + Fluxbox) servido por noVNC/websockify.

Build local:

```bash
cd pytrack-desktop
docker build --build-arg VERSION=1.0.1 -t pytrack-desktop .
docker run --rm -p 6080:6080 pytrack-desktop
```

A imagem é publicada automaticamente no **GitHub Container Registry (GHCR)** pelo
workflow `.github/workflows/docker.yml` a cada tag `desktop-v*`.

---

## 💻 Instalação via CLI / curl

```bash
# Linux / macOS
curl -fsSL https://www.pytrack.com.br/install.sh | sh

# Windows (PowerShell)
irm https://www.pytrack.com.br/install.ps1 | iex
```

---

## ❓ Perguntas frequentes

**Posso criar conta pelo aplicativo?**
Não. O cadastro é no site; aqui só se entra.

**A IDE precisa de internet?**
O Pyodide é baixado da internet. Depois de carregado, o código roda no seu computador.

**Onde o pagamento é feito?**
No navegador. O aplicativo nunca pede cartão.

---

## 📄 Licença

Sem arquivo de licença neste repositório: até que uma seja incluída, valem os direitos do autor. Fale com [Estevam Souza](https://www.estevamsouza.com.br/contact) antes de reutilizar.

---

<div align="center">

Feito por [Estevam Souza](https://www.estevamsouza.com.br)

</div>
