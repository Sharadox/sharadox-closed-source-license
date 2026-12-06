# Licença de Código Fechado Sharadox · Sharadox Closed Source License

Versão 0.1.0 · Version 0.1.0

A licença da Sharadox para o trabalho feito para um cliente. O código-fonte não é público e só o cliente o pode utilizar, para os fins a que se destina, nos termos da licença e do contrato. Não é uma licença de código aberto: todos os direitos não expressamente concedidos estão reservados. É a licença de todos os repositórios de clientes.

Sharadox's license for work made for a client. The source code is not public and only the client may use it, for its intended purposes, on the terms of the license and the contract. It is not an open source license: all rights not expressly granted are reserved. It is the license of every client repository.

- [`source/license/portuguese.md`](source/license/portuguese.md) — texto original e vinculativo (português)
- [`source/license/english.md`](source/license/english.md) — English translation, for convenience only

O texto em português prevalece. Qualquer pessoa pode copiar e distribuir o texto desta licença sem alterações. · The Portuguese text prevails. Anyone may copy and distribute this license's text unchanged.

## Aplicar · Apply

Cada repositório tem na raiz um só ficheiro de licença, `LICENSE.md`, que indica a licença, o aviso de direitos de autor e qual o texto vinculativo, com ligações para os dois textos, guardados em `source/license/` (também nas aplicações Next.js cujo código está em `src/`, para que a disposição seja a mesma em todos os repositórios). O programa `sharadox` (`writeLicense`) escreve esta disposição a partir deste repositório.

Every repository has a single license file at its root, `LICENSE.md`: it names the license, carries the copyright notice and says which text binds, with links to both texts, kept in `source/license/` (in Next.js applications whose code is in `src/` too, so the layout is the same in every repository). The `sharadox` program (`writeLicense`) writes this layout from this repository.

```
LICENSE.md                    o índice · the hub
source/license/portuguese.md  o texto vinculativo · the binding text
source/license/english.md     a tradução · the translation
```

O aviso, no `LICENSE.md` · The notice, in `LICENSE.md`:

```
Direitos de autor © <ano> <titular>. Todos os direitos reservados.
Licenciado a <cliente> ao abrigo da Licença de Código Fechado Sharadox, versão 0.1.0.
https://github.com/Sharadox/sharadox-closed-source-license
```

Em `package.json` · In `package.json`: `"license": "SEE LICENSE IN LICENSE.md"`; num pacote publicado, `"files"` inclui · in a published package, `"files"` includes `"LICENSE.md"` and `"source/license"`.

## License

This repository's own license is the one it holds: see [LICENSE.md](LICENSE.md).
