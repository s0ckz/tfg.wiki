### Funções

* Habilidade usada para que jogadores direcionem o movimento de qualquer criatura tamável. Elas podem ser movidos para um local específico.
* Para movimentar animais é preciso utilizar um crook.


### Macro para UO Steam

```
if not @findobject 'animal'
  headmsg 'Selecione o animal'
  promptalias 'animal'
endif
if not @findobject 'crook'
  headmsg 'Selecione o crook'
  promptalias 'crook'
endif
if not @findobject 'comida'
  headmsg 'Selecione uma comida'
  promptalias 'comida'
endif
if skill 'herding' < 100.1
  useobject 'comida'
  useobject 'crook'
  waitfortarget 1500
  target! 'animal'
  pause 200
  waitfortarget 1500
  targettileoffset! 0 -2 0
  pause 6000
  msg 'all come'
  pause 3000
else
  headmsg 'Skill Completa!'
  pause 3000
  stop
endif

```