### Funções

* Skill utilizada para se ocultar;

### Macro para UO Steam

```
while not dead
  if skill 'hiding' < 100.1
      warmode 'off'
      useskill 'Hiding'
      pause 3500
  else
    headmsg 'Macro Finalizado!'
    stop
  endif
endwhile
```