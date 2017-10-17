### Funções

* Influência na quantidade de vida curada ao utilizar a skill [[Veterinary]].

### Macro para UO Steam

```
while not dead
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
endwhile
```