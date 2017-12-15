### Descrição

* 

### Macros básicos para PvP no UO Steam

```
//magic arrow no ultimo alvo
cast "Magic Arrow"
waitfortarget 1500
target! 'last'
```
```
//paralyze no ultimo alvo
cast "Paralyze"
waitfortarget 1500
target! 'last'
```
```
//equipar arma e atacar o ultimo alvo
clearhands 'both'
if not findalias 'arma'
  setalias 'arma'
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
cast "Magic Arrow" 
waitfortarget 1500 
targettype! '0xf02' '0'
```