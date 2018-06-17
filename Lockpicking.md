### Funções

* Habilidade usada para abrir containers e portas fechadas.
* Para destrancar uma fechadura utilize a ferramenta lockpick.


### Macro para UO Steam

```
if skill 'lockpicking' < 100.1
  usetype! '0x14fb' '1601' 'backpack'
  waitfortarget 15000
  target! 'last'
  pause 4000
else
  headmsg 'Skill Completa!'
  stop
endif
```