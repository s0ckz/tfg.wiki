### Funções

* Influência no dano;
* É obrigado ser GM para [[Power Blows]];
* Possibilita ressuscitar players a partir de 85% de Skill com bandagens. É necessário ter 85% ou mais de [[Healing]] também.

### Macro para UO Steam

```
while not dead
if skill 'anatomy' < 100.1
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
else
    headmsg 'Utilize Power Scrolls!'
    stop
endif
endwhile
```