### Funções

* Esta é uma Skill combat sem arma;
* As Skills Combats possuem rate easy + 0,1% por acerto;
* Sobe no dummye até 45.0;

Localização do training dummy em Britain:

![training-dummy](https://user-images.githubusercontent.com/34516062/39142844-38f045ea-4702-11e8-88c5-73bde4ee9d67.jpg)

### Macro de Wrestling no Dummye para UOS

```
if skill 'wrestling' < 45.1
  usetype! '0x1070' '0' 'world' 1
  pause 4200
else
  stop
endif
```