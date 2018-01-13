### Funções

* A identificação do sabor permite que os jogadores detectem o conteúdo de um barril de poção desconhecido ou se o alimento tenha sido aplicado a ele. É considerado uma habilidade inútil e os poucos jogadores que o realizam fazem isso principalmente por razões de interpretação de papéis.


### Macro para UO Steam

```
while not dead
if skill 'taste identification' < 100.1
  useskill 'Taste Identification'
  waitfortarget 1500
  targettype! '0x9f2'    //qualquer item na sua backpack
  pause 2000
  else
    headmsg 'Macro concluido!'
    stop
  endif
endwhile
```