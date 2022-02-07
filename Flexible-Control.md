# Versionen
Aktuell gibt es nur eine kompakte Version die sich auf das wesentliche beschränkt und möglichst klein sein soll. Ich überlege eine weitere Version zur Verfügung zu stellen, die dann etwas größer wird und mehr Informationen bzw. Möglichkeiten bietet. 

# Flexible Control comp
### Dies ist das kompakte Widget.
![Flexible Control comp](https://github.com/gerbuchner/ioBroker.vis-owl/blob/main/widgets/vis-owl/img/vis-owlfcc.png)
# Flexible Control full
### In Entwicklung
![Plug / Light Table](https://github.com/gerbuchner/ioBroker.vis-owl/blob/main/widgets/vis-owl/img/vis-owlpltable.png)
# Anpassungen mit CSS
Um eine ordentliche Kaskadierung der CSS Klassen / Eigenschaften zu erreichen, muss für das Widget unter "General" eine "CSS Class" gesetzt werden. Ich nenne diese "myclass". Dadurch können auch mehrere Designs, z.B. Hell & dunkel definiert und mittels der Klasse einfach umgestellt werden.

Für den Header stehen folgende CSS Klassen zur Verfügung:
* vis-owl-flexcontrol-comp-header
* vis-owl-flexcontrol-comp-header-text
* vis-owl-flexcontrol-comp-header-ist

Beispiel:

``` javascript
/* Header */
.myclass.vis-owl-flexcontrol-comp-header {
    background-color: #63c968; 
    border: 1px solid rgb(136, 136, 136); 
    color:#ffffff;
}

/* Header Text */
.myclass.vis-owl-flexcontrol-comp-header-text {
    color:#ffffff;
    font-size: small;
    height: 14px;
    text-align: left;
}

/* Header Ist-Wert */
.myclass.vis-owl-flexcontrol-comp-header-ist {
    color:#ffffff;
    font-size: small;
    height: 14px;
    text-align: right;
}
```

Für den Hauptbereich stehen folgende CSS Klassen zur Verfügung:
* vis-owl-flexcontrol-comp-main
* vis-owl-flexcontrol-comp-main-soll
* vis-owl-flexcontrol-comp-btnStep

Beispiel:

``` javascript
/* Hauptbereich */
.myclass.vis-owl-flexcontrol-comp-main {
    background-color: #333333; 
    border: 1px solid rgb(136, 136, 136); 
    color:#ffffff;
}

/* Hauptbereich Soll-Wert */
.myclass.vis-owl-flexcontrol-comp-main-soll {
    color:#ffffff;
    font-size: medium;
    height: 16px;
    text-align: right;
}

/* Hauptbereich Buttons Plus / Minus */
.myclass.vis-owl-flexcontrol-comp-btnStep {
    background: #222222;
    border-style: solid;
    border-width: 1px;
    border-color: #626d6f;
    border-radius: 0px;
    color: #ffffff;
    font-size: medium;
    line-height: 20px;
    text-align: center;
}
```
