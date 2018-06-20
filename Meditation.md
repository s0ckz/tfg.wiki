### Funções

* Esta Skill é utilizada para subir mana;
* Pode ser utilizado o macro de [[Inscription]] para evoluir a skill;


### Macro para subir a Skill até 100.1 no UO Steam

```
if skill 'Meditation' < 100.1
  while mana 'self' > int 'self'
    pause 2000
    replay
  endwhile
  @usetype! '0x1f03' 'any' 'backpack'  //Robe of Bless
  pause 200
  useskill 'meditation'
  pause 500
  msg '.strip'
  pause 1000
else
  headmsg 'Skill Completa!'
  pause 2000
  stop
endif

```
