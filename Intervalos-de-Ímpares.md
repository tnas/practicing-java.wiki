Considere um intervalo aberto de números inteiros, de limites _n_ e _m_. Faça um programa para apresentar, para cada número par contido no intervalo, a lista de números ímpares maiores que ele, que também estejam contidos no intervalo. Desta forma o programa deve imprimir um valor par por linha, seguido da lista de números ímpares maiores que ele e ao final, a soma desses valores. Se não há números pares no intervalo, nada deve ser impresso. E se, para um dado número par, a lista de ímpares for vazia, imprimir apenas o número par. Abaixo de todas as linhas, imprimir a soma total de
todos os números ímpares encontrados no intervalo. O formato de impressão dos números deve considerar a existência de pelo menos 2 algarismos.

**Entrada:** Sua entrada deverá conter dois valores _n_ e _m_ correspondentes aos extremos do
intervalo. Considere que n e m formem um intervalo aberto, ou seja, _n_ e _m_ não precisam
ser avaliados. Considere também que n sempre seja menor que _m_.

**Saída:** Uma sequencia de _p_ linhas, correspondentes aos _p_ números pares encontrados no intervalo aberto. Em cada linha, imprimir o número par seguido de uma seta, seguido da sequencia de números ímpares pertencentes ao intervalos e maiores que o número par. Ao final da linha imprimir o símbolo : e depois, a soma dos valores ímpares daquela linha,
tudo separado por espaços em branco. A última linha deve conter a soma de todos os valores ímpares do intervalo.

**Exemplo de Entrada:**

`2 10`

**Exemplo de Saída:**

`4 --> 5 7 9 : 21`

`6 --> 7 9 : 16`

`8 --> 9 : 9`

`46`

**Exemplo de Entrada:**

`10 22`

**Exemplo de Saída:**

`12 --> 13 15 17 19 21 : 85`

`14 --> 15 17 19 21 : 72`

`16 --> 17 19 21 : 57`

`18 --> 19 21 : 40`

`20 --> 21 : 21`

`275`

**Exemplo de Entrada:**

`10 15`

**Exemplo de Saída:**

`12 --> 13 : 13`

`14 -->`

`13`
