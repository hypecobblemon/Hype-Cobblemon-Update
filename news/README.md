# Novidades do launcher

O launcher lê `news.json` nesta pasta. Para publicar ou remover uma notícia, edite apenas a lista `items` e envie a alteração para a branch `main`.

Cada item tem quatro campos obrigatórios e dois opcionais:

```json
{
  "title": "Título curto da novidade",
  "summary": "Resumo de uma ou duas frases para a página inicial.",
  "content": "Texto completo. Use uma linha em branco para separar parágrafos.",
  "publishedAt": "2026-12-01T12:00:00-03:00",
  "image": "images/nome-unico.webp",
  "link": "https://cobblemonbrasil.org/"
}
```

- `title`: até 120 caracteres.
- `summary`: até 320 caracteres; aparece no cartão da Home.
- `content`: até 12.000 caracteres; aparece ao abrir a notícia. O texto é simples, sem HTML.
- `publishedAt`: data ISO 8601 com fuso horário. A Home ordena da mais recente para a mais antiga.
- `image`: opcional; caminho de uma imagem `.avif`, `.gif`, `.jpg`, `.jpeg`, `.png` ou `.webp` dentro de `news/images/`.
- `link`: opcional; endereço HTTPS aberto pelo botão da notícia.

A Home mostra duas notícias por página. Ao publicar mais de duas, o launcher cria automaticamente a paginação.
O manifesto aceita até 50 itens; remova da lista as notícias que não devem mais aparecer.

O manifesto completo mantém este formato:

```json
{
  "schemaVersion": 1,
  "items": []
}
```

