<div align="center">

# 💰 My Cash · Finance Web

**Front-end de controle de gastos residenciais.**

Dashboard com receitas, despesas e saldo por pessoa, mais o CRUD completo de pessoas, categorias e transações.

![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-7-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![React Router](https://img.shields.io/badge/React_Router-7-CA4245?style=for-the-badge&logo=reactrouter&logoColor=white)
![Axios](https://img.shields.io/badge/Axios-5A29E4?style=for-the-badge&logo=axios&logoColor=white)

🔗 Back-end: **[FINANCE-API](https://github.com/gu1Amorim/FINANCE-API)**

[Telas](#-telas) •
[Funcionalidades](#-funcionalidades) •
[Arquitetura](#%EF%B8%8F-arquitetura) •
[Como rodar](#%EF%B8%8F-como-rodar)

</div>

---

## 📸 Telas

<img src="finance-web/src/assets/dashboard.png" alt="Dashboard" />

<details>
<summary><b>Ver as outras telas</b></summary>

### 💸 Transações
<img src="finance-web/src/assets/transacoes.png" alt="Transações" />

### 🏷️ Categorias
<img src="finance-web/src/assets/categorias.png" alt="Categorias" />

### 👥 Pessoas
<img src="finance-web/src/assets/pessoas.png" alt="Pessoas" />

</details>

---

## ✨ Funcionalidades

| | Tela | O que faz |
|:---:|---|---|
| 📊 | **Dashboard** | Totais de receitas, despesas e saldo líquido, totais por pessoa e análise de saúde financeira |
| 👥 | **Pessoas** | Cadastro, edição e exclusão de moradores |
| 🏷️ | **Categorias** | Cadastro por finalidade: Receita, Despesa ou Ambas |
| 💸 | **Transações** | Lançamentos com tipo, pessoa e categoria, com edição, exclusão e totais de entradas e saídas |
| 🛡️ | **Validações na UI** | Antes de chamar a API, bloqueia receita para menores de 18 e categoria incompatível com o tipo |

---

## 🏗️ Arquitetura

```mermaid
flowchart LR
    subgraph WEB["⚛️ Finance Web (React + Vite)"]
        direction TB
        R[React Router] --> L[Layout + Sidebar]
        L --> D[Dashboard]
        L --> P[Pessoas]
        L --> C[Categorias]
        L --> T[Transações]
        D & P & C & T --> AX["services/api.ts<br/>(Axios)"]
    end

    AX -- "HTTPS + X-Api-Key" --> API["🟣 Finance API<br/>ASP.NET Core"]
    API --> DB[(🐘 PostgreSQL)]
```

<details>
<summary><b>📁 Estrutura de pastas</b></summary>

```
finance-web/
├── src/
│   ├── App.tsx              # Rotas
│   ├── main.tsx             # Entry point
│   ├── components/
│   │   └── Layout.tsx       # Sidebar + área de conteúdo
│   ├── pages/
│   │   ├── Dashboard.tsx
│   │   ├── Pessoas.tsx
│   │   ├── Categorias.tsx
│   │   └── Transacoes.tsx
│   ├── services/
│   │   └── api.ts           # Instância do Axios (baseURL + X-Api-Key)
│   └── types/
│       └── index.ts         # Pessoa, Categoria, Transacao
├── index.html
├── vite.config.ts
└── package.json
```

</details>

---

## ▶️ Como rodar

**Pré-requisitos:** Node.js 20+ e a [Finance API](https://github.com/gu1Amorim/FINANCE-API) rodando em `https://localhost:7012`.

```bash
cd finance-web && npm install && npm run dev
```

Acesse `http://localhost:5173`.

> ⚙️ Se a API estiver em outra porta, ajuste o `baseURL` em `src/services/api.ts`.

---

## 🧰 Tecnologias

| Tecnologia | Uso |
|---|---|
| **React 19** | Interface |
| **TypeScript** | Tipagem das entidades e componentes |
| **Vite 7** | Dev server e build |
| **React Router 7** | Navegação entre as páginas |
| **Axios** | Consumo da API |
| **Lucide React** | Ícones |

---

<div align="center">

Feito por **[Guilherme Amorim](https://github.com/gu1Amorim)** · [LinkedIn](https://linkedin.com/in/gu1amorim)

</div>
