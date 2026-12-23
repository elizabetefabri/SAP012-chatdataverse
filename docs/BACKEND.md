# Backend — Chat Dataverse

## Estratégia atual

Consome a API OpenAI (chat completions). A chave deve ser configurada em variável de ambiente.

## Persistência

- Projeto com dados estáticos em `src/data/dataset.js`.
- Caso seja necessário banco de dados em produção, recomenda-se:
  - **MongoDB Atlas M0** (gratuito, 512 MB) para documentos JSON.
  - **Supabase** ou **Firebase** para dados relacionais/simples.
  - **JSON Server** para prototipagem rápida.

## Login / Autenticação

- Se necessário, login pode ser simulado com `localStorage` ou `sessionStorage`.
- Em produção, recomenda-se JWT com backend seguro.

## Integração com API

```javascript
// Exemplo de chamada
fetch('https://api.exemplo.com/personagens')
  .then(res => res.json())
  .then(data => renderizar(data))
```

## Variáveis de ambiente

```bash
API_URL=https://api.exemplo.com
API_KEY=sua_chave
```
