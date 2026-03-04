# Projeto-VueJobs

This template should help get you started developing with Vue 3 in Vite.

## Recommended IDE Setup

[VS Code](https://code.visualstudio.com/) + [Vue (Official)](https://marketplace.visualstudio.com/items?itemName=Vue.volar) (and disable Vetur).

## Recommended Browser Setup

  - [Vue.js devtools](https://chromewebstore.google.com/detail/vuejs-devtools/nhdogjmejiglipccpnnnanhbledajbpd)
  - [Turn on Custom Object Formatter in Chrome DevTools](http://bit.ly/object-formatters)
  - [Vue.js devtools](https://addons.mozilla.org/en-US/firefox/addon/vue-js-devtools/)
  - [Turn on Custom Object Formatter in Firefox DevTools](https://fxdx.dev/firefox-devtools-custom-object-formatters/)

## Customize configuration

See [Vite Configuration Reference](https://vite.dev/config/).

## Project Setup

```sh
npm install
```

# VueJobs

Projeto desenvolvido com Vue 3, Tailwind CSS, JSON Server, Composition API e Axios, seguindo um guia online.

## Descrição

VueJobs é uma aplicação de listagem e gerenciamento de vagas de emprego. Permite visualizar, adicionar, editar e remover vagas, utilizando uma API simulada com JSON Server. O projeto foi criado para praticar conceitos modernos do ecossistema Vue.

## Tecnologias Utilizadas

- **Vue 3**: Framework JavaScript progressivo para construção de interfaces de usuário.
- **Composition API**: Nova abordagem para organização e reutilização de lógica em componentes Vue 3.
- **Tailwind CSS**: Framework utilitário para estilização rápida e responsiva.
- **Axios**: Cliente HTTP para requisições à API.
- **JSON Server**: Simulação de uma API REST para persistência dos dados das vagas.
- **Vite**: Ferramenta de build e desenvolvimento rápido para projetos Vue.

## Estrutura do Projeto

```
├── index.html
├── jsconfig.json
├── package.json
├── postcss.config.js
├── tailwind.config.js
├── vite.config.js
├── public/
├── src/
│   ├── App.vue
│   ├── jobs.json
│   ├── main.js
│   ├── assets/
│   ├── components/
│   ├── router/
│   └── views/
```

## Funcionalidades

- Listagem de vagas de emprego
- Visualização de detalhes da vaga
- Adição de novas vagas
- Edição de vagas existentes
- Remoção de vagas
- Navegação entre páginas

## Como Executar

1. **Instale as dependências:**
  ```bash
  npm install
  ```
2. **Inicie o servidor de desenvolvimento:**
  ```bash
  npm run dev
  ```
3. **Inicie o JSON Server:**
  ```bash
  npm run server
  ```
  (Certifique-se que o script `server` está configurado para rodar o JSON Server usando o arquivo jobs.json)
4. **Acesse a aplicação:**
  Abra o navegador em `http://localhost:5173` (ou porta configurada pelo Vite).

## Scripts Úteis

- `npm run dev`: Inicia o servidor de desenvolvimento Vite.
- `npm run server`: Inicia o JSON Server para simular a API.

## Referências

- Guia online seguido para desenvolvimento do projeto.
- [Documentação Vue 3](https://vuejs.org/)
- [Tailwind CSS](https://tailwindcss.com/)
- [Axios](https://axios-http.com/)
- [JSON Server](https://github.com/typicode/json-server)
- [Vite](https://vitejs.dev/)

---

Projeto criado para fins de aprendizado e prática com tecnologias modernas do frontend.

### Compile and Hot-Reload for Development

```sh
npm run dev
```

### Compile and Minify for Production

```sh
npm run build
```
