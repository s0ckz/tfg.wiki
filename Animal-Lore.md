### Funções

* Influência na quantidade de vida curada ao utilizar a skill [[Veterinary]].

### Macro para UO Steam

```
if not @findobject 'comida'
  headmsg 'Selecione uma comida'
  promptalias 'comida'
endif
while not dead
useobject 'comida'
if skill 'animal lore' < 100.1
  warmode 'off'
  msg 'guards'
  autotargetself
  useskill 'Animal Lore'
  clearjournal
  for 30
    if @injournal 'identificar' or @injournal 'looks'
      break
    endif
    pause 100
  endfor
else
    headmsg 'Macro concluido!'
    stop
endif
endwhile
```