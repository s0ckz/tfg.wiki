### Funções

* Esta Skill é necessária para fabricar bows, crossbow e flechas;
* É preciso utilizar uma dagger;
* Confira no site a [Tabela Bowcraft](http://www.tfg.com.br/dw/tabela-skills-craft.html);
* É possível fazer reparos em bows fabricadas que estejam danificadas;
* Bowcraft/Fletching é uma [[Worker Skill]], ou seja, sobe até 70.1 com macro, até 95.1 com [[Power Scrolls]] e até 100.1 com [[Recipe Scrolls]].

### Macro para subir a Skill até 70.1 no UO Steam

```
if skill 'bowcraft' < 70.1
  usetype! '0x1bd1' '0' 'backpack'
  @automenu! '' 'arrow'
  pause '3000'
else
  headmsg 'Utilize Power Scrolls!'
  stop
endif
```