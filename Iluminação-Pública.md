A companhia de energia elétrica de uma cidade faz relatórios periódicos para monitorar a qualidade da iluminação pública das ruas. Mais do que registrar o total de lâmpadas queimadas de uma rua, o interesse é identificar se há lâmpadas queimadas em sequência, afetando de forma mais dramática a iluminação. Periodicamente a companhia monitora a situação das lâmpadas dos postes de cada rua, registrando uma sequencia de caracteres de tamanho igual ao número de postes da rua. A sequencia possui apenas os caracteres 'L' (indicando que a lâmpada está ok) e 'D' (indicando que ela está queimada). Seu programa deve ler os caracteres 'L' ou 'D', que representam a situação de um poste, da entrada padrão (um por vez) enquanto existirem postes para serem representados. Além disso, deve identificar as sequências de lâmpadas queimadas, indicando os tamanhos delas. Informe também o tamanho da sequencia de entrada e da
maior sequencia de lâmpadas queimadas encontrada.

**Entrada:** sequencia de caracteres 'L' e 'D'.

**Saída:** tamanho dos blocos de lâmpadas queimadas encontrados. Na linha seguinte, informar o tamanho da sequencia de entrada e o valor do maior bloco de lâmpadas queimadas encontrado.

**Exemplo de Entrada:**

`LDLDDDLDDLDDDDDDDLDL`

**Exemplo de Saída:**

`1 3 2 7 1`

`20 7`

**Exemplo de Entrada:**

`LDLDDDLDDLDDDDDDDDLDDDDLDDLLLLLDDDDDDLLL`

**Exemplo de Saída:**

`1 3 2 8 4 2 6`

`40 8`

**Exemplo de Entrada:**

`LDDLLLLLLLLLLDDDLLLLLLLLLLLLLLLLLLDLDLDLLLL`

**Exemplo de Saída:**

`2 3 1 1 1`

`43 3`