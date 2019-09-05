Considere a realização de um concurso para seleção de candidatos para v novas vagas de uma empresa. O concurso consistiu de uma prova e até 200 inscrições eram aceitas para sua realização. A identificação de cada candidato inscrito foi feita exclusivamente pelo seu número de inscrição (valor inteiro positivo). As notas obtidas pelos candidatos (de 0 a 10) foram representadas por números reais. Considerando essas informações, ajude os organizadores do concurso a calcular o resultado final. Desta forma, o seu programa deve:

a) ler pelo teclado o número total de inscrições n (n≤ 200) e o número de vagas v (v≤100).

b) conter a função preencheDados, que leia pelo teclado as informações de cada uma das n inscrições, com o número de inscrição de cada aluno e a sua respectiva nota obtida na prova. Além disso, essa função deve armazenar essas informações respectivamente em dois vetores de nomes: inscritos, formado por números inteiros e notas, formado por números reais. 

c) conter a função classificatoria, que calcule e imprima o número total de candidatos classificados e a média das notas obtidas. A média deve ser impressa com duas casas decimais. Considere que a prova é eliminatória  e a nota de corte é 7,0 (sete). 

d) conter a função ranking, que imprima na tela a lista dos números de inscrição dos v(no máximo) candidatos classificados, ordenada pelo valor da nota. 

e) Se o número de candidatos classificados for menor do que v, então imprima o número de vagas ociosas.

**Exemplo de entrada:** 

4 10

2341 8.9

2543 9.5

2544 5.7

2548 7.1

**Exemplo de saída:**

3 8.50

2543 9.50

2341 8.90

2548 7.10

Numero de vagas ociosas: 7