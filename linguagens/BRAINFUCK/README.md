# BRAINFUCK

**Ano de criação:** 1993
**Extensão adotada:** `.bf`

## Identidade

Brainfuck é uma linguagem esotérica minimalista criada por Urban Müller. Um programa opera sobre uma fita de células e um ponteiro. Os oito comandos são `>` e `<` para mover o ponteiro, `+` e `-` para alterar a célula, `.` e `,` para saída e entrada, e `[` e `]` para laços condicionais. Qualquer outro caractere pode ser tratado como comentário pelo interpretador.

## Convenções usadas

Os exemplos assumem células de 8 bits com aritmética modular, uma fita que começa em zero e saída baseada em códigos de caracteres. O tamanho da fita e o comportamento de EOF podem variar entre interpretadores; por isso os exemplos evitam depender de uma implementação específica. O arquivo usa `.bf`, a extensão convencional para programas Brainfuck.

## Exemplos e exercícios

Os exemplos cobrem saída de caracteres, inicialização de células, laços de contagem, movimentação de valores, entrada, cópia, multiplicação, limpeza de células e composição de rotinas. Os exercícios são programas completos que podem ser executados e estudados, não pseudocódigo.

## Validação

A validação foi estática contra a referência de comandos Brainfuck e contra as convenções documentadas pela comunidade. Nenhum interpretador Brainfuck estava instalado neste ambiente.

## Fontes

- https://brainfuck.org/brainfuck.html
- https://esolangs.org/wiki/Brainfuck
