### Funções

* Pdoe ser usado para determinar o montante de mana que um oponente possui. 
* A skill também afeta vários spells, alteramdo o seu dano (similar a como Tactics aumenta o dano em combate corpo a corpo) ou o efeito/duração de um spell.
* Também tem um papel importante na defesa quando combinado com Anatomy.


### Macro para UO Steam

```
while not dead
if skill 'evaluating intelligence' < 100.1
  warmode 'off'
  useskill 'Evaluating Intelligence'
  waitfortarget 15000
  target! 'self'
  pause 3000
  else
    headmsg 'Macro concluido!'
    stop
  endif
endwhile
```