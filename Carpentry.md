### Funções

* Esta Skill é necessária para fabricar vários itens decorativos, containers dentre outras coisas principalmente de madeira;
* É preciso utilizar um Saw;
* Confira no site a [Tabela Carpentry](http://www.tfg.com.br/dw/tabela-skills-craft.html);
* Carpentry é uma [[Worker Skill]], ou seja, sobe até 70.1 com macro, até 95.1 com [[Power Scrolls]] e até 100.1 com [[Recipe Scrolls]].

### Macro para subir a Skill até 70.1 no UO Steam

```
if skill 'carpentry' < 70.1
  usetype! '0x1034' '0' backpack'  //saw
  @automenu! 'Carpentry' 'board'
  pause '2800'
else
  headmsg 'Utilize Power Scrolls!'
  stop
endif
```
ou

```
if skill 'carpentry' < 70.1
  usetype! '0x1034'  //saw
  @automenu! 'Carpentry' 'blank scroll' 'Blank scrolls' 'blank scroll'
  pause '3000'
else
  headmsg 'Utilize Power Scrolls!'
  stop
endif
```