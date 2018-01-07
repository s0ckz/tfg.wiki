### Funções

* Habilidade usada para procurar na região por outros players, por NPC's, animais ou monstros.


### Macro para UO Steam

```
if not @findobject 'comida'
  headmsg 'Selecione uma comida'
  promptalias 'comida'
endif
if skill 'tracking' < 100.1
  useobject! 'comida'
  for 10
    useskill 'tracking'
    @automenu '' 'Players'
    pause 3200
  endfor
else
  headmsg 'Skill Completa!'
  pause 5000
  stop
endif
```