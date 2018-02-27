### Funções

* Habilidade usada para implorar algo para um NPC.


### Macro para UO Steam

* Use a skill em um NPC uma vez, depois ligue o macro.

```
if skill 'begging' < 100.1
  useskill 'Begging'
  waitfortarget 15000
  target! 'last'
  pause 2500
else
  headmsg 'Skill Completa!'
  pause 3000
  stop
endif
```