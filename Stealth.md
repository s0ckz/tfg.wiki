### Funções

* Skill utilizada para caminhar oculto;
* É preciso utilizar primeiramente a skill [[Hiding]];
* Para utilizar e evoluir Stealth é preciso ter 80.0 de Hiding.

### Macro para UO Steam

```
if not @findobject 'comida'
  headmsg 'Selecione uma comida'
  promptalias 'comida'
endif
if skill 'hiding' < 80.0
  headmsg 'Macroar Hiding Primeiro!'
  stop
endif
while not dead
  if skill 'stealth' < 100.1
    useobject 'comida'
    for 20
      warmode 'off'
      useskill 'Hiding'
      pause 3500
      useskill 'Stealth'
      pause 3500
    endfor
  else
    headmsg 'Macro Finalizado!'
    pause 3000
    logoutbutton
  endif
endwhile
```