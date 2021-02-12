Tendo em vista o funcionamento das máquinas de corte laser e as particularidades do processo, os arquivos que serão executados pela máquina devem ser preparados afim de minimizar a possibilidade de erros.   
Para isso os arquivos devem ser vetores, ou seja todos os traços ou curvas assim como todos pontos do desenho têm origem matemática. Devem ser salvos como arquivos que tenham compatibilidade com interpretadores CAD/CAM (CAD, em inglês, computer-aided design e “fabricação assistida por computador” CAM, em inglês, computer-aided manufacturing), como por exemplo arquivos com extensão `.dxf`, `.dwg`, `.cdr` entre outras.   
Devem também haver indicações, por meio de cores diferentes, quanto aos vetores que a máquina usará a potência do laser elevada, para cortar o material, ou usará a potência baixa com objetivo de apenas marcar ou gravar o material.   
Por último, é necessário ordenar as instruções de forma que nenhuma peça seja cortada por completo e saia da posição antes que todas cortes e gravações tenham sido executadas. Isso significa que o arquivo deve ser sinalizado por meio de cores para que primeiro sejam feitas todas as gravações, depois sejam cortadas as peças com corte que completo que não interferem em outros cortes, só então os cortes incompletos de todas as peças e por último os cortes que completam os cortes anteriores e fazem com que as peças caiam nas bandejas.

![](https://github.com/GuilhermeLaurente/XILOTRAMA/blob/main/cortes_todos.jpg)   
```
Vetores antes (preto) e depois (colorido) de serem preparados para o corte.   
Sendo que nos vetores coloridos, a cor verde representa os primeiros cortes,     
a cor amarela os cortes seguintes e a cor vermelha os últimos cortes.
```
***

**<** [anterior](https://github.com/GuilhermeLaurente/XILOTRAMA/wiki/Corte-Laser)   
**^** [voltar ao topo](https://github.com/GuilhermeLaurente/XILOTRAMA/wiki/Prepara%C3%A7%C3%A3o-dos-arquivos)      
**>** [próxima](https://github.com/GuilhermeLaurente/XILOTRAMA/wiki/Corte-Teste)   
