<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="public/logoPMTCC/proxmanager-logo-on-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="public/logoPMTCC/proxmanager-logo-on-light.svg" />
    <img alt="ProxManager" src="public/logoPMTCC/proxmanager-logo-on-light.svg" width="280" />
  </picture>
</p>

<p align="center">
  Painel web moderno para gerenciamento de containers LXC no <strong>Proxmox VE</strong>, monitoramento em tempo real, terminal interativo e controle de acesso remoto integrado à nuvem.
</p>

---

## Sobre o Projeto

O **ProxManager** (`proxmox-manager-app`) é a interface frontend do ecossistema ProxManager, desenvolvida em **React + TypeScript + Vite**. Ele se conecta ao backend/agente ([`proxmox-manager-api`](https://github.com/Douglasgls/proxmox-manager-api)) via HTTP REST e WebSockets para oferecer uma experiência centralizada de operação de infraestrutura Proxmox VE.

Em produção, o build estático (`dist/`) é empacotado e servido diretamente pelo próprio agente em arquitetura **Single Server**.

---

## Principais Funcionalidades

- **Dashboard e Monitoramento em Tempo Real**: visualização de métricas de CPU, memória, disco e saúde dos nós/containers com gráficos interativos (`Recharts`) e atualizações via WebSocket.
- **Gestão de Containers LXC**: listagem, criação assistida com pré-seleção de template padrão, ações de ciclo de vida, visualização de detalhes, componentes instalados e galeria de templates.
- **Terminal Web Integrado**: console interativo diretamente no navegador utilizando `Xterm.js` (`xterm` + `@xterm/addon-fit`).
- **Acesso Remoto e Tokens**: criação, filtragem e revogação de tokens de acesso, acompanhamento de sessões ativas e sincronização de status com a Cloud.
- **Integração Cloud e Agente**: vinculação/desvinculação com a nuvem e sincronização de nós em tempo real.
- **Inventário e Jobs**: acompanhamento de tarefas assíncronas e visão consolidada de recursos.
- **Autenticação Segura**: fluxo de login/registro com opção **"Lembrar-me"** (`localStorage` / `sessionStorage`), interceptador de erro `401` com fila de requisições e renovação proativa de sessão via refresh token.
- **Diagnóstico de Permissões do Proxmox VE**: detecção automática de erros de permissão (`403`) e conectividade (`502`/`503`) com banners e alertas detalhados na interface.

---

## Stack Tecnológica

- **Core**: [React 19](https://react.dev/), [TypeScript](https://www.typescriptlang.org/), [Vite 8](https://vite.dev/)
- **Estilização e UI**: [Tailwind CSS v4](https://tailwindcss.com/), [shadcn/ui](https://ui.shadcn.com/) (`@base-ui/react`), [Lucide Icons](https://lucide.dev/), fonte `Geist`
- **Estado e Dados**: [TanStack React Query](https://tanstack.com/query), [Zustand](https://zustand-demo.pmnd.rs/), [Axios](https://axios-http.com/)
- **Formulários e Validação**: [React Hook Form](https://react-hook-form.com/) + [Zod](https://zod.dev/)
- **Roteamento**: [React Router v7](https://reactrouter.com/)
- **Gráficos e Terminal**: [Recharts](https://recharts.org/) e [Xterm.js](https://xtermjs.org/)

---

## Estrutura do Projeto

```text
proxmox-manager-app/
├── .github/workflows/
│   └── release.yml          # Workflow de build e upload do dist.zip em Releases
├── public/
│   └── logoPMTCC/           # Logos e favicons do ProxManager
├── src/
│   ├── api/                 # Cliente Axios (interceptores/refresh) e módulos de API
│   ├── components/          # Componentes reutilizáveis (UI, layout, terminal, cloud, monitoring)
│   ├── features/            # Funcionalidades agrupadas por domínio (ex.: containers)
│   ├── hooks/               # Hooks customizados e hooks de WebSocket
│   ├── pages/               # Páginas da aplicação (Dashboard, Containers, Monitoring, Jobs, Inventory, Settings, Login, Register)
│   ├── providers/           # Providers globais (AuthProvider, QueryClient, etc.)
│   ├── routes/              # Configuração de rotas públicas e protegidas
│   ├── services/            # Serviços auxiliares (ex.: WebSocket)
│   ├── stores/              # Stores Zustand (auth, erros do Proxmox, etc.)
│   ├── types/               # Definições de tipos TypeScript
│   └── utils/               # Utilitários gerais
├── .env.example             # Modelo de variáveis de ambiente
├── install-local.sh         # Script auxiliar de instalação local (Single Server)
└── package.json
```

---

## Pré-requisitos

- **Node.js** `20+` (recomendado **Node.js 24**, utilizado no CI)
- **npm** `10+`
- Instância em execução do backend [`proxmox-manager-api`](https://github.com/Douglasgls/proxmox-manager-api)

---

## Como Executar Localmente

1. **Clone o repositório:**

   ```bash
   git clone https://github.com/Douglasgls/proxmox-manager-app.git
   cd proxmox-manager-app
   ```

2. **Instale as dependências:**

   ```bash
   npm install
   ```

3. **Configure as variáveis de ambiente:**

   Copie o arquivo de exemplo:

   ```bash
   cp .env.example .env
   ```

   Edite o `.env` conforme o cenário:

   - **Desenvolvimento local (frontend e backend separados):**
     ```env
     VITE_API_URL=http://localhost:8000/api
     VITE_WS_URL=ws://localhost:8000/ws
     ```
   - **Produção (arquitetura Single Server — servido pelo próprio agente):**
     ```env
     VITE_API_URL=/api
     VITE_WS_URL=
     ```

4. **Inicie o servidor de desenvolvimento:**

   ```bash
   npm run dev
   ```

   A aplicação ficará disponível no endereço exibido pelo Vite (por padrão `http://localhost:5173`).

---

## Scripts Disponíveis

| Script | Descrição |
| --- | --- |
| `npm run dev` | Inicia o servidor de desenvolvimento com HMR (Vite) |
| `npm run build` | Executa a checagem de tipos (`tsc -b`) e gera o build de produção em `dist/` |
| `npm run preview` | Pré-visualiza localmente o build gerado em `dist/` |
| `npm run lint` | Executa o ESLint em todo o projeto |

---

## Build, Deploy e Releases

- **CI/CD (GitHub Actions)**: o workflow [`.github/workflows/release.yml`](.github/workflows/release.yml) é disparado automaticamente ao publicar uma **Release** no GitHub (ou manualmente via `workflow_dispatch`). Ele configura as variáveis de produção (`VITE_API_URL=/api` e `VITE_WS_URL=`), gera o build, compacta a pasta `dist/` em `dist.zip` e anexa o artefato diretamente na Release.
- **Instalação Local (Single Server)**: o script [`install-local.sh`](install-local.sh) automatiza o provisionamento local do backend + build estático do frontend em `/opt/agent-proxmox`.
