### Funções

* Esta Skill é necessária para fazer scrolls de magias;
* É preciso utilizar blank scroll e os reagentes específicos para cada magia;
* Confira no site a [Tabela Inscription](http://www.tfg.com.br/dw/tabela-skills-craft.html);
* Inscription é uma [[Worker Skill]], ou seja, sobe até 70.1 com macro, até 95.1 com [[Power Scrolls]] e até 100.1 com [[Recipe Scrolls]].

### Macro para subir a Skill até 70.1 no UO Steam

#### Instruções do macro:

* Rode o macro em um local seguro com um baú no chão;
* Tenha na mochila: blank scrolls, reagentes e comida;
* Este macro especificamente faz scrolls de Magic Arrow que consome apenas Sulfurous Ash;
* Posição ideal como na imagem:

![inscript](https://user-images.githubusercontent.com/34516062/34085613-91ba53c8-e37a-11e7-964c-79096d07fa58.jpg)


```
if not @findobject 'blankscrolls'
  headmsg 'Selecione as blank scrolls'
  promptalias 'blankscrolls'
endif
if not @findobject 'comida'
  headmsg 'Selecione uma comida'
  promptalias 'comida'
endif
if not @findobject 'scrollcontainer'
  headmsg 'Selecione o container'
  promptalias 'scrollcontainer'
endif
if mana <= 10
  @clearjournal
  useobject 'comida'
  pause 1000
  useskill 'meditation'
  pause 4000
  if @injournal 'Voce perdeu sua' 'system'
    replay
  endif
  while not mana == maxmana
  endwhile
endif
if skill 'inscription' < 70.1
  useobject! 'blankscrolls'
  @automenu '' 'Magic Arrow'
  pause '3000'
  while @findtype '0x1f32' '0' 'backpack'
  moveitem! 'found' 'scrollcontainer'
  pause 400
  endwhile
else
  headmsg 'Utilize Power Scrolls!'
  stop
endif
```

* O macro funciona fazendo scrolls de Magic Arrow até a mana chegar em 10 pts, quando então começa a meditar. De certa forma irá subir a skill [[Meditation]] também. Enquanto as scrolls são feitas, vão sendo colocadas no container.