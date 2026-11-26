# BIBTEX

**Ano de criação:** 1985
**Extensão adotada:** `.bib`

## Identidade

BibTeX é uma ferramenta e um formato de base de dados bibliográfica usado com LaTeX. Um arquivo `.bib` contém entradas iniciadas por `@`, cada uma com tipo, chave de citação e campos. Não é uma linguagem de programação geral: os arquivos descrevem referências para que um estilo bibliográfico as formate.

## Sintaxe documentada

Os exemplos usam tipos clássicos como `@article`, `@book`, `@inproceedings`, `@incollection`, `@manual`, `@mastersthesis`, `@phdthesis`, `@techreport`, `@proceedings` e `@misc`. Os nomes são separados por `and`; valores podem usar chaves ou aspas; `@string` define abreviações; `@preamble` e `@comment` são blocos especiais. Páginas usam `--` para indicar intervalo.

## Uso típico

Um documento LaTeX cita as chaves com `\cite{...}`, seleciona um estilo com `\bibliographystyle{...}` e aponta para a base com `\bibliography{...}`. A sequência tradicional é LaTeX, BibTeX e novas execuções de LaTeX para resolver referências.

## Validação

Os 20 arquivos foram revisados estaticamente contra o formato BibTeX clássico e os campos obrigatórios documentados por Oren Patashnik. O executável `bibtex` não está disponível neste ambiente.

## Fontes

- https://www.bibtex.org/Format/
- https://www.ntg.nl/literatuur/patashnik/btxdoc.pdf
