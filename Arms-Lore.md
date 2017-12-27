### Funções

* Influência na qualidade de armas craftadas;
* Reduz a chance de dano em armas equipadas ao bater.

### Macro para UO Steam

```
if not @findobject 'arma-arms-lore'
  headmsg 'Selecione uma arma'
  promptalias 'arma-arms-lore'
endif
if not @findobject 'comida'
  headmsg 'Selecione uma comida'
  promptalias 'comida'
endif
while not dead
useobject 'comida'
if skill 'arms lore' < 100.1
  warmode 'off'
  msg 'guards'
  autotargetobject 'arma-arms-lore'
  useskill 'Arms Lore'
  clearjournal
  for 30
    if @injournal 'certo' or @injournal 'repair'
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