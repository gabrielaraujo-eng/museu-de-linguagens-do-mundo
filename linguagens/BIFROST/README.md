# BIFROST

**Ano de referência do catálogo:** 2019
**Formato adotado:** Protocol Buffers (`.proto`)

## Identidade

Bifrost não é uma linguagem de programação independente. Neste catálogo, Bifrost representa a plataforma de scripts e bibliotecas que usa Google Protocol Buffers para transportar estruturas de dados entre linguagens. Por isso, os exemplos autênticos são esquemas `.proto` compatíveis com `protoc`, e não arquivos fictícios `.bifrost` ou `.bf`.

## Sintaxe e escopo

Os esquemas usam `syntax = "proto3"`, `package`, mensagens, campos numerados, `repeated`, `enum`, `oneof`, mapas e imports. Os arquivos podem ser compilados para linguagens suportadas pelo Protocol Buffers; o projeto Bifrost documenta especialmente os fluxos Python, C++ e os esquemas `Object` e `NumTensor`.

## Validação

Os 20 esquemas foram revisados estaticamente contra a sintaxe proto3 e o modelo documentado pelo projeto Bifrost. O compilador `protoc` e as dependências do Bifrost não estão disponíveis neste ambiente, portanto a validação de compilação fica para o revisor ou CI.

## Fontes

- https://thebifrost.readthedocs.io/
- https://thebifrost.readthedocs.io/en/latest/usage.html
- https://thebifrost.readthedocs.io/en/latest/python.html
- https://github.com/andrewrgarcia/bifrost
