### Funções

* Habilidade usada para se comunicar com os mortos.


### Macro para UO Steam

```
if not @findobject 'comida'
  headmsg 'Selecione uma comida'
  promptalias 'comida'
endif
if skill 'spirit speak' < 100.1
  useobject! 'comida'
  for 20
    useskill 'spirit speak'
    pause 2000
  endfor
else
  headmsg 'Skill Completa!'
  pause 3000
  stop
endif
```