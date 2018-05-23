### Descrição

* 

### Macros básicos para PvP no UO Steam

```
//auto attack
@getenemy 'enemy' 'murderer' 'criminal' 'nearest'
if @inrange 'enemy' 15
  attack 'enemy'
endif
```
```
//magic arrow no inimigo
autotargetenemy!
cast "Magic Arrow"
```
```
//paralyze no inimigo
autotargetenemy!
cast "Paralyze"
```
```
//equipar arma e atacar o ultimo alvo
clearhands 'both'
if not findalias 'arma'
  headmsg 'Selecione uma arma'
  promptalias 'arma'
else
  equipitem! 'arma' 2
  pause 400
  attack 'last'
endif
```
```
//bandagem self
usetype '0xe21'
waitfortarget 1500
target! 'self'
```
```
//tomar life boost potion
usetype '0xf82' '38'
```
```
//explodir lasser explosion na bag
if @autotargettype 0xf02
  cast 'Magic Arrow'
else
  autotargetself
  cast 'Dispel'
endif
```
```
//recall
msg '.inv'
msg '.recall 1,2' //pagina 1 runa 2
```
