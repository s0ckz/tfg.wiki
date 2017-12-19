### Funções

* Esta Skill é necessária para fabricar armaduras e armas principalmente;
* É preciso utilizar um Smith's Hammer;
* Confira no site a [Tabela Blacksmithy](http://www.tfg.com.br/dw/tabela-skills-craft.html);
* É possível fazer reparos em armaduras e armas fabricadas que estejam danificadas;
* Blacksmithy é uma [[Worker Skill]], ou seja, sobe até 70.1 com macro, até 95.1 com [[Power Scrolls]] e até 100.1 com [[Recipe Scrolls]].

### Macro simples para subir a Skill até 70.1 no UO Steam

```
if not @findobject 'comida'
  headmsg 'Selecione uma comida'
  promptalias 'comida'
endif
useobject 'comida'
if skill 'blacksmithy' < 70.1
  for 20
    usetype! '0x1bef'
    @automenu '' 'shaped'
    pause '2800'
  endfor
  else
  headmsg 'Utilize Power Scrolls!'
  stop
endif
```