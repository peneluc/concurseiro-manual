# Manual do Concurseiro TRT

Manual de usuário, publicado como site em GitHub Pages, do app **Concurseiro TRT** (app de preparação para concursos do Tribunal Regional do Trabalho).

🔗 **Site publicado:** https://peneluc.github.io/concurseiro-manual/

Este repositório contém só o conteúdo do manual (Markdown + [just-the-docs](https://github.com/just-the-docs/just-the-docs)) — o código-fonte do app é mantido separadamente em um repositório privado.

## Editando o manual

Cada página é um arquivo `.md` na raiz do repositório, com um cabeçalho de metadados (`title`, `nav_order`, `parent`) no topo. Editar um arquivo e enviar (`git push`) para a branch `main` publica a mudança automaticamente em alguns minutos — não é necessário nenhum passo de build manual.

Para rodar localmente antes de publicar (opcional, requer Ruby/Jekyll instalados):

```bash
bundle exec jekyll serve
```
