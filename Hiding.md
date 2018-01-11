### Funções

* Skill utilizada para se ocultar;

### Macro para UO Steam

```
if not @findobject 'comida'
  headmsg 'Selecione uma comida'
  promptalias 'comida'
endif
while not dead
useobject 'comida'
for 20
warmode 'off'
useskill 'Hiding'
pause 3500
endfor
endwhile
```