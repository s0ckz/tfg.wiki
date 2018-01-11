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
while not dead
useobject 'comida'
for 20
warmode 'off'
useskill 'Hiding'
pause 3500
useskill 'Stealth'
pause 3500
endfor
endwhile
```