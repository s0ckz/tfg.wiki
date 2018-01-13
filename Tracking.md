### Funções

* Habilidade usada para procurar na região por outros players, por NPC's, animais ou monstros.


### Macro para UO Steam

```
if skill 'tracking' < 100.1
  for 10
    warmode 'off'
    useskill 'tracking'
    @automenu '' '' '' ''
    pause 3500
    warmode 'on'
  endfor
else
  headmsg 'Skill Completa!'
  pause 3000
  logoutbutton
endif
```