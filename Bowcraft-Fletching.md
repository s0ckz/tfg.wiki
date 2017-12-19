### Funções

* Esta Skill é necessária para fabricar bows, crossbow e flechas;
* É preciso utilizar uma dagger;
* Confira no site a [Tabela Bowcraft](http://www.tfg.com.br/dw/tabela-skills-craft.html);
* É possível fazer reparos em bows fabricadas que estejam danificadas;
* Bowcraft/Fletching é uma [[Worker Skill]], ou seja, sobe até 70.1 com macro, até 95.1 com [[Power Scrolls]] e até 100.1 com [[Recipe Scrolls]].

### Macro simples para subir a Skill até 70.1 no UO Steam

```
if not @findobject 'comida'
  headmsg 'Selecione uma comida'
  promptalias 'comida'
endif
if not @findobject 'penas'
  headmsg 'Selecione as penas'
  promptalias 'penas'
endif
useobject! 'comida'
if skill 'bowcraft' < 70.1
  for 20
    useobject! 'penas'
    @automenu '' 'arrow'
    pause '3000'
  endfor
else
  headmsg 'Utilize Power Scrolls!'
  stop
endif
```