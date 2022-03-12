# Versionen
Aktuell gibt es nur eine kompakte Version die sich auf das wesentliche beschränkt und möglichst klein sein soll. Ich überlege eine weitere Version zur Verfügung zu stellen, die dann etwas größer wird und mehr Informationen bzw. Möglichkeiten bietet. 

# Flexible Control comp
### Dies ist das kompakte Widget.
Der Nutzung sind so gut wie keine Grenzen gesetzt. Klimaanlagen, Heizungen, Luftreiniger, Medienplayer usw. Mit der richtigen Idee ist vieles vorstellbar. Über CSS sehr flexibel im Design änderbar und somit jeder View anzupassen.

![Flexible Control comp](https://user-images.githubusercontent.com/36327853/154659063-f7edcc92-f74c-4367-892f-901e71def68b.png)

Für die Auswahl des "Betriebsmodus" wird automatisch ein Popup erzeugt wenn es mehr wie 1 Modus gibt.

![chrome_TA4U5wZIrv](https://user-images.githubusercontent.com/36327853/154666548-f4d7a881-6d25-4956-a3e4-692ddc080c2c.png)

![chrome_9Tt26O1I3d](https://user-images.githubusercontent.com/36327853/154666615-109d9fac-4223-4cb7-8dd7-979b15d4a9a2.png)

# Flexible Control extended
### In Planung

# Anpassungen mit CSS
Um eine ordentliche Kaskadierung der CSS Klassen / Eigenschaften zu erreichen, muss für das Widget unter "Project" eine "CSS Class" gesetzt werden. Ich nenne diese "myclass". Dadurch können auch mehrere Designs, z.B. Hell & dunkel definiert und mittels der Klasse einfach umgestellt werden.

Folgende CSS Klassen zur Verfügung:
* vis-owl-flexcontrol-comp-container
* vis-owl-flexcontrol-comp-header
* vis-owl-flexcontrol-comp-header-text-b
* vis-owl-flexcontrol-comp-header-text
* vis-owl-flexcontrol-comp-header-ist
* vis-owl-flexcontrol-comp-main
* vis-owl-flexcontrol-comp-main-soll
* vis-owl-flexcontrol-comp-info
* vis-owl-flexcontrol-comp-info-value
* vis-owl-flexcontrol-comp-popup-hintergrund
* vis-owl-flexcontrol-comp-popup-desc
* vis-owl-flexcontrol-comp-popup-activ

Beispiel:

``` css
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

