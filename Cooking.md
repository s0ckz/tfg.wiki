### Funções

* Esta Skill é necessária para cozinhar comida;
* É preciso utilizar uma Frypan;
* Confira no site a [Tabela Cooking](http://www.tfg.com.br/dw/tabela-skills-craft.html);
* Cooking é uma [[Worker Skill]], ou seja, sobe até 70.1 com macro, até 95.1 com [[Power Scrolls]] e até 100.1 com [[Recipe Scrolls]].

### Macro simples para subir a Skill até 70.1 no UO Steam

```
if not @findobject 'comida'
  headmsg 'Selecione uma comida'
  promptalias 'comida'
endif
useobject! 'comida'
if skill 'cooking' < 70.1
  for 20
    usetype! '0x97f'
    @automenu '' 'fish'
    pause '2800'
  endfor
else
  headmsg 'Utilize Power Scrolls!'
  stop
endif
```
* Macro de fishing cozinhando peixe cru fatiado. Esteja perto de um forno.
* O Objeto selecionado "comida" é para comer durante o macro, escolha um alimento qualquer diferente do peixe fatiado para não ocorrer erros no macro.