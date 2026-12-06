# Licença de Código Fechado Sharadox · Sharadox Closed Source License

Versão 0.2.0 · Version 0.2.0

A licença da Sharadox para o trabalho feito para um cliente. Os direitos de autor pertencem ao cliente; a Sharadox é sempre identificada como autora do que fez: o crédito no sítio (normalmente o rodapé) e o aviso no `LICENSE.md` não podem ser removidos. O código-fonte não é público. Não é uma licença de código aberto. É a licença de todos os repositórios de clientes.

Sharadox's license for work made for a client. The copyright belongs to the client; Sharadox is always credited as the author of what it made: the credit on the site (usually the footer) and the notice in `LICENSE.md` cannot be removed. The source code is not public. It is not an open source license. It is the license of every client repository.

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
Direitos de autor © <ano> <cliente>. Todos os direitos reservados.
Feito por Micael Pires (Sharadox), cujo crédito não pode ser removido.
Regido pela Licença de Código Fechado Sharadox, versão 0.2.0.
https://github.com/Sharadox/sharadox-closed-source-license
```

Em `package.json` · In `package.json`: `"license": "SEE LICENSE IN LICENSE.md"`; num pacote publicado, `"files"` inclui · in a published package, `"files"` includes `"LICENSE.md"` and `"source/license"`.

## License

This repository's own license is the one it holds: see [LICENSE.md](LICENSE.md).
