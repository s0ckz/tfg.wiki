### Funções

* Habilidade pela qual um jogador pode deduzir certos detalhes de informações sobre outros personagens ou objetos. Raramente é usado pelos jogadores e é considerado uma habilidade inútil. Os poucos jogadores que realizam essa habilidade fazem isso principalmente para fins de roleplay. A partir da publicação 72, tornou-se uma habilidade inestimável para ganhar a virtude da Honestidade.


### Macro para UO Steam

```
while not dead
if skill 'forensic evaluation' < 100.1
  useskill 'Forensic Evaluation'
  waitfortarget 15000
  target! 'last'
  pause 1300
  else
    headmsg 'Macro concluido!'
    stop
  endif
endwhile
```