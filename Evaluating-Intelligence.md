### Funções

* Pdoe ser usado para determinar o montante de mana que um oponente possui. 
* A skill também afeta vários spells, alteramdo o seu dano (similar a como Tactics aumenta o dano em combate corpo a corpo) ou o efeito/duração de um spell.
* Também tem um papel importante na defesa quando combinado com Anatomy.


### Macro para UO Steam

```
if not @findobject 'comida'
  headmsg 'Selecione uma comida'
  promptalias 'comida'
endif
useobject 'comida'
while not dead
if skill 'evaluating intelligence' < 100.1
for 20
  warmode 'off'
  useskill 'Evaluating Intelligence'
  waitfortarget 15000
  target! 'self'
  pause 3000
endfor
  else
    headmsg 'Macro concluido!'
    stop
  endif
endwhile
```