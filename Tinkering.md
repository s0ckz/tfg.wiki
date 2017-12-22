### Funções

* Esta Skill é necessária para fabricar anéis, colares, braceletes e diversos itens;
* É preciso utilizar tinker tools;
* Confira no site a [Tabela Tinkering](http://www.tfg.com.br/dw/tabela-skills-craft.html);
* Tinkering é uma [[Worker Skill]], ou seja, sobe até 70.1 com macro, até 95.1 com [[Power Scrolls]] e até 100.1 com [[Recipe Scrolls]].

### Macro simples para subir a Skill até 70.1 no UO Steam

#### Instruções do macro:

* Rode o macro em um local seguro com um baú no chão;
* Tenha na mochila: iron ingots, tinker tools e comida;
* Posição ideal como na imagem:

![inscript](https://user-images.githubusercontent.com/34516062/34085613-91ba53c8-e37a-11e7-964c-79096d07fa58.jpg)

```
if not @findobject 'comida'
  headmsg 'Selecione uma comida'
  promptalias 'comida'
endif
if not @findobject 'containertink'
  headmsg 'Selecione um container'
  promptalias 'containertink'
endif
useobject 'comida'
if skill 'tinkering' < 30.5
  for 20
    usetype! '0x1ebc'
    @automenu '' 'Parts' 'Parts' 'gears'
    pause '3000'
    while @findtype '0x1053' '0' 'backpack'
      moveitem! 'found' 'containertink'
      pause 400
    endwhile
  endfor
else
  if skill 'tinkering' 30.5 => 70.1
    for 20
      usetype! '0x1ebc'
      @automenu '' 'Parts' 'Parts' 'clock parts'
      pause '3000'
      while @findtype '0x1053' '0' 'backpack'
        moveitem! 'found' 'containertink'
        pause 400
      endwhile
    endfor
  else
    headmsg 'Utilize Power Scrolls!'
    stop
  endif
endif

```