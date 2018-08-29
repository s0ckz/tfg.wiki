### Funções

* Esta Skill é necessária para decifrar mapas do tesouro;
* Consulte o [[Sistema de Caça a Tesouros]];
* Cartography é uma [[Worker Skill]], ou seja, sobe até 70.1 com macro, até 95.1 com [[Power Scrolls]] e até 100.1 com [[Recipe Scrolls]].
* Para treinar a skill, deve ser utilizado rolled map.

### Macro para subir a Skill até 70.1 no UO Steam

```
if not @findobject 'lixeira'
  headmsg 'Selecione a lixeira'
  promptalias 'lixeira'
endif
if skill 'cartography' < 70.1
    usetype! '0x14ed' '0' 'backpack'
    pause '2800'
    while @findtype '0xe34' '48' 'backpack'
      moveitem! 'found' 'lixeira'
      pause 400
      useobject 'lixeira'
      pause 400
    endwhile
else
  headmsg 'Utilize Power Scrolls!'
  stop
endif
```