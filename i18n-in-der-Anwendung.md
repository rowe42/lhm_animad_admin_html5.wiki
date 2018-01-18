# Allgemeines
i18n wird in der Anwendung verwendet, um zwischen Sprachen umschalten zu können, aber auch um Inhalte, die häufig geändert werden von der Implementierung zu trennen. Dabei wird eine zentrale datei zur Verfügung gestellt, in der alle Inhalte in Form von key/value Paaren vorhanden sind.

# Unterstützung von Google
[PolymerElements](https://www.webcomponents.org/author/PolymerElements) selbst bieten keine i18n Unterstützung. Zwar wurde immer wieder angekündigt ein entsprechendes Element zu entwickeln, aber bis heute ist keines in der Sammlung vorhanden. Deshalb wurde auf eine Implementierung von [Nebula](https://www.webcomponents.org/element/arsnebula/nebula-i18n) ausgewichen. Diese bietet folgende Komponenten
* **nebula-language** um die entsprechende Sprache zu erkennen und die unterstützen Sprachen eingrenzen zu können.
* **nebula-resources** um die Übersetzungen zu laden.
* **Nebula.PolyglotBehavior** um die Schlüssel im Text in die sprachabhängigen Werte umsetzen zu können. Hierbei wurde die i18n Bibliothek [polyglot.js](http://airbnb.io/polyglot.js/) von airbnb verwendet.

# Umsetzung
Die Implementierung von Nebula hat den Nachteil, dass die Elemente `<nebula-language>` und `<nebula-resources>` in das aktuelle Data Binding eingehängt sein müssen. Dadurch ist eine zentrale Übersetzung nicht möglich. Zudem müssen in jedem Custom Element die oben genannten Elemente vorhanden sein.

Deshalb werden in der Anwendung zwar die Elemente `<nebula-language>` und `<nebula-resources>` an zentraler Stelle (im *-app Element) verwendet, nicht aber die Nebula.PolyglotBehavior. stattdessen wurde - ebenfalls auf Basis von polyglot.js - eine eigene [i18n Behavior](https://github.com/xdoo/lhm_animad_admin_html5/blob/master/src/behaviors/animad-i18n-behavior.html) implementiert. 

## Einbinden der zentralen Elemente
Grundvoraussetzung für die Verwendung der i18n Behavior sind die zwntralen Elemente `<nebula-language>` und `<nebula-resources>`. Ein guter Platz um diese beiden Elemente in die Anwendung einzubinden ist die `*-app` Komponente:
```html
    <link rel="import" href="../bower_components/nebula-i18n/nebula-i18n.html">
    ...
    <nebula-language
            id="language"
            supported='["en", "de"]'>
    </nebula-language>
    <nebula-resources
            id="locales"
            file="animad_locales"
            path="/locales">
    </nebula-resources>
    ...
```
Wichtig ist hierbei, dass die beiden IDs exakt so wie oben dargstellt übernommen werden. Die beiden Elemente werden von der Behavior über einen Query Selector in Verbindung mit der ID gesucht. Wird die ID verändert, so funktioniert die Suche nicht mehr:

    document.querySelector('animad-app').shadowRoot.querySelector('#language');
    document.querySelector('animad-app').shadowRoot.querySelector('#locales');

### Language Element
Das Sprach-Element ist wie oben beschrieben fertig konfiguriert. Wichtig ist, dass nur Sprachen angegeben werden, die tatsächlich auch in der Sprachdatei vorkommen. 

### Resources Element
Beim `<nebula-resources>` muss sowohl der Name der Sprachdatei, als auch der Pfad zur Datei angegeben werden. Über das Attribut 'file' wird der Name der Datei angegeben. Dieser kann mit `*.json`enden, muss er aber nicht. Der Pfad ist Attribut 'path' angegeben und wird immer relativ zur `index.html` gesehen.

## Die Sprachdatei
In der Sprachdatei werden die Übersetzungen zu den Schlüsseln vorgehalten. Die Datei wird vom Element `<nebula-resources>` in die Anwendung eingelesen. Wichtig ist, dass beim Bauen der Anwendung darauf geachtet wird, dass die Sprachdatei mit in das Deployment Paket übernommen wird. Dies kann in der Datei [polymer.json](https://github.com/xdoo/lhm_animad_admin_html5/blob/master/polymer.json) definiert werden:
```json
    ...
    "sources": [
      "src/**/*",
      "images/**/*",
      "locales/**/*",
      "bower.json"
    ],
    ...
```
### Aufbau der Sprachdatei
Die Sprachen werden in einer üblichen [JSON Datei](https://github.com/xdoo/lhm_animad_admin_html5/blob/master/locales/animad_locales.json) hinterlegt. Namenskonvention ist hierbei `[Anwendungsname]_locales.json`. Die Datei ist immer wie folgt strukturiert:
```json
    {
      "en": {
        "view": {
          "[name-der-view]": {
            key/values
          }
        },
        "[name-der-anwendung]": {
          "[name-der-entität]": {
            key/values
          }
        }
      },
      "de": {
        "view": {
          "[name-der-view]": {
            key/values
          }
        },
        "[name-der-anwendung]": {
          "[name-der-entität]": {
            key/values
          }
        }
      }
    }
```
Auf oberster Ebene werden immer die Sprachen definiert. In diesem Fall sind dies Deutsch und Englisch. Die Sprachen müssen immer über klein geschriebe Kürzel definiert werden. Welche Sprache zur Übersetzung verwendet wird, wird anhand des Elements `<nebula-language>` entschieden.

## Verwendung 
Um die die i18n Funktionalität zu verwenden, muss die Komponente die *I18nBehavior importieren und als JavaScript Mixin einbinden. Dies passiert auf Ebene der Klasse. Damit die I18n Behavior alle Pfade auflösen kann, ist es notwendig, dass jede Komponente Properties implementiert, die den Domain- und die Entity-Namen speichern. Bei 'views' ist der Domain Wert immer 'view', das Property `_entity` wird immer mit dem Prefix des Dateinamens belegt. Wichtig ist, dass sich diese Struktur auch wieder in der Locales Datei wieder findet.
```javascript
    ...
    <link rel="import" href="behaviors/animad-i18n-behavior.html">
    ...
    class AnimadEnclosuresView extends mix(Polymer.Element).with(AnimadI18nBehavior) {
      ...
      static get properties() {
        return {
          /*
           * Das '_domain' property wird benötigt, um" den richtigen Pfad 
           * zu den i18n Werten zu erzeugen. Es wird in jedem Element 
           * benötigt, in dem die I18nBehavior verwendet wird. Im Falle 
           * einer view ist der Wert IMMER 'view'.
           */
          _domain: {
            type: String,
            value: 'view'
          },
          /*
           * Das '_entity' property wird benötigt, um den richtigen Pfad 
           * zu den i18n Werten zu erzeugen. Es wird in jedem Element 
           * benötigt, in dem die I18nBehavior verwendet wird. Im Falle 
           * einer view ist der Wert immer der Präfix, der im Namen der view
           * vor '*-view' steht. Bei animad-enclosures-view.html also 
           * 'animad-enclosures'.
           */
          _entity: {
            type: String,
            value: 'animad-enclosures'
          }
        }
      }
    }
    ...
```
Aufgerufen wird die Übersetzung durch die "t" Methode. Dies kann in JavaScript oder über das Polymer Binding in HTML erfolgen.

### Verwendung in HTML
Im `<template>` Element kann i18n an beliebiger Stelle verwendet werden. Hierzu muss die 't' Methode über das Polymer Databinding System aufgerufen werden:
```html
    ... 
    <template>
      ...
      <paper-button class="send" on-tap="_sendForm" raised>
            <iron-icon icon="animad-icons:send"></iron-icon>
             [[t('button_save')]]
      </paper-button>
      ...
    </template>
    ...
``` 
Der Aufruf wird immer in eckige Klammern gesetzt. Als Parameter wird der in der Datei "Locales" hinterlegte Schlüssel übergeben. Der Kontextpfad wird durch die I18n Behavior über die Properties `_domain` und `_entity` (siehe oben) ergänzt. 

Komplexe Übersetzungen mit Platzhaltern sind in HTML nicht möglich, da sich die Bindings nicht schachteln lassen. Wenn man Texte definieren will, die zur Laufzeit mit Werten befüllt werden (z.B. "Wärter %{firstname} %{lastname} (ID: %{id})" wird zu "Wärter Hans Wurst (ID: 4711)"), dann muss man aus dem HTML Code eine entsprechende JavaScript Funktion aufrufen.

### Verwendung in JavaScript
Durch das Mixin ist die oben verwendete 't' Methode natürlich auch in JavaScript nutzbar. Sie kann beispielsweise in dieser Form verwendet werden (hier wird dem Warning Toast ein internationalisierter Text übergeben):

    ...
    this._warningToast.text = this.t('form_validation');
    ...

Deutlich mächtiger ist allerdings die Möglichkeit komplexe Ersetzungen in einem Satz vornehmen zu können. So kann beispielsweise folgendes key/value Paar (hier deutsch) `"relation_list": "Wärter für das Gehege ist %{firstname} %{lastname} mit der ID %{id}."` durch folgenden Befehl internationalisiert werden:
```javascript
    ...
    _format(index) {
      var name = 'data.' + this._entity + 's';
      var items = this.get(name);
      var item = items[index];
      return this.t('relation_list', {id: item.id, firstname: item.firstname, lastname: item.lastname});
     } 
    ...
```
Ergebnis der Internationalisierung wäre folgender Satz: `Wärter für das Gehege ist Bernd Brot mit der ID 47112.`. Solche mehrfach Ersetzungen in einem Satz sind nur in JavaScript möglich, da sich die Bindings in HTML nicht schachteln lassen.    