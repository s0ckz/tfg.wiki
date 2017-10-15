### Funções

* Influência na qualidade de armas craftadas;
* Reduz a chance de dano em armas equipadas ao bater.

### Macro para UO Steam

```
while not dead
  warmode 'off'
  msg 'guards'
  autotargetself
  useskill 'Anatomy'
  clearjournal
  for 30
    if @injournal 'identificar' or @injournal 'looks'
      break
    endif
    pause 100
  endfor
endwhile
```