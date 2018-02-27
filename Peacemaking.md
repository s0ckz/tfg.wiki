### Funções

* 

### Macro para UO Steam

```
if not @findobject 'animal'
  headmsg 'Selecione o animal'
  promptalias 'animal'
endif
if skill 'peacemaking' < 100.1
  useskill 'Peacemaking'
  waitfortarget 15000
  target! 'animal'
  pause 3000
else
  headmsg 'Skill Completa!'
  pause 3000
  stop
endif
```