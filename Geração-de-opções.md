O algoritmo desenvolvido para este projeto tem como objetivo simular o processo de criação dos trabalhos do artista Gastão Debreix conhecidas como tramas. Sendo assim, o código descrito toma como base 3 diretrizes principais observadas na prática do artista para gerar as opções de tramas: sobreposição de camadas, aleatoriedade de cores e tonalidades (tipos de madeiras no caso deste projeto) além da aleatoriedade dos vetores que compõe as tramas.   

### Aleatoriedade de cores e tonalidades

Afim de simular as tramas originais, foram escolhidas 8 tipos de madeiras diferentes para criar o contraste entre as camadas sobrepostas e os vetores de cada módulo da trama. As especificidades de cada madeira faz com elas tenhas cores e texturas únicas que desempenham a função das tintas usadas pelo artista nas obras que este projeto se propõe a simular.

![](https://github.com/GuilhermeLaurente/XILOTRAMA/blob/main/Madeiras.jpg)

```
      int rand1x1_1 = int(random(1, 9));
      PImage camada0 = TRAMAtudo[rand1x1_1];
      image(camada0, 310, 310, l, l);
```

### Aleatoriedade de vetores

![](https://github.com/GuilhermeLaurente/XILOTRAMA/blob/main/exemplo_vetores.jpg)

### Sobreposição de Camadas

Um dos fatores responsáveis pelo efeito obtido pelo artista é a sobreposição camadas, assim como o a diferença e contraste entre elas. Dessa forma, o código permite que o usuário controle através do mouse a quantidade de camadas sobrepostas, sendo no mínimo 1 camada e no máximo 4 camadas.

`int numeroCamadas = int(map(mouseY, 0, displayHeight, 1, 5));`   
 
`displayHeight` altura da tela em pixels   
`mouseY` variável que recebe a posição Y (altura) do ponteiro do mouse dentro da tela   
`map(mouseY, 0, displayHeight, 1, 5)` mapeia a variável 'mouseY' de 0 a altura da tela para de 1 a 5   
`int(map(mouseY, 0, displayHeight, 1, 5))` garante que o número mapeado seja um número inteiro   
`int numeroCamadas` define a variável 'numeroCamadas' como um número inteiro

![](https://github.com/GuilhermeLaurente/XILOTRAMA/blob/main/tramas_camadas.gif)

