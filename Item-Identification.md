### Funções

* Habilidade usada para identificar o valor NPC dos Itens e os ingredientes necessários para fabricação.


### Macro para UO Steam

```
if not @findobject 'comida'
  headmsg 'Selecione uma comida'
  promptalias 'comida'
endif
useobject 'comida'
while not dead
if skill 'item identification' < 100.1
for 20
  useskill 'Item Identification'
  waitfortarget 1500
  targettype! '0x9f2'    //qualquer item na sua backpack
  pause 2000
enfor
  else
    headmsg 'Utilize Power Scrolls!'
    stop
  endif
endwhile
```