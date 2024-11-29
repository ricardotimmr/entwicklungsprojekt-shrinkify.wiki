# Frontend
## Vue.js
### Positiv:
+ Open Source
+ gut für Einsteiger, einfach zu lernen
+ Modularität, gut für Wiederverwendbarkeit
+ Vue bietet durch Plugins wie Vue Draggable oder Vue Filepond eine sehr einfache Integration von Drag-and-Drop-Feldern und Datei-Uploads. Die Community stellt viele vorgefertigte Komponenten bereit, die leicht angepasst werden können
+ Mit Bibliotheken wie Axios oder Fetch API ist der direkte Dateidownload leicht umzusetzen
+ Sehr gute Unterstützung der Fortschrittsanzeige durch die Möglichkeit, reaktive Fortschrittsbalken zu implementieren, die den Status live aktualisieren
+ Vue.js ist extrem flexibel und eignet sich hervorragend für die Umsetzung deines individuellen Designs, da es keine strikten Vorgaben für das Styling hat

### Negativ:
- Skalierbarkeit (bei großen Anwendungen oft schwierig zu verwalten)
- nicht so umfangreich wie z.B. React, wird nicht von großer Tech-Firma unterstützt

-> Für Shrinkify geeignet, je nachdem wie viele Tools benötigt werden evtl. beste Lösung, weil einfach zu erlernen

## React.js
### Positiv:
+ Open Source
+ weltverbreitet
+ flexibel verwendbar mit unterschiedlichsten Tools
+ minimal Erfahrung durch Frontend (Ansprechpartner vorhanden)
+ React hat ebenfalls eine große Auswahl an Bibliotheken, z. B. react-dropzone oder react-uploady, die Drag-and-Drop und Datei-Uploads mit geringem Aufwand ermöglichen
+ Direkter Dateidownload ist leicht mit Fetch oder Axios umsetzbar, da React keinerlei Einschränkungen bei der Verwendung von Drittanbieter-APIs hat
+ Fortschrittsbalken können durch die State-Management-Fähigkeiten von React einfach implementiert werden, z. B. mit react-progress-bar
+ React ist sehr flexibel, sodass du dein eigenes Design problemlos umsetzen kannst. Frameworks wie Styled Components oder TailwindCSS können hier gut integriert werden

### Negativ:
- Boilerplate, erfordert oft viel SetUp Code 
- Performance-Overhead, manchmal unnötig komplex bei kleineren Anwendungen

-> Gut geeignet für Shrinkify, funktioniert gut in Kombination mit anderen Tools. SetUp müsste man sich nochmal genauer anschauen, ob React genug Tools hat die Vue.js deutlich voraus sind, sonst Mühe evtl. nicht wert.

## Angular
### Positiv:
+ Open Source
+ All-In-One-Lösung (vollwertiges Framework, Tools für Routing, HTTP-Anfragen und State-Management)
+ MVVM Struktur
+ wird von Google unterstützt, solide Entwicklerbasis
+ Angular unterstützt Drag-and-Drop-Uploads mit Bibliotheken wie ngx-dropzone. Allerdings ist die Einrichtung und Integration in Angular etwas komplexer als bei Vue oder React
+ Direkte Downloads können über Angular Services und HTTP-Module umgesetzt werden

### Negativ:
- Komplex, schwieriger zu erlernen als Vue.js und React
- relativ groß, kann sich auf Performance auswirken
- teilweise veraltet
- Fortschrittsanzeigen können durch Angulars starke reaktive Programmierung und RxJS gut implementiert werden, aber dies erfordert mehr Boilerplate-Code
- Angular ist weniger flexibel als React oder Vue, da es strenge Strukturvorgaben hat. Es ist möglich, das Design anzupassen, aber es ist etwas aufwendiger

-> Für Shrinkify eher schlecht geeignet. Schwieriger zu erlernen als obere Lösungen, teilweise veraltet und Performance wegen Komplexität nicht gegeben.

## Bootstrap
### Positiv:
+ Open Source
+ gut geeignet für Responsive Design durch eingebautes Grid-System
+ einfach zu erlernen, weit verbreitet

### Negativ:
- nicht sehr flexibel, Designs sehen oft ähnlich aus -> nicht gut geeignet für innovative Designs
- kann mehr CSS Code als notwendig erzeugen (durch Nicht-Nutzung von bestehenden Lösungen)
- mit CSS Flexbox und CSS Grid eher unflexibel
- Bootstrap bietet keine integrierten Funktionen für Drag-and-Drop oder Datei-Uploads. Du müsstest zusätzliche Plugins wie Dropzone.js verwenden
- Bootstrap bietet keine Funktionen für den Dateidownload. Hier wäre die Integration von JavaScript oder Drittanbieter-Bibliotheken notwendig
- Bootstrap bietet vorgefertigte Komponenten wie Fortschrittsbalken, die leicht angepasst werden können. Allerdings sind diese nicht automatisch reaktiv
- Das Design von Bootstrap ist eher vorgegeben. Für ein vollständig individuelles Design müsstest du das CSS stark anpassen, was aufwändig sein kann

-> Nicht für Shrinkify geeignet. Design steht bereits, nicht ganz klar, ob das mit dieser Lösung umsetzbar ist.

## Svelte
### Positiv:
+ Open Source
+ Keine Laufzeit Probleme, wird direkt in optimiertes JavaScript kompiliert
+ Einfach (minimaler Boilerplate Code, einfache Syntax)
+ Fortschrittsanzeigen können mit reaktiven Variablen in Svelte sehr elegant umgesetzt werden
+ Svelte ist extrem flexibel und lässt sich hervorragend an individuelle Designs anpassen, ohne dass unnötiger Ballast mitkommt
+ Svelte bietet keine integrierten Lösungen, aber durch Bibliotheken wie svelte-file-dropzone kannst du Drag-and-Drop-Uploads umsetzen

### Negativ:
- kleineres Ökosystem (weniger Community Support als z.B React oder Vue.js), nicht so viele Entwickler mit Erfahrung
- einige Tools nicht so ausgereift wie bei anderen Tools
- Direkte Downloads sind möglich, erfordern aber die Verwendung von Fetch oder Axios ohne direkte Unterstützung

-> Okay für Shrinkify, aber mehr auch nicht. Kann nicht mit Technologien wie Vue.js oder React mithalten, die besser Umsetzungen für das Drag and Drop und den Download anbieten.

## TailwindCSS
### Positiv:
+ Open Source
+ entwickelt komplett individuelle Benutzeroberfläche (Utility-First Ansatz), gut geeignet für Responsive Design
+ Erlaubt schnellen Zugriff auf CSS-Klassen

### Negativ:
- Entwickler müssen sich an Utility-First Ansatz gewöhnen
- Durch Klassenbasiertes Design evtl. unübersichtliches HTML
- TailwindCSS ist ein reines Styling-Framework und bietet keine direkte Funktionalität für Datei-Uploads. Es kann aber genutzt werden, um die Optik der Upload-Felder zu gestalten.
- TailwindCSS unterstützt keine Logik oder API-Aufrufe. Das muss durch zusätzliche Tools wie JavaScript ergänzt werden.
- Fortschrittsanzeigen müssen selbst implementiert werden. TailwindCSS kann verwendet werden, um diese visuell ansprechend zu gestalten.

-> Reines Styling Tool, kann man evtl. noch als Erweiterung implementieren, aber für unsere Logik eher weniger geeignet.


***


**Mias und ChatGPTs Empfehlung:** Vue.js (nach ChatGPT in Kombi mit TailwindCSS)


***

## Backend
