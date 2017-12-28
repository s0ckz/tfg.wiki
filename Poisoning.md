### Funções

* Esta Skill é necessária para aplicar veneno em armas;
* É preciso utilizar uma poção de Poison Potion em uma arma cortante;
* Existe potions de Lesser Poison, Poison, Great Poison e Deadly Poison;
* Poisoning é uma [[Worker Skill]], ou seja, sobe até 70.1 com macro, até 95.1 com [[Power Scrolls]] e até 100.1 com [[Recipe Scrolls]].

### Macro para subir a Skill até 70.1 no UO Steam

* Coloque na mochila uma arma cortante, comida, poções de lesser poison e cloth box with antidote.

```
if not @findobject 'poisoningarma'
  headmsg 'Selecione uma Arma'
  promptalias 'poisoningarma'
endif
if not @findobject 'comida'
  headmsg 'Selecione uma comida'
  promptalias 'comida'
endif
if skill 'poisoning' < 70.1
  @clearjournal
  useskill 'Poisoning'
  waitfortarget 15000
  target! 'poisoningarma'
  waitfortarget 15000
  targettype! '0xf0e' '73' //lesser poison
  pause 3000
  if @injournal 'Voce aplicou' 'system'
    useobject! 'comida'
    pause 1000
    usetype! 0x1422 'any' 0x4011be18 //cloth box with antidote
    waitfortarget 15000
    target! 'poisoningarma'
    pause 2000
  endif
else
  headmsg 'Utilize Power Scrolls!'
  stop
endif
```
