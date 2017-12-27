### Funções

* Habilidade pela qual um jogador pode deduzir certos detalhes de informações sobre outros personagens ou objetos. Raramente é usado pelos jogadores e é considerado uma habilidade inútil. Os poucos jogadores que realizam essa habilidade fazem isso principalmente para fins de roleplay. A partir da publicação 72, tornou-se uma habilidade inestimável para ganhar a virtude da Honestidade.


### Macro para UO Steam

```
if not @findobject 'comida'
  headmsg 'Selecione uma comida'
  promptalias 'comida'
endif
useobject 'comida'
while not dead
if skill 'forensic evaluation' < 100.1
for 20
  useskill 'Forensic Evaluation'
  waitfortarget 1500
  target! 'last'
  pause 2000
endfor
  else
    headmsg 'Macro concluido!'
    stop
  endif
endwhile
```