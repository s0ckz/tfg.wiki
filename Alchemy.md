### Funções

* Esta Skill é necessária para fabricar poções e encher Kegs;
* É preciso utilizar um Mortar and Pestle;
* Confira no site a [Tabela Alchemy](http://www.tfg.com.br/dw/tabela-skills-craft.html);
* Coloque os ingredientes necessários na mochila, potes vazios e utilize o Mortar para fazer as poções;
* Alchemy é uma [[Worker Skill]], ou seja, sobe até 70.1 com macro, até 95.1 com [[Power Scrolls]] e até 100.1 com [[Recipe Scrolls]].

### Macro simples para subir a Skill até 70.1 no UO Steam

```
if not @findobject 'comida'
  headmsg 'Selecione uma comida'
  promptalias 'comida'
endif
useobject 'comida'
if skill 'alchemy' < 70.1
  for 20
    usetype! '0xf87' //nightshade
    @automenu '' 'Lesser Poison'
    pause '2800'
  endfor
  else
  headmsg 'Utilize Power Scrolls!'
  stop
endif
```

* Coloque na mochila apenas a comida, o reagente nightshade, empty bottles e o mortar.