### Funções

* Habilidade usada para detectar player em hiding.


### Macro para UO Steam

```
if skill 'detecting hidden' < 100.1
  useskill 'Detecting Hidden'
  pause 2000
else
  headmsg 'Skill Completa!'
  stop
endif
```