## Tarefa

Defina os seguintes _arrays_ no início do seu método _main_. Os _arrays_ são de números interios e de tamanho igual a 12. Eles devem ser inicializados com os dados que serão usados posteriormente. Os _arrays_ armazenam a temperatura (escala Fahrenheit) e o índice pluviomético médios da cidade de Curitiba nos meses 0 (Janeiro) a 11 (Dezembro), respectivamente:

```
int [] mediaTemp = {46, 48, 49, 50, 51, 53, 54, 55, 56, 55, 51, 47};
int [] mediaChuva = {5, 3, 3, 1, 1, 0, 0, 0, 0, 1, 3, 4};
```

Você começou a acompanhar o crescimento de uma planta em Janeiro (mês 0) e irá acompanhar o seu crescimento for um ano. Seu programa deverá manter um registro do número de centímetros que a planta cresce em cada mês _i_, armazenando o valor do crescimento em um _array_ de tamanho 12 chamado **novoCrescimento**.

Primeiro, seu programa deverá solicitar que o usuário informe as seguintes variáveis indicando as tolerâncias da planta. Essas variáveis serão usadas para computar a rapidez com que a planta pode crescer, se for o caso, em um determinado mês. Para fins de simplificação, assuma que todos os valores das variáveis são inteiros.


* Temperaturas mínimas e máximas para a planta
* Menor índice pluviométrico para a planta

```
> Informe a temperatura mínima para a planta: 47
> Informe a temperatura máxima para a planta: 60
> Informe a precipitação mínima para a planta: 0
```

Para cada mês _i_ de 0 a 11, calcule o _novoCrescimento[i]_ considerando o seguinte procedimento:

Se a média da temperatura para o mês _i_ é menor que o mínimo ou maior que o máximo, defina _novoCrescimento[i]_
como -1 (planta morre).

Caso contrário, defina _novoCrescimento[i]_ como sendo a precipitação média para o mês _i_ menos a mínima precipitação para a planta informada.

A planta deve começar com altura igual 0 centímetros. Para cada mês, calcule a altura atingida pela planta  no final do mês e imprima uma tabela conforme os exemplos abaixo. Exiba o mês, a temperatura média, a precipitação média, o novo crescimento e a altura atingida pela planta no fim de cada mês. Observe que a altura da planta nunca deve ser negativa, ou seja, a menor altura atingida deve ser sempre zero.

**Example Saída 1:**

```
> Informe a temperatura mínima para a planta: 47
> Informe a temperatura máxima para a planta: 60
> Informe a precipitação mínima para a planta: 0
> Mês Temp Chuva Cresceu Altura
> 0      46   5    -1      0
> 1      48   3     3      3
> 2      49   3     3      6
> 3      50   1     1      7
> 4      51   1     1      8
> 5      53   0     0      8
> 6      54   0     0      8
> 7      55   0     0      8
> 8      56   0     0      8
> 9      55   1     1      9
> 10     51   3     3     12
> 11     47   4     4     16
```

**Examplo Saída 2:**
```
> Informe a temperatura mínima para a planta: 45
> Informe a temperatura máxima para a planta: 60
> Informe a precipitação mínima para a planta: 1
> Mês Temp Chuva Cresceu Altura
> 0      46   5     4      4
> 1      48   3     2      6
> 2      49   3     2      8
> 3      50   1     0      8
> 4      51   1     0      8
> 5      53   0    -1      7
> 6      54   0    -1      6
> 7      55   0    -1      5
> 8      56   0    -1      4
> 9      55   1     0      4
> 10     51   3     2      6
> 11     47   4     3      9
```

**Examplo Saída 3:**
```
> Informe a temperatura mínima para a planta: 50
> Informe a temperatura máxima para a planta: 60
> Informe a precipitação mínima para a planta: 2
> Mês Temp Chuva Cresceu Altura
> 0      46   5     -1     0
> 1      48   3     -1     0
> 2      49   3     -1     0
> 3      50   1     -1     0
> 4      51   1     -1     0
> 5      53   0     -2     0
> 6      54   0     -2     0
> 7      55   0     -2     0
> 8      56   0     -2     0
> 9      55   1     -1     0
> 10     51   3      1     1
> 11     47   4     -1     0
```