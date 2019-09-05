Considere um jogo em que um número inteiro entre 1 e 100 (inclusive) deve ser sorteado. No entanto, se for gerado um número com algarismos repetidos, essedeve ser ajustado para um novo valor.  A regra de ajuste de um número de algarismos repetidos considera que o valor ajustado deve ser igual ao valor do número, somado aovalor de seu algarismo. Exemplo: numero = 77 →  novo valor = 77 + 7 = 84. A regra de ajuste deve ser codificada como uma função no seu programa, chamada ajuste. Atenção: não será considerado como resposta, o ajuste manual dos números com algarismos repetidos. Considere ainda que o jogo possui p partidas e que cada partida termina apenas quando um número sorteado é formado por algarismos repetidos. Para cada partida, imprima cada número gerado até o número que foi ajustado. Imprima também a quantidade de números gerados sem ajuste. Ao final de todas as partidas, imprima aquela que gerou a maior quantidade de números sem repetição de algarismos, imprima também essa quantidade e a respectiva soma total de números gerados.

**Entrada:**  1 número inteiro positivo indicando o número de partidas p.

**Saída:** A impressão dos números gerados, assim como o número ajustado e a quantidade total de números gerados sem ajuste em cada partida. Ao final imprimir a mensagem que informa a partida com a maior quantidade de números sem repetição de algarismos, informando esse valor e sua respectiva soma total.

**Exemplo de entrada:** 2

**Exemplo de saída:**

Partida 1:

numero gerado = 84

numero gerado = 87

numero gerado = 78

numero gerado = 16

numero gerado = 94

numero gerado = 36

numero gerado = 87

numero gerado = 93

numero gerado = 50

numero gerado = 22

numero ajustado = 24

quantidade de numeros gerados sem ajuste: 10

Partida 2:

numero gerado = 63

numero gerado = 28

numero gerado = 91

numero gerado = 60

numero gerado = 64

numero gerado = 27

numero gerado = 41

numero gerado = 27

numero gerado = 73

numero gerado = 37

numero gerado = 12

numero gerado = 69

numero gerado = 68

numero gerado = 30

numero gerado = 83

numero gerado = 31

numero gerado = 63

numero gerado = 24

numero gerado = 68

numero gerado = 36

numero gerado = 30

numero gerado = 3

numero gerado = 23

numero gerado = 59

numero gerado = 70

numero gerado = 68

numero gerado = 94

numero gerado = 57

numero gerado = 12

numero gerado = 43

numero gerado = 30

numero gerado = 74

numero gerado = 22

numero ajustado = 24

quantidade de numeros gerados sem ajuste: 33

A   partida   2   gerou   a   maior   quantidade   de   numeros   sem repeticao de algarismos (33) com soma 1558.