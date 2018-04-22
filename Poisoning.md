### Funções

* Esta Skill é necessária para aplicar veneno em armas;
* O veneno é aplicado apenas em armas cortantes;
* Existe potions de Lesser Poison, Poison, Greater Poison e Deadly Poison;
* Poisoning é uma [[Worker Skill]], ou seja, sobe até 70.1 com macro, até 95.1 com [[Power Scrolls]] e até 100.1 com [[Recipe Scrolls]].
* GM Poisoning tem 20% a mais de chance de poisonar bichos (PvM) e também pode envenenar armas das 15 Gemas. 

### Macro para subir a Skill até 70.1 no UO Steam

* Coloque na mochila uma arma cortante, poções de lesser poison e cloth box with antidote.

```
if not @findobject 'poisoningarma'
  headmsg 'Selecione uma Arma'
  promptalias 'poisoningarma'
endif
if not @findobject 'suabackpack'
  headmsg 'Selecione sua mochila'
  promptalias 'suabackpack'
endif
if counttype '0xf0e' '73' 'backpack' > 0
  if skill 'poisoning' < 70.1
    @clearjournal
    useskill 'Poisoning'
    waitfortarget 15000
    target! 'poisoningarma'
    waitfortarget 15000
    targettype! '0xf0e' '73' //lesser poison
    pause 3000
    if @injournal 'Voce aplicou' 'system'
      usetype! 0x1422 'any' 'suabackpack' //<-----
      waitfortarget 15000
      target! 'poisoningarma'
      pause 2000
    endif
  else
    headmsg 'Utilize Power Scrolls!'
    pause 3000
    stop
  endif
else
  headmsg 'Acabaram as pocoes!'
  pause 3000
  stop
endif
```
### Tabela Poisoning

| Arma | Lesser Poison | Poison | Greater Poison | Deadly Poison |
| ------------- |:-------------:|:-------------:|:-------------:|:-------------:|
| Arma Comum | - | 50.0 | 60.0 | 70.0 |
| Arma Superior | - | 50.0 | 60.0 | 70.0 |
| Arma Excepcional | - | 50.0 | 60.0 | 70.0 |
| Arma Silver | - | 50.0 | 60.0 | 70.0 |
| Arma Blood | - | 50.0 | 60.0 | 70.0 |
| Arma Ruin | 75.0 | 75.0 | 75.0 | 75.0 |
| Arma Might | 80.0 | 80.0 | 80.0 | 80.0 |
| Arma Force | 85.0 | 85.0 | 85.0 | 85.0 |
| Arma Power | 90.0 | 90.0 | 90.0 | 90.0 |
| Arma Vanquish | 95.0 | 95.0 | 95.0 | 95.0 |