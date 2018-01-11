### Funções

* Skill utilizada para se ocultar;

### Macro para UO Steam

```
if not @findobject 'comida'
  headmsg 'Selecione uma comida'
  promptalias 'comida'
endif
while not dead
  if skill 'hiding' < 100.1
    useobject 'comida'
    for 20
      warmode 'off'
      useskill 'Hiding'
      pause 3500
    endfor
  else
    headmsg 'Macro Finalizado!'
    pause 3000
    logoutbutton
  endif
endwhile
```