O algoritmo desenvolvido para este projeto tem como objetivo simular o processo de criação dos trabalhos do artista Gastão Debreix conhecidas como tramas. Sendo assim, o código descrito toma como base 3 diretrizes principais observadas na prática do artista para gerar as opções de tramas: sobreposição de camadas, aleatoriedade de cores e tonalidades (tipos de madeiras no caso deste projeto) além da aleatoriedade dos vetores que compõe as tramas.   

### Aleatoriedade de cores e tonalidades

Assim como nas tramas originais, foram escolhidas 8 tipos de madeiras diferentes para criar o contraste entre as camadas sobrepostas e os vetores de cada módulo da trama. As especificidades de cada madeira faz com elas tenham cores e texturas únicas que desempenham a função das tintas usadas pelo artista nas obras que este projeto se propõe a simular.

![](https://github.com/GuilhermeLaurente/XILOTRAMA/blob/main/Madeiras.jpg)

Sendo assim, a primeira camada ou `camada0` é sempre definida pelo sorteio destes tipos de madeira:

```
      int posicaoLista = int(random(1, 9));
      PImage camada0 = TRAMAcores[posicaoLista];
      image(camada0, x, y, l, l);
```

`int posicaoLista` define a variável `posicaoLista` como um número inteiro    
`int(random(1, 9))` sorteia um número inteiro entre 1 e 8   
`PImage camada0 = TRAMAcores[posicaoLista];` define a variável `camada0` como uma imagem que recebe um "cor" dentro da lista fornecida   
`image(camada0, x, y, l, l);` executa a imagem na tela segundo a variável `camada0` na posição `x`,`y` com as dimensões `l`,`l`

### Aleatoriedade de vetores

Da mesma maneira que as cores, ou tipos de madeiras, foram selecionados 45 vetores diferentes fornecidos pelo artista que foram retirados de fragmentos de diversos materiais impressos como revistas, embalagens, panfletos, entre outros, e posteriormente ampliados. Estes vetores servem de máscaras para as cores que compõe as tramas, de forma que combinação entre as madeiras e os vetores aumenta ainda mais as possibilidades de sorteio em cada camada.

![](https://github.com/GuilhermeLaurente/XILOTRAMA/blob/main/exemplo_vetores.jpg)

Para todas as camadas além da `camada0` é sorteada uma trama dentre uma lista com todos os vetores como máscara em cada um dos tipos de madeiras. Para isso a lista de vetores foi organizada para que o dígito das unidades fosse destinados aos 8 tipos de madeiras enquanto os dígitos das dezenas e centenas destinadas aos 45 vetores, formando ao todo uma lista de aproximadamente 450 opções:

```
      int madeiras = int(random(1, 9);

      int vetores = int(random(1,46) * 10;

      int posicaoLista = vetores + madeiras;
      PImage camadaK = TRAMAvetores_cores[posicaoLista];
      image(camadaK, x, y, l, l);
```

`int madeiras` define a variável `madeiras` como um número inteiro    
`int(random(1, 9))` sorteia um número inteiro entre 1 e 8   

`int vetores` define a variável `vetores` como um número inteiro    
`int(random(1, 46)) * 10` sorteia um número inteiro entre 1 e 46 e multiplica por 10 para usar apenas as dezenas e centenas deixando as unidades livres para o sorteio da variável `madeiras`    

`int posicaoLista` define a variável `posicaoLista` como um número inteiro    
`vetores + madeiras` soma o sorteio da variável `vetores` com o sorteio da variável `madeiras`   
`PImage camadaK = TRAMAvetores_cores[posicaoLista];` define a variável `camadaK` como uma imagem entre a lista de vetores
`image(camadaK, x, y, l, l);` executa a imagem na tela segundo a variável `camadaK` na posição `x`,`y` com as dimensões `l`,`l`

### Sobreposição de Camadas

Um dos fatores responsáveis pelo efeito obtido pelo artista é a sobreposição camadas, assim como o a diferença e contraste entre elas. Dessa forma, o código permite que o usuário controle através do mouse a quantidade de camadas sobrepostas, sendo no mínimo 1 camada e no máximo 4 camadas.

`int numeroCamadas = int(map(mouseY, 0, displayHeight, 1, 5));`   
 
`displayHeight` altura da tela em pixels   
`mouseY` variável que recebe a posição `y` (altura) do ponteiro do mouse dentro da tela   
`map(mouseY, 0, displayHeight, 1, 5)` mapeia a variável `mouseY` do intervalo de 0 a altura da tela para o intervalo de 1 a 5   
`int(map(mouseY, 0, displayHeight, 1, 5))` garante que o número mapeado seja um número inteiro   
`int numeroCamadas` define a variável `numeroCamadas` como um número inteiro

![](https://github.com/GuilhermeLaurente/XILOTRAMA/blob/main/tramas_camadas.gif)


***

**<** [anterior](https://github.com/GuilhermeLaurente/XILOTRAMA/wiki/Defini%C3%A7%C3%A3o-da-Trama)   
**^** [voltar ao topo](https://github.com/GuilhermeLaurente/XILOTRAMA/wiki/Gera%C3%A7%C3%A3o-de-op%C3%A7%C3%B5es)      
**>** [próxima](https://github.com/GuilhermeLaurente/XILOTRAMA/wiki/Sele%C3%A7%C3%A3o-das-Tramas)   