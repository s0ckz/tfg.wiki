### Funções

* Esta Skill é necessária para castar magias do Spell Book;
* Os reagente precisam estar na bag para castar magias;
* GM Magery não erra magias.

### Macro para subir a Skill até 100.1 no UO Steam

```
if counttype '0xf8c' '0' 'backpack' > 0
if mana <= 10
  @clearjournal
  pause 1000
  useskill 'meditation'
  pause 4000
  if @injournal 'Voce perdeu sua' 'system'
    replay
  endif
  while not mana == maxmana
  endwhile
endif
if skill 'magery' < 100.1
  cast "Magic Arrow"
  waitfortarget 15000
  target! 'self'
  pause '2000'
else
  headmsg 'Skill Completa!'
  stop
endif
else
  headmsg 'Acabou o reagente!'
  stop
endif
```