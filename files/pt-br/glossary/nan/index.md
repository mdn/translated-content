---
title: NaN
slug: Glossary/NaN
page-type: glossary-definition
sidebar: glossarysidebar
---

NaN (Not a Number) é um {{Glossary("Type", "tipo de dado")}} numérico que significa um valor indefinido ou que não pode ser representado, especialmente resultados de cálculos de ponto flutuante.

Por exemplo, NaNs podem representar o infinito, o resultado de uma divisão por zero, um valor ausente ou a raiz quadrada de um número negativo (que é imaginário, enquanto um número de ponto flutuante é real).

Na prática, se eu dividir duas variáveis em um programa {{glossary("JavaScript")}}, o resultado pode ser NaN, que é predefinido em JavaScript como "undefined". Portanto, essa divisão pode quebrar o programa. Agora, se esse cálculo fosse uma pequena parte de um algoritmo muito maior, seria muito trabalhoso descobrir onde o erro realmente ocorre. Felizmente, como o resultado será NaN e eu sei que meu divisor pode acabar sendo 0, posso configurar condições de teste que impedem esses cálculos desde o início ou me notificam de onde eles acontecem.

## Veja também

- [NaN](https://en.wikipedia.org/wiki/NaN) na Wikipédia
- [NaN em JavaScript](/pt-BR/docs/Web/JavaScript/Reference/Global_Objects/NaN)
