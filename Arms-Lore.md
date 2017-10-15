### Funções

* Influência na qualidade de armas craftadas;
* Reduz a chance de dano em armas equipadas ao bater.

### Macro para UO Steam

```
if not @findobject 'arma-arms-lore'
  promptalias 'arma-arms-lore'
endif
while not dead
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
endwhile
```