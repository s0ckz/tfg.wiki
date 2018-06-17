### Funções

* Esta Skill é necessária para fabricar poções e encher Kegs;
* É preciso utilizar um Mortar and Pestle;
* Confira no site a [Tabela Alchemy](http://www.tfg.com.br/dw/tabela-skills-craft.html);
* Coloque os ingredientes necessários na mochila, potes vazios e utilize o Mortar para fazer as poções;
* Alchemy é uma [[Worker Skill]], ou seja, sobe até 70.1 com macro, até 95.1 com [[Power Scrolls]] e até 100.1 com [[Recipe Scrolls]].
* Para fazer Kegs de 100 e de 1000 poções é preciso utilizar o Advanced Alchemy Kit;
* 1 clique no kit abre o menu para adicionar os reagentes;
* 2 cliques no kit abre o menu de fabricação das kegs;
* Não se esqueça de colocar um empty keg na bag.

![alchemy](https://user-images.githubusercontent.com/34516062/35585946-83eb90a8-05e0-11e8-93d7-2df1e0aa88f7.jpg)

### Macro para subir a Skill até 70.1 no UO Steam

```
if skill 'alchemy' < 70.1
  usetype! '0xf88' '0' 'backpack' //nightshade
  @automenu! 'Alchemy Menu' 'Lesser Poison'
  pause '2800'
else
  headmsg 'Utilize Power Scrolls!'
  stop
endif
```

* Coloque na mochila apenas o reagente nightshade, empty bottles e o mortar.