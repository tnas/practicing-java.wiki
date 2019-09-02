O problema da distância de Hamming (criada por Richard Hamming) consiste em encontrar o número de posições em que duas sequências de bits de mesmo tamanho diferem. Considere ao invés de sequências de bits, dois números inteiros
positivos de exatamente 5 algarismos cada. Faça um programa que calcule a distância de Hamming entre esses dois números, indicando o número de algarismos que diferem em suas posições correspondentes. O seu programa deve ler os dois números
como entrada e pedir novos números até que eles sejam positivos e possuam exatamente 5 algarismos. Dados os dois números de 5 algarismos cada, o seu programa deve imprimir a distância de Hamming entre eles.

**Entrada:** 2 números inteiros positivos e exatamente com 5 algarismos cada.

**Saída:** A distância de Hamming entre eles.

**Exemplo de Entrada:**

`23872 33862`

**Exemplo de Saída:**

`Distancia de Hamming entre 23872 e 33862: 2`

**Exemplo de Entrada:**

`40 20`

`22222 22221`

**Exemplo de Saída:**

`Distancia de Hamming entre 22222 e 22221: 4`

**Exemplo de Entrada:**

`-1111 11111`

`11111 55555`

**Exemplo de Saída:**

`Distancia de Hamming entre 11111 e 55555: 5`