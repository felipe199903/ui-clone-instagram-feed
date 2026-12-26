# ui-clone-instagram-feed

Clone da interface do feed do Instagram.

**Stack:** React Native 0.61, React Navigation 4, styled-components e json-server.

## Estrutura

- `src/pages/Feed`: tela do feed.
- `src/components/LazyImage`: carregamento progressivo de imagem.
- `server.json`: dados da API falsa.

## Comandos

```bash
npm install
npm start  # Metro
npm run android
npm test
```

## Cuidados

- A API falsa usa o json-server com o `server.json`: `npx json-server server.json`.

## Documentos

- [README.md](README.md): uso.
