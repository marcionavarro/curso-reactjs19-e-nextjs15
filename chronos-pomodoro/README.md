# 🍅 Chronos Pomodoro

## 🚀 Apresentação

O **Chronos Pomodoro** é uma aplicação web de gerenciamento de tempo baseada na
técnica Pomodoro. O projeto permite definir uma tarefa, iniciar e interromper
sessões de foco e alternar entre períodos de trabalho, descanso curto e descanso
longo.

O cronômetro acompanha os ciclos do usuário, registra cada tarefa no histórico
com status de concluída ou interrompida e salva as informações no navegador. A
interface oferece tema claro e escuro, configurações personalizáveis e uma
página explicativa sobre o funcionamento da técnica.

## ✨ Funcionalidades

- Cronômetro para trabalho, descanso curto e descanso longo.
- Cadastro do nome da tarefa antes de iniciar um ciclo.
- Interrupção manual da tarefa ativa.
- Ciclos organizados em sequência, com descanso longo no ciclo 8.
- Indicadores visuais para os tipos de ciclo.
- Histórico de tarefas com ordenação por tarefa, duração e data.
- Limpeza do histórico por meio de uma confirmação.
- Configuração dos tempos de foco, descanso curto e descanso longo.
- Persistência de tarefas, configurações e tema no `localStorage`.
- Alternância entre tema claro e escuro.
- Áudio ao concluir o tempo de um ciclo.
- Páginas para técnica Pomodoro, histórico e configurações.
- Página 404 para rotas inexistentes.

## 🎓 O que Aprendemos Neste Projeto

- Organização de uma aplicação React por componentes, páginas, contexto e
  templates.
- Gerenciamento de estado com `useReducer` e `useContext`.
- Persistência de estado no navegador com `localStorage`.
- Execução de tarefas em segundo plano por meio de Web Workers.
- Navegação SPA com React Router.
- Definição e composição de estados de tarefas e ciclos.
- Tipagem de dados e propriedades com TypeScript.
- Consumo de utilitários como `date-fns` e `lucide-react`.
- Organização de estilos com CSS Modules e temas por variável CSS.
- Validação de formulários e apresentação de notificações.
- Configuração de build, lint e preview com Vite.

## 🛠️ Tecnologias Utilizadas

| Tecnologia                 | Finalidade no projeto                                  | Versão                      |
| -------------------------- | ------------------------------------------------------ | --------------------------- |
| React                      | Construção da interface e gerenciamento de componentes | ^19.1.1                     |
| React DOM                  | Renderização da aplicação no navegador                 | ^19.1.1                     |
| React Router               | Navegação entre páginas                                | ^7.18.5                     |
| TypeScript                 | Tipagem estática do código                             | ~5.8.3                      |
| Vite                       | Servidor de desenvolvimento e build                    | ^7.1.2                      |
| `@vitejs/plugin-react-swc` | Integração rápida do React com Vite                    | ^4.0.0                      |
| Web Workers                | Atualização do cronômetro em segundo plano             | API nativa do navegador     |
| React Toastify             | Mensagens de sucesso, aviso, erro e confirmação        | ^11.2.0                     |
| Lucide React               | Ícones da interface                                    | ^0.542.0                    |
| date-fns                   | Manipulação e formatação de datas                      | ^4.4.0                      |
| ESLint                     | Análise estática do código                             | ^9.33.0                     |
| CSS Modules                | Estilização localizada dos componentes                 | Recursos nativos do projeto |

## 📋 Pré-requisitos e Dependências

- Node.js `^20.19.0` ou `>=22.12.0`, conforme a exigência registrada no lockfile
  da versão instalada do Vite.
- npm, identificado pelo arquivo `package-lock.json`.
- Navegador moderno com suporte a Web Workers e `localStorage`.

Instale as dependências diretamente pelo `package-lock.json`:

```bash
npm ci
```

## 🚀 Como Executar

1. Clone o repositório:

```bash
git clone https://github.com/marcionavarro/curso-reactjs19-e-nextjs15.git
cd curso-reactjs19-e-nextjs15/chronos-pomodoro
```

2. Instale as dependências:

```bash
npm ci
```

3. Inicie o servidor de desenvolvimento:

```bash
npm run dev
```

4. Acesse o endereço informado pelo Vite no terminal, normalmente
   `http://localhost:5173`.

### 🔧 Build e Preview

Para gerar a versão de produção:

```bash
npm run build
```

Para visualizar localmente o build gerado:

```bash
npm run preview
```

Para executar o lint:

```bash
npm run lint
```

## 📸 Screenshots

### 🕒 Cronômetro principal

![Tela principal do cronômetro Chronos Pomodoro](screenshots/chronos-pomodoro-home.png)

### 📊 Histórico

![Tela de histórico de tarefas do Chronos Pomodoro](screenshots/chronos-pomodoro-history.png)

### ⚙️ Configurações

![Tela de configurações dos tempos do Chronos Pomodoro](screenshots/chronos-pomodoro-settings.png)

### 🚧 Página não encontrada

![Tela 404 do Chronos Pomodoro](screenshots/chronos-pomodoro-page.png)

## 📁 Estrutura de Diretórios

```text
chronos-pomodoro/
├── public/
│   └── imagens/             # Ícones, favicon e demais imagens públicas
├── screenshots/             # Capturas de tela da interface
├── src/
│   ├── components/          # Componentes reutilizáveis da interface
│   ├── contexts/            # Contexto, reducer e ações das tarefas
│   ├── models/              # Tipos de estado e tarefas
│   ├── pages/               # Páginas da aplicação
│   ├── routers/             # Configuração das rotas
│   ├── styles/              # Estilos globais e tema
│   ├── templates/           # Estruturas compartilhadas pelas páginas
│   ├── utils/               # Funções auxiliares e regras de ciclo
│   ├── workers/             # Worker responsável pela contagem do tempo
│   ├── App.tsx              # Composição dos provedores e rotas
│   └── main.tsx             # Entrada da aplicação React
├── index.html
├── package.json
├── package-lock.json
├── tsconfig.app.json
├── tsconfig.node.json
└── vite.config.ts
```

## 📚 Recursos e Links Úteis

- [Repositório do curso](https://github.com/marcionavarro/curso-reactjs19-e-nextjs15)
- [Documentação do React](https://react.dev/)
- [Documentação do React Router](https://reactrouter.com/)
- [Documentação do TypeScript](https://www.typescriptlang.org/docs/)
- [Documentação do Vite](https://vite.dev/)
- [Documentação do ESLint](https://eslint.org/docs/latest/)
- [Documentação do Lucide React](https://lucide.dev/guide/packages/lucide-react)
- [Documentação do React Toastify](https://fkhadra.github.io/react-toastify/)
- [Documentação do date-fns](https://date-fns.org/)
