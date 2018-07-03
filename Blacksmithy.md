### Funções

* Esta Skill é necessária para fabricar armaduras e armas principalmente;
* É preciso utilizar um Smith's Hammer;
* Confira no site a [Tabela Blacksmithy](http://www.tfg.com.br/dw/tabela-skills-craft.html);
* É possível fazer reparos em armaduras e armas fabricadas que estejam danificadas;
* Blacksmithy é uma [[Worker Skill]], ou seja, sobe até 70.1 com macro, até 95.1 com [[Power Scrolls]] e até 100.1 com [[Recipe Scrolls]].

### Macro para subir a Skill até 70.1 no UO Steam

```
if skill 'blacksmithy' < 70.1
  usetype! '0x1bef' '0' 'backpack'
  @automenu! 'Blacksmithing' 'Shaped Iron'
  pause '1800'
else
  headmsg 'Utilize Power Scrolls!'
  stop
endif
```

### Tabela de Armas Banhadas

| Ingot | Dano PvM | Craft Forge | Skill BS | Revestimento |
| ------------- |:-------------:|:-------------:|:-------------:|:-------------:|
| Rusty | +1 | 700 iron, 1000 ceramic, 100 rusty | 76,0 | 45,5% |