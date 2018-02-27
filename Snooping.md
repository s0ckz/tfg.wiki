### Funções

* Habilidade usada para abrir mochila de outros players.


### Macro para UO Steam

```
if not @findalias 'bagssnooping'
  headmsg 'Selecione a bag de outro player'
  promptalias 'bagssnooping'
endif
if skill 'snooping' < 100.1
  useobject 'bagssnooping'
  pause 2200
else
  headmsg 'Skill Completa!'
  pause 3000
  stop
endif

```