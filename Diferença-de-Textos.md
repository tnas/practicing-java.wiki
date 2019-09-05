Elabore um programa que leia do teclado dois textos quaisquer de até 100 caracteres. Os textos digitados, com tamanhos n e m, (n,m ≤ 100), devem terminar com um caracter de quebra de linha ('\n') cada um.  Se o primeiro texto digitado ocorrer completamente no segundo, ele deve ser suprimido do segundo. Se houver mais de uma ocorrência do primeiro texto no segundo, apenas a primeira deve ser removida. Caso nenhuma ocorrência seja identificada, o segundo texto permanece o mesmo. Considere os textos sem acentuação.

**Entrada:**  Sua entrada deverá conter dois textos de tamanhos n e m, terminados pelo caracter de quebra de linha ('\n'). 

**Saída:** A impressão do segundo texto fornecido como entrada, com a primeira ocorrência do primeiro texto suprimida, se ela existir. Caso contrário, imprimir o texto tal como foi fornecido pela entrada.

**Exemplo de entrada:** 

ana

banana

**Exemplo de saída:**

bna

**Exemplo de entrada:** 

segunda prova

segunda avaliacao de programacao.

**Exemplo de saída:**

segunda avaliacao de programacao.