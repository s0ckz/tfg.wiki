### Funções

* Esta Skill é necessária para fabricar armaduras e armas principalmente;
* É preciso utilizar um Smith's Hammer;
* Confira no site a [Tabela Blacksmithy](http://www.tfg.com.br/dw/tabela-skills-craft.html);
* É possível fazer reparos em armaduras e armas fabricadas que estejam danificadas;
* Blacksmithy é uma [[Worker Skill]], ou seja, sobe até 70.1 com macro, até 95.1 com [[Power Scrolls]] e até 100.1 com [[Recipe Scrolls]].
* Quando GM (100% sem ajuda de nenhum item), há chances de criar pedaços de plate ou escudo excepcionais: cada peça ou escudo darão +5 de armadura - influencia no PVP e PVM;
* Quando GM (100% sem ajuda de nenhum item), não erra no craft caso esteja satisfeito (em relação a comida);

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

### Tabela de Armas Revestidas com Ingots

| Ingot | Dano PvM | Craft Forge | Skill BS | Ingot Revestimento |
| ------------- |:-------------:|:-------------:|:-------------:|:-------------:|
| Rusty | +1 | 700 iron, 1000 ceramic, 100 rusty, 50 logs | 76,0 | +42,0% |
| Old Copper | +2 | 700 iron, 1000 ceramic, 100 old copper, 50 logs | 78,0 | +45,5% |
| Dull Copper | +3 | 700 iron, 1000 ceramic, 100 dull copper, 50 logs | 80,0 | +45,0% |
| Copper | +4 | 700 iron, 1000 ceramic, 100 copper, 50 logs | 82,0 | +48,0% |
| Bronze | +5 | 700 iron, 1000 ceramic, 100 bronze, 50 logs | 84,0 | +50,0% |
| Shadow | +6 | 700 iron, 1000 ceramic, 100 shadow, 50 logs | 86,0 | +51,5% |
| Agapite | +7 | 700 iron, 1000 ceramic, 100 agapite, 50 logs | 88,0 | +54,5% |
| Rose | +8 | 700 iron, 1000 ceramic, 100 rose, 50 logs | 90,0 | +57,0% |
| Valorite | +9 | 700 iron, 1000 ceramic, 100 valorite, 50 logs | 94,0 | +60,5% |
| Verite | +10 | 700 iron, 1000 ceramic, 100 verite, 50 logs | 96,0 | +62,5% |
| Blood Rock | +11 | 700 iron, 1000 ceramic, 100 bloodrock, 50 logs | 100,0 | +66,5% |
| Black Rock | +13 | 700 iron, 1000 ceramic, 100 blackrock, 50 logs | 101,0 | +70,0% |
| Mytheril | +16 | 700 iron, 1000 ceramic, 100 mytheril, 50 logs | 102,5 | +85,0% |
| Adamantium | +20 | 700 iron, 1000 ceramic, 100 adamantium, 50 logs | 105,0 | +100,0% |