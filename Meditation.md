### Funções

* Esta Skill é utilizada para subir mana;
* Pode ser utilizado o macro de [[Inscription]] para evoluir a skill;


### Macro para subir a Skill até 100.1 no UO Steam

```
if skill 'Meditation' < 100.1
  @usetype! '0x1f03' 'any' 'backpack'
  pause 200
  useskill 'meditation'
  pause 2000
  msg '.strip'
  pause 2000
else
  headmsg 'Skill Completa!'
  pause 2000
  stop
endif
```
