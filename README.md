# Atendimento — Frontend

SPA em **React 18** para o sistema de triagem/atendimento ambulatorial. Consome a API em [atendimento-api](https://github.com/gustavograciano/atendimento-api).

![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![React%20Router](https://img.shields.io/badge/React%20Router-6-CA4245?logo=reactrouter&logoColor=white)
![Axios](https://img.shields.io/badge/Axios-5A29E4?logo=axios&logoColor=white)

## Stack

- **React 18** (Create React App + `react-app-rewired`)
- **React Router 6** · navegação SPA
- **Axios** · cliente HTTP
- **react-icons** · ícones
- Jest + Testing Library (default CRA)

## Estrutura

```
src/
├── App.js              # router shell + layout
├── index.js            # bootstrap
└── components/
    ├── Menu.js              # menu superior
    ├── LateralMenu.js       # menu lateral
    ├── CadastroPaciente.js  # formulário de cadastro
    ├── TriagemPaciente.js   # triagem com classificação de risco
    ├── ListaPacientes.js    # listagem + busca
    └── ListagemAtendimento.js # registros de atendimento
```

## Como rodar

```bash
npm install
npm start          # http://localhost:3000
```

A URL base da API é configurada no axios. Garanta que `atendimento-api` esteja rodando localmente e com CORS liberado — o backend já vem com `AllowAnyOrigin` em dev.

## Scripts

- `npm start` — dev server com HMR
- `npm run build` — build de produção em `build/`
- `npm test` — watch mode Jest

## Status

Projeto de estudo para consumo de API REST com React + React Router. Par do backend [atendimento-api](https://github.com/gustavograciano/atendimento-api).
