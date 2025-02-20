# Frontend
## Vue.js
**Positiv:**
+ Open Source
+ gut für Einsteiger, einfach zu lernen
+ Modularität, gut für Wiederverwendbarkeit
+ Vue bietet durch Plugins wie Vue Draggable oder Vue Filepond eine sehr einfache Integration von Drag-and-Drop-Feldern und Datei-Uploads. Die Community stellt viele vorgefertigte Komponenten bereit, die leicht angepasst werden können
+ Mit Bibliotheken wie Axios oder Fetch API ist der direkte Dateidownload leicht umzusetzen
+ Sehr gute Unterstützung der Fortschrittsanzeige durch die Möglichkeit, reaktive Fortschrittsbalken zu implementieren, die den Status live aktualisieren
+ Vue.js ist extrem flexibel und eignet sich hervorragend für die Umsetzung deines individuellen Designs, da es keine strikten Vorgaben für das Styling hat

**Negativ:**
- Skalierbarkeit (bei großen Anwendungen oft schwierig zu verwalten)
- nicht so umfangreich wie z.B. React, wird nicht von großer Tech-Firma unterstützt

-> Für Shrinkify geeignet, je nachdem wie viele Tools benötigt werden evtl. beste Lösung, weil einfach zu erlernen

## React.js
**Positiv:**
+ Open Source
+ weltverbreitet
+ flexibel verwendbar mit unterschiedlichsten Tools
+ minimal Erfahrung durch Frontend (Ansprechpartner vorhanden)
+ React hat ebenfalls eine große Auswahl an Bibliotheken, z. B. react-dropzone oder react-uploady, die Drag-and-Drop und Datei-Uploads mit geringem Aufwand ermöglichen
+ Direkter Dateidownload ist leicht mit Fetch oder Axios umsetzbar, da React keinerlei Einschränkungen bei der Verwendung von Drittanbieter-APIs hat
+ Fortschrittsbalken können durch die State-Management-Fähigkeiten von React einfach implementiert werden, z. B. mit react-progress-bar
+ React ist sehr flexibel, sodass du dein eigenes Design problemlos umsetzen kannst. Frameworks wie Styled Components oder TailwindCSS können hier gut integriert werden

**Negativ:**
- Boilerplate, erfordert oft viel SetUp Code 
- Performance-Overhead, manchmal unnötig komplex bei kleineren Anwendungen

-> Gut geeignet für Shrinkify, funktioniert gut in Kombination mit anderen Tools. SetUp müsste man sich nochmal genauer anschauen, ob React genug Tools hat die Vue.js deutlich voraus sind, sonst Mühe evtl. nicht wert.

## Angular
**Positiv:**
- Open Source
- All-In-One-Lösung (vollwertiges Framework, Tools für Routing, HTTP-Anfragen und State-Management)
- MVVM Struktur
- wird von Google unterstützt, solide Entwicklerbasis
- Angular unterstützt Drag-and-Drop-Uploads mit Bibliotheken wie ngx-dropzone. Allerdings ist die Einrichtung und Integration in Angular etwas komplexer als bei Vue oder React
- Direkte Downloads können über Angular Services und HTTP-Module umgesetzt werden

**Negativ:**
- Komplex, schwieriger zu erlernen als Vue.js und React
- relativ groß, kann sich auf Performance auswirken
- teilweise veraltet
- Fortschrittsanzeigen können durch Angulars starke reaktive Programmierung und RxJS gut implementiert werden, aber dies erfordert mehr Boilerplate-Code
- Angular ist weniger flexibel als React oder Vue, da es strenge Strukturvorgaben hat. Es ist möglich, das Design anzupassen, aber es ist etwas aufwendiger

-> Für Shrinkify eher schlecht geeignet. Schwieriger zu erlernen als obere Lösungen, teilweise veraltet und Performance wegen Komplexität nicht gegeben.

## Bootstrap
**Positiv:**
- Open Source
- gut geeignet für Responsive Design durch eingebautes Grid-System
- einfach zu erlernen, weit verbreitet

**Negativ:**
- nicht sehr flexibel, Designs sehen oft ähnlich aus -> nicht gut geeignet für innovative Designs
- kann mehr CSS Code als notwendig erzeugen (durch Nicht-Nutzung von bestehenden Lösungen)
- mit CSS Flexbox und CSS Grid eher unflexibel
- Bootstrap bietet keine integrierten Funktionen für Drag-and-Drop oder Datei-Uploads. Du müsstest zusätzliche Plugins wie Dropzone.js verwenden
- Bootstrap bietet keine Funktionen für den Dateidownload. Hier wäre die Integration von JavaScript oder Drittanbieter-Bibliotheken notwendig
- Bootstrap bietet vorgefertigte Komponenten wie Fortschrittsbalken, die leicht angepasst werden können. Allerdings sind diese nicht automatisch reaktiv
- Das Design von Bootstrap ist eher vorgegeben. Für ein vollständig individuelles Design müsstest du das CSS stark anpassen, was aufwändig sein kann

-> Nicht für Shrinkify geeignet. Design steht bereits, nicht ganz klar, ob das mit dieser Lösung umsetzbar ist.

## Svelte
**Positiv:**
- Open Source
- Keine Laufzeit Probleme, wird direkt in optimiertes JavaScript kompiliert
- Einfach (minimaler Boilerplate Code, einfache Syntax)
- Fortschrittsanzeigen können mit reaktiven Variablen in Svelte sehr elegant umgesetzt werden
- Svelte ist extrem flexibel und lässt sich hervorragend an individuelle Designs anpassen, ohne dass unnötiger Ballast mitkommt
- Svelte bietet keine integrierten Lösungen, aber durch Bibliotheken wie svelte-file-dropzone kannst du Drag-and-Drop-Uploads umsetzen

**Negativ:**
- kleineres Ökosystem (weniger Community Support als z.B React oder Vue.js), nicht so viele Entwickler mit Erfahrung
- einige Tools nicht so ausgereift wie bei anderen Tools
- Direkte Downloads sind möglich, erfordern aber die Verwendung von Fetch oder Axios ohne direkte Unterstützung

-> Okay für Shrinkify, aber mehr auch nicht. Kann nicht mit Technologien wie Vue.js oder React mithalten, die besser Umsetzungen für das Drag and Drop und den Download anbieten.

## TailwindCSS
**Positiv:**
- Open Source
- entwickelt komplett individuelle Benutzeroberfläche (Utility-First Ansatz), gut geeignet für Responsive Design
- Erlaubt schnellen Zugriff auf CSS-Klassen

**Negativ:**
- Entwickler müssen sich an Utility-First Ansatz gewöhnen
- Durch Klassenbasiertes Design evtl. unübersichtliches HTML
- TailwindCSS ist ein reines Styling-Framework und bietet keine direkte Funktionalität für Datei-Uploads. Es kann aber genutzt werden, um die Optik der Upload-Felder zu gestalten.
- TailwindCSS unterstützt keine Logik oder API-Aufrufe. Das muss durch zusätzliche Tools wie JavaScript ergänzt werden.
- Fortschrittsanzeigen müssen selbst implementiert werden. TailwindCSS kann verwendet werden, um diese visuell ansprechend zu gestalten.

-> Reines Styling Tool, kann man evtl. noch als Erweiterung implementieren, aber für unsere Logik eher weniger geeignet.


***


**Mias und ChatGPTs Empfehlung:** Vue.js (nach ChatGPT in Kombi mit TailwindCSS)

## Finale Entscheidung: Vanilla
- Einfindung in Framework zeitaufwändig 
- Durch Vanilla schnellere Entwicklung ohne zusätzliches SetUp 
- Shrinkify benötigt keine komplexen UI-Interaktionen, die ein Framework rechtfertigen würden 


***

# Backend
## Node.js

**Positiv:**
- Open Source, Weit verbreitet, unterstützt von einer großen Entwickler-Community
- Node.js eignet sich gut für Echtzeitanwendungen, was von Vorteil ist, wenn schnelle Status-Updates für Uploads oder Komprimierungen nötig sind
- Node.js für I/O-intensive Anwendungen wie Datei-Uploads und -Downloads sehr leistungsstark
- Unterstützt die einfache Integration von APIs und Cloud-Services (z. B. AWS, Google Cloud Storage)
- Bibliotheken: Große Auswahl an Bibliotheken wie multer (für Datei-Uploads) oder shortid/nanoid (für personalisierte Links)
- Sehr gute Integration mit Frontend-Technologien wie Vue.js und React

**Negativ:**
- Kann bei CPU-intensiven Aufgaben wie komplexen Komprimierungsprozessen an Grenzen stoßen.
- Für größere Anwendungen muss zusätzliche Infrastruktur für Lastverteilung eingerichtet werden (z. B. über Cluster oder Load-Balancer).

-> Node.js ist eine hervorragende Wahl für Shrinkify, besonders wenn Performance und Echtzeit-Updates im Fokus stehen. Die große Community und Bibliotheken ermöglichen eine einfache Umsetzung der Datei-Handling-Anforderungen. Bei besonders intensiven Komprimierungen sollte jedoch die CPU-Belastung überwacht werden.

## Express.js
**Positiv:**
- Flexible, minimalistische Struktur
- Unterstützt leicht erweiterbare Middleware-Module für spezifische Anforderungen wie Authentifizierung, Datei-Uploads und Logging
- In Kombination mit multer sehr effektiv für Datei-Uploads und -Downloads
- Erlaubt einfache Erstellung von personalisierten Links mit Middleware
- Nahtlose Integration mit Vue.js und React

**Negativ:**
- Manuelle Konfiguration, Viele Features wie Sicherheit und Skalierbarkeit müssen explizit eingerichtet werden.
- Express bietet keine vordefinierten Strukturen, was bei größeren Projekten zu Inkonsistenzen führen kann.

-> Express.js ist eine gute Wahl, wenn eine flexible und leichtgewichtige Lösung gesucht wird, die auf Node.js basiert. Es bietet alle notwendigen Tools für das Datei-Handling und personalisierte Links. Es erfordert jedoch mehr Entwicklungsaufwand im Vergleich zu Frameworks mit stärker vordefinierten Strukturen wie NestJS.

## NestJS
**Positiv:**
- Bietet eine klare Struktur, die für größere Projekte nützlich ist (wie groß ist Shrinkify in diesem Zusammenhang?)
- Enthält Funktionen für Authentifizierung, Routing und Skalierbarkeit von Anfang an
- Unterstützt TypeScript vollständig, was die Zusammenarbeit mit modernen Frontend-Technologien erleichtert
- Datei-Handling: Unterstützt alle Node.js-Bibliotheken wie multer und nanoid zur einfachen Umsetzung von Datei-Uploads und personalisierten Links

**Negativ:**
- Komplexer als Express.js und erfordert ein gutes Verständnis von TypeScript und Dependency Injection
- Für kleinere Anwendungen könnte NestJS überdimensioniert sein, großer Overheadprojektor

-> NestJS ist ideal, wenn Skalierbarkeit und eine saubere Architektur Priorität haben. Für Shrinkify ganz gute Lösung, aber eigentlich gemacht für Anwendungen, die mit der Zeit wachsen sollen

## FastAPI
**Positiv:**
- Hohe Performance: Sehr schnelle Verarbeitung dank Asynchronous Python (ASGI).
- Weniger Code nötig, leicht zu lesen und zu schreiben.
- Datei-Handling: Unterstützt Datei-Uploads und personalisierte Links über Python-Bibliotheken wie fastapi-upload und uuid.
- Unterstützt Microservice-Architekturen durch einfache Integration mit Docker und Kubernetes.

**Negativ:**
- Kleineres Ökosystem im Vergleich zu Node.js.
- Die Integration mit JavaScript-Frontends erfordert zusätzliche Anpassungen, da es weniger nativ auf diese abgestimmt ist.

-> FastAPI eignet sich gut für APIs mit hohen Performance-Anforderungen. Für Shrinkify eher nicht so die perfekte Lösung. Allerdings könnte die Integration mit JavaScript-Frameworks wie Vue.js zusätzlichen Aufwand bedeuten. Außerdem besser geeignet, wenn Entwickler schon Erfahrung mit Python haben.

## Django
**Positiv:**
- **All-in-One-Framework**: Enthält alles, was für Entwicklung, Sicherheit und Skalierbarkeit nötig ist.
- **Admin-Panel**: Integriertes Admin-Interface für die Verwaltung der Links und Benutzer.
- **Datei-Handling**: Unterstützt Datei-Uploads und Speicherung durch Bibliotheken wie django-storage.
- **Sicherheit**: Django legt starken Fokus auf Sicherheit (z. B. CSRF-Schutz).

**Negativ:**
- **Performance**: Nicht so schnell wie Node.js oder FastAPI bei Echtzeitanwendungen.
- **Monolithisch**: Weniger flexibel für Microservice-Architekturen.
- **Kompatibilität**: Die Integration mit modernen Frontends wie Vue.js oder React kann komplexer sein.

### Fazit:
Django ist eine solide Wahl, wenn Sicherheit und eine strukturierte Entwicklung im Vordergrund stehen. Für Shrinkify könnte es aufgrund des monolithischen Ansatzes und der potenziellen Performance-Einschränkungen weniger geeignet sein.

## Spring Boot

**Positiv:**
- **Skalierbarkeit**: Hervorragend für große, skalierbare Anwendungen geeignet.
- **Performance**: Bietet eine starke Grundlage für performante Backends.
- **Sicherheit**: Sehr robuste Sicherheitsfeatures (OAuth2, JWT).
- **Datei-Handling**: Unterstützt Datei-Uploads durch Java-Bibliotheken wie Apache Commons FileUpload.

**Negativ:**
- **Komplexität**: Höhere Lernkurve, insbesondere wenn keine Java-Erfahrung vorhanden ist.
- **Overhead**: Könnte für ein mittelgroßes Projekt wie Shrinkify zu schwergewichtig sein.

### Fazit:
Spring Boot ist eine gute Wahl für Anwendungen, die höchste Sicherheits- und Skalierbarkeitsanforderungen haben. Für Shrinkify könnte es aufgrund der Komplexität und des Entwicklungsaufwands weniger passend sein.


## Ruby on Rails

**Positiv:**
- **Schneller Entwicklungsstart**: "Convention over Configuration" reduziert den initialen Aufwand.
- **Eingebaute Funktionen**: Unterstützt Datei-Handling und personalisierte Links mit Bibliotheken wie Active Storage.
- **Community**: Große Community und viele vorgefertigte Lösungen.

**Negativ:**
- **Performance**: Nicht so schnell wie Node.js oder FastAPI.
- **Verbreitung**: Rückläufige Nutzung im Vergleich zu anderen Frameworks.

### Fazit:
Ruby on Rails eignet sich für Projekte mit schnellem Entwicklungsbedarf und klaren Anforderungen. Für Shrinkify könnte die Performance jedoch ein Problem darstellen, insbesondere bei datenintensiven Prozessen wie der Bildkomprimierung.


## Go

**Positiv:**
- **Hohe Performance**: Hervorragend für datenintensive Aufgaben wie Bildkomprimierung.
- **Concurrency**: Go-Routinen erleichtern parallele Verarbeitung.
- **Sicherheit**: Statische Typisierung und geringer Fehleranteil.

**Negativ:**
- **Lernkurve**: Erfordert Einarbeitung, wenn das Team keine Erfahrung mit Go hat.
- **Community**: Kleinere Community im Vergleich zu Node.js oder Python.

### Fazit:
Go könnte eine ausgezeichnete Wahl für Shrinkify sein, wenn Performance bei der Bildkomprimierung oberste Priorität hat. Die Integration mit Frontend-Frameworks erfordert jedoch zusätzlichen Aufwand.

***

## Empfehlung für Shrinkify
Für Shrinkify empfiehlt sich **Node.js mit Express.js oder NestJS**. Diese Kombination bietet:
- **Gute Performance** für Datei-Handling und Komprimierung.
- **Einfache Integration** mit modernen Frontends wie Vue.js oder React.
- **Vielfältige Bibliotheken** für personalisierte Links und Fortschrittsanzeigen.

Falls Performance oberste Priorität hat und das Team bereit ist, in neue Technologien zu investieren, könnte **Go** eine alternative Wahl sein.

***

# Konvertierungstechnologien

## LibreOffice
**Positiv:**
- Open Source
- Unterstützt eine Vielzahl von Dateiformaten (z.B. DOCX, PDF, ODT)
- Kann durch Befehlszeilenoperationen automatisiert werden, ideal für Server-Umgebungen
- Geeignet für die Komprimierung und Konvertierung von Office-Dokumenten

**Negativ:**
- Hauptsächlich für Office-Dokumente geeignet, für andere Dateitypen weniger relevant
- Erfordert Installation und Konfiguration auf dem Server

## ImageMagick

**Positiv:**
- Open Source
- Leistungsstark für Bildverarbeitung und -komprimierung
- Unterstützt zahlreiche Bildformate und Transparenz
- Ermöglicht detaillierte Einstellmöglichkeiten zur Bildkomprimierung und -konvertierung

**Negativ:**
- Performance könnte bei sehr großen Bildverarbeitungsanfragen optimiert werden
- Komplexe Befehlszeilenoperationen erfordern eine gewisse Einarbeitungszeit

## FFmpeg

**Positiv:**
- Open Source
- Breite Unterstützung für Audio- und Videodateien
- Sehr leistungsfähig bei der Komprimierung und Konvertierung von Medieninhalten
- Automatisierbar durch Skripte

**Negativ:**
- Vielseitigkeit erfordert detaillierte Kenntnisse zur richtigen Nutzung
- Komplexe Befehle und Optionen können anfangs schwierig zu verstehen sein

## Pillow

**Positiv:**
- Open Source
- In Python geschrieben und gut geeignet für Bildverarbeitung in Python-Projekten
- Einfach zu benutzen in Python-Anwendungen und gut dokumentiert
- Kann Bilder komprimieren, zuschneiden und in andere Formate umwandeln

**Negativ:**
- Nur für Bildverarbeitung
- Nicht so leistungsstark wie spezialisierte Bildkomprimierungstools

## Sharp

**Positiv:**
- Open Source
- Sehr schnelles Bildverarbeitungstool für Node.js
- Effizient in der Speicher- und CPU-Nutzung
- Unterstützt gängige Bildoperationen, einschließlich Komprimierung und Transformation

**Negativ:**
- Architekturabhängige Installation kann Plattformprobleme verursachen
- Erfordert Kenntnisse in Node.js

## Custom Compression

**Positiv:**
- Höchstmaß an Flexibilität und Anpassbarkeit
- Ermöglicht spezialisierte Lösungen für spezifische Dateitypen oder -anforderungen
- Möglichkeit zur Integration von Algorithmen zur optimalen Komprimierung abhängig von den Dateieigenschaften

**Negativ:**
- Erfordert hohes Fachwissen und Entwicklungsressourcen
- Möglicherweise komplex in Entwicklung und Wartung

## HandBrake

**Positiv:**
- Open Source
- Spezialisiert auf Video-Transcodierung und Komprimierung
- Unterstützt zahlreiche Videoformate und bietet viele erweiterte Optionen zur Kodierung

**Negativ:**
- Fokussiert ausschließlich auf Video, für andere Dateitypen weniger geeignet
- Nicht für Echtzeit-Videoverarbeitung optimiert

## Ghostscript

**Positiv:**
- Open Source
- Geeignet für die Konvertierung und Komprimierung von PDFs
- Unterstützt eine Vielzahl von PostScript- und PDF-Dateien

**Negativ:**
- Fokussiert auf druckbezogene Dateitypen
- Konfiguration und Nutzung können komplex sein

***

## Empfehlung für Shrinkify

Für das Projekt Shrinkify sind die folgenden Technologien sinnvoll:
- ImageMagick: Für allgemeine Bildverarbeitung und -komprimierung auf einer Vielzahl von Formaten.
- Sharp: Ideal für eine JavaScript/Node.js-Umgebung aufgrund seiner Geschwindigkeit und Effizienz.

***

# Containerisierungstechnologien
## Docker

**Positiv:**
- Open Source und weit verbreitet 
- Ermöglicht schnelles und effizientes Erstellen, Bereitstellen und Ausführen von Anwendungen in Containern
- Große Community und umfangreiche Dokumentation
- Unterstützt verschiedene Entwicklungsumgebungen und erleichtert die Konsistenz über verschiedene Umgebungen hinweg

**Negativ:**
- Erfordert zusätzliche Tools wie Docker Compose oder Kubernetes für die Verwaltung komplexer Anwendungen
- Sicherheitsbedenken bezüglich Container-Isolation im Vergleich zu schwergewichtigeren VMs 

## OpenShift

**Positiv:**
- Bietet eine erweiterte Container-Plattform auf Basis von Kubernetes
- Integrierte Entwicklerwerkzeuge und DevOps-Workflows 
- Sicherheitsfeatures und Compliance-Tools auf Unternehmensebene
- Unterstützt kontinuierliche Integration und Bereitstellung (CI/CD) 

**Negativ:**
- Höhere Komplexität und Lernkurve im Vergleich zu Docker allein
- Kann für kleinere Projekte wie Shrinkify überdimensioniert sein

## Kubernetes

**Positiv:**
- Open Source und der De-facto-Standard für Container-Orchestrierung
- Bietet leistungsstarke Funktionen für das Management von groß angelegten verteilten Anwendungen
- Ermöglicht Automatisierung von Bereitstellungen, Skalierung und Betrieb von Anwendungskonfigurationen

**Negativ:**
- Komplexer und steiler Lernprozess erforderlich 
- Benötigt zusätzliche Werkzeuge (z.B. Helm) für Benutzerfreundlichkeit und Verwalten von Konfigurationen

## Helm

**Positiv:**
- Open Source und als "Paketmanager für Kubernetes" bekannt
- Vereinfacht die Verwaltung von Kubernetes-Anwendungen mittels vorkonfigurierter Charts
- Unterstützt Versionierung, Wiederverwendbarkeit von Paketen und einfache Rollbacks

**Negativ:**
- Abhängigkeit von der Verwendung von Kubernetes
- Kann für kleinere Projekte zusätzlichen Overhead verursachen

## Podman

**Positiv:**
- Open Source, kompatibel mit Docker-CLI, jedoch ohne Daemon
- Besser geeignete Sicherheit durch "Rootless" Container, was die Isolation verbessert
- Bietet die Möglichkeit zur Erzeugung und Verwaltung von Container-Pods

**Negativ:**
- Kleinere Community und weniger Unterstützung als Docker
- Migration von bestehenden Docker-Setups könnte zu Komplikationen führen

## Docker Compose

**Positiv:**
- Open Source und Erweiterung zu Docker, ideal für das Management von Multi-Container-Anwendungen
- Einfacher YAML-basierter Syntax für das Erstellen und Starten von Anwendungen
- Unterstützt eine einfache Migration von Anwendungsumgebungen

**Negativ:**
- Begrenzung auf Umgebungen, die Docker verwenden
- Im Vergleich zu Kubernetes weniger leistungsstark in groß angelegten Orchestrierungen

***

## Empfehlung für Shrinkify

Für das Projekt Shrinkify, das möglicherweise in großem Maßstab wachsen soll, wäre die folgende Kombination von Technologien sinnvoll:

- Docker + Docker Compose: Zusätzlich zur vorhandenen Erfahrung ermöglicht Docker Compose eine schnelle und unkomplizierte Verwaltung von Multi-Container-Anwendungen durch eine einfache Konfigurationsdatei. Es bietet eine konsistente Entwicklungs- und Testumgebung, die für unterschiedliche Umgebungen repliziert werden kann, und ist dabei ressourcenschonender als vollständige virtuelle Maschinen.
- Kubernetes + Helm: Sollte Shrinkify eine Skalierung erfordern, bieten Kubernetes und Helm die leistungsstarken Orchestrierungs- und Verwaltungsmöglichkeiten, obwohl sich ein gewisser Lernaufwand ergibt.

## Finale Entscheidung: Docker
- reicht für Containerisierung und sichert eine einfache, portable Umgebung

***


# Sicherheit

## Let’s Encrypt
**Positiv:**
- Open Source und kostenlos.
- Automatisierte Zertifikatserstellung und -erneuerung.
- Sehr weit verbreitet und zuverlässig.
- Unterstützt gängige Webserver wie Apache und NGINX.
- Fördert HTTPS-Nutzung, was Sicherheit und SEO-Ranking verbessert.

**Negativ:**
- Nur Domain-Validierung (DV); keine Extended Validation (EV).
- Setzt Automatisierung voraus, was initiale Konfiguration erschweren kann.
- Keine dedizierte Unterstützung für spezielle Anwendungsfälle oder interne Netzwerke.

**-> Empfehlung:** Gut geeignet für Shrinkify, da es eine einfache und kostenfreie Methode ist, HTTPS zu integrieren.


## Hashing Libraries (bcrypt, Argon2)
**Positiv:**
- Bcrypt: Sicher gegen Rainbow-Table-Angriffe, einfach zu implementieren.
- Argon2: Gewinner des Password Hashing Competitions, hohe Sicherheit gegen Side-Channel-Attacken.
- Hohe Flexibilität in der Konfiguration (z. B. Salt-Länge, Iterationen).
- Unterstützt von allen gängigen Programmiersprachen.

**Negativ:**
- Erhöhte Ressourcenbelastung bei hoher Iterationszahl.
- Argon2 ist relativ neu und wird möglicherweise nicht von älteren Systemen unterstützt.
- Erfordert zusätzliches Wissen zur optimalen Konfiguration.

**-> Empfehlung:** Sehr geeignet für Shrinkify, insbesondere Argon2, da Sicherheit und Effizienz für Passwortschutz entscheidend sind.


## Rate Limiting (Redis, NGINX)
**Positiv:**
- Redis: Extrem schnell, unterstützt in-memory Datenhaltung.
- NGINX: Eingebaute Rate-Limiting-Funktionalität, einfach zu konfigurieren.
- Verhindert Brute-Force-Angriffe und schützt APIs vor Überlastung.
- Flexibel einsetzbar für unterschiedliche Ratenbegrenzungen (IP-basiert, Benutzer-basiert).

**Negativ:**
- Redis: Zusätzlicher Ressourcenbedarf, wenn nicht ohnehin eingesetzt.
- Komplexere Implementierung in Backend-Anwendungen.
- Zusätzlicher Overhead bei NGINX-Rate-Limiting bei sehr hoher Last.

**-> Empfehlung:** Redis ist sinnvoll für Anwendungen mit komplexeren Anforderungen, NGINX ist optimal für einfaches Rate Limiting.


## HSTS (HTTP Strict Transport Security)
**Positiv:**
- Erzwingt HTTPS für alle zukünftigen Anfragen, schützt vor Downgrade-Attacken.
- Einfache Implementierung mit einem HTTP-Header.
- Verbessert Sicherheit und Benutzervertrauen.

**Negativ:**
- Falsche Konfiguration kann Nutzer aussperren, wenn HTTPS nicht korrekt eingerichtet ist.
- Cache-Busting ist nicht ohne weiteres möglich.

**-> Empfehlung:** Unbedingt für Shrinkify nutzen, da es Sicherheitsrisiken wie Man-in-the-Middle-Angriffe minimiert.


## OAuth & OpenId Connect
**Positiv:**
- Standardisierte Protokolle für Authentifizierung und Autorisierung.
- Ermöglicht Integration von Drittanbietern (z. B. Google, Microsoft).
- Flexibel einsetzbar für Single Sign-On (SSO) und Zugriffskontrolle.

**Negativ:**
- Komplexe Implementierung, insbesondere bei Self-Hosting.
- Erfordert zusätzliche Libraries und Services.
- Sicherheitslücken bei falscher Konfiguration möglich.

**-> Empfehlung:** Gut geeignet für Shrinkify, wenn Benutzerkonten und SSO benötigt werden.


## JWT (JSON Web Tokens)
**Positiv:**
- Leichtgewichtiges und sicheres Format für Token-basierte Authentifizierung.
- Unterstützt rollenbasierte Zugriffskontrolle durch Claims.
- Kann in Frontend und Backend einfach verwendet werden.
- Plattformunabhängig.

**Negativ:**
- Token können kompromittiert werden, wenn nicht sicher gespeichert.
- Kein automatischer Mechanismus zur Token-Widerrufung.

**-> Empfehlung:** Sehr geeignet für Shrinkify, ideal für sessionlose Authentifizierung.


## Content Security Policy (CSP)
**Positiv:**
- Schützt vor Cross-Site Scripting (XSS) und anderen Code-Injection-Angriffen.
- Konfigurierbar per HTTP-Header.
- Unterstützt die Nutzung von sicheren Ressourcen (Whitelisting).

**Negativ:**
- Falsche Konfiguration kann legitime Inhalte blockieren.
- Einarbeitung in komplexere Policies notwendig.

**-> Empfehlung:** Für Shrinkify wichtig, da es den Schutz vor XSS erhöht.


## HTTPS (TLS/SSL)
**Positiv:**
- Verschlüsselt Datenübertragung, schützt vor Man-in-the-Middle-Angriffen.
- Universell einsetzbar, weit verbreitet.
- Fördert Benutzervertrauen und SEO.

**Negativ:**
- Zertifikate müssen regelmäßig erneuert werden.
- Einrichtungsaufwand bei älteren Servern oder Systemen.

**-> Empfehlung:** Absolut essenziell für Shrinkify. In Kombination mit Let’s Encrypt die erste Wahl.

***

## Empfehlung für Shrinkify

Shrinkify sollte eine umfassende Sicherheitsstrategie verfolgen, die auf HTTPS mit Let’s Encrypt basiert, HSTS und CSP zur Absicherung gegen Angriffe einsetzt, sowie Argon2 für Passwortschutz und JWT für Authentifizierung verwendet. Für Authentifizierung und Autorisierung empfiehlt sich OAuth/OpenID Connect, falls Benutzerkonten nötig sind. Rate Limiting sollte je nach Bedarf mit Redis oder NGINX implementiert werden, um API-Schutz und Brute-Force-Prävention zu gewährleisten.

## Finale Entscheidung: JWT
- Leichte, sichere und effiziente Lösung, um personalisierte Upload-Links zu schützen

Hauptgrund, weswegen wir der ursprünglichen Sicherheitsstrategie nicht exakt gefolgt sind: 
- Keine Verwendung von Login-System mit Benutzerkonten

***