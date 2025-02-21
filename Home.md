# Willkommen zum Projekt-Wiki

Willkommen im Wiki der Web-Anwendung zur Dateikomprimierung! Dieses Projekt hat das Ziel, eine einfache und effiziente Möglichkeit für Kunden zu bieten, große Bilder vor dem Hochladen in ein Content-Management-System (CMS) automatisch zu optimieren. Hier findest du alle relevanten Informationen zur Entwicklung, den Funktionen und der Nutzung dieser Anwendung.

---

## Inhalt

1. [Übersicht des Wiki](#übersicht-des-wiki)
2. [Funktionen der Anwendung](#funktionen-der-anwendung)
3. [Verwendung](#verwendung)
4. [Technologie-Stack](#technologie-stack)
5. [Admin-Dashboard](#admin-dashboard)
6. [Kundenseite](#kundenseite)
7. [Guthaben-System und Upload-Beschränkungen](#guthaben-system-und-upload-beschränkungen)
8. [Miro-Board](#miro-board)
9. [FAQ](#faq)
10. [Kontakt & Support](#kontakt--support)

---

## Übersicht des Wiki

Das Wiki enthält viele hilfreiche Artefakte und Dokumentationen zum Projekt Shrikify.

### Grundlegende Dokumentationen, Planungen und Architektur Skizzen: 
- [Exposé](https://github.com/ricardotimmr/entwicklungsprojekt-shrinkify/wiki/Expos%C3%A9)
- [Martkrecherche](https://github.com/ricardotimmr/entwicklungsprojekt-shrinkify/wiki/Martkrecherche) 
- [Concept Map](https://github.com/ricardotimmr/entwicklungsprojekt-shrinkify/wiki/Concept-Map)
- [User Flows](https://github.com/ricardotimmr/entwicklungsprojekt-shrinkify/wiki/User-Flows)
- [Personas](https://github.com/ricardotimmr/entwicklungsprojekt-shrinkify/wiki/Personas)
- [Proof of Concepts](https://github.com/ricardotimmr/entwicklungsprojekt-shrinkify/wiki/Proof-of-Concepts)
- [Architecture Decision Records](https://github.com/ricardotimmr/entwicklungsprojekt-shrinkify/wiki/Architecture-Decision-Records)

### Darstellung und Design: 
- [User Interface Design](https://github.com/ricardotimmr/entwicklungsprojekt-shrinkify/wiki/User-Interface-Design)
- [Plakat](https://github.com/ricardotimmr/entwicklungsprojekt-shrinkify/wiki/Plakat)

Das Projekt Tagebuch in Form einer wöchentlichen Dokumentation finden sie [hier](https://github.com/ricardotimmr/entwicklungsprojekt-shrinkify/wiki/Weekly-Documentation).

---

## Funktionen der Anwendung

1. **Automatische Dateikomprimierung und Optimierung:**
   - Die Web-Anwendung unterstützt verschiedene Dateiformate, darunter:
     - Bilder: JPEG, PNG
   - Dateien werden automatisch nach vorgegebenen Parametern (z.B. Dateigröße, Auflösung, Komprimierungsgrad) optimiert.

2. **Einfacher und personalisierter Dateiupload:**
   - Kunden können Dateien über einen personalisierten Link hochladen, ohne manuelle Anpassungen vornehmen zu müssen.
   - Der Link enthält die voreingestellten Optimierungsparameter und sorgt für eine nahtlose Benutzererfahrung.

3. **Guthaben- und Limit-System:**
   - Admins können für jeden Kunden ein individuelles Guthaben festlegen, das die Anzahl oder Größe der hochladbaren Dateien begrenzt.
   - Kunden werden informiert, wenn ihr Upload-Limit erreicht ist.

4. **Zeitraum-Begrenzung für Links:**
   - Personalisierte Links sind nur für einen bestimmten Zeitraum gültig und nur von dem zugewiesenen Kunden nutzbar.

5. **Direkter Download der optimierten Dateien:**
   - Nach dem Hochladen und der automatischen Optimierung können Kunden die Dateien direkt über einen Download-Button herunterladen.

6. **Admin-Dashboard für Einstellungen:**
   - Admins können über ein übersichtliches Dashboard Vorgaben für die Dateikomprimierung, Dateigröße und Auflösung festlegen.
   - Das Dashboard ermöglicht auch die Erstellung und Verwaltung von personalisierten Links sowie die Überwachung des verbleibenden Guthabens der Kunden.

7. **Fehlermeldungen und Upload-Abbruch:**
   - Kunden erhalten verständliche Fehlermeldungen, wenn Probleme auftreten (z.B. Dateiformat nicht unterstützt).
   - Der Upload-Vorgang kann abgebrochen werden, falls eine falsche Datei ausgewählt wurde.

8. **Fortschrittsanzeige:**
   - Während des Uploads und der Optimierung sehen Kunden eine Fortschrittsanzeige, die den Status des Prozesses zeigt.

9. **Benachrichtigungen:**
    - Kunden werden benachrichtigt, wenn ihre Dateien erfolgreich optimiert wurden und bereit zum Download sind.

---

## Verwendung

### Für Kunden
Kunden erhalten einen personalisierten Link, über den sie ihre Dateien hochladen können. Die Dateien werden automatisch basierend auf den Vorgaben des Admins optimiert und stehen anschließend direkt zum Download bereit.

### Für Admins
Admins können über ein Dashboard Vorgaben wie Dateigröße und Auflösung einstellen, Guthaben verwalten und personalisierte Upload-Links generieren.

---

## Technologie-Stack

Die genaue Technologie wird im Laufe des Projekts festgelegt. Mögliche Technologien könnten umfassen:
- **Frontend**: HTML, CSS,  JavaScript, Jetpack Compose 
- **Backend**: Node.js, Express.js  
- **Upload**: Multer, Google Drive,  Dropbox
- **Dateiverarbeitung (Komprimierung)**: Sharp
- **Datenbank**: SQLite
- **Sicherheit**: Jsonwebtoken, Input Validation
- **Deployment**: Docker

---

## Admin-Dashboard

Das Admin-Dashboard erlaubt es, benutzerdefinierte Links zu erstellen, die den Kunden zum Hochladen und Optimieren der Dateien bereitgestellt werden. Es enthält Funktionen wie:
- Vorgaben für die Optimierung festlegen (z.B. Komprimierung, Dateigröße).
- Verwaltung des Kunden-Guthabens (maximale Dateigröße, Anzahl der Uploads).
- Verwaltung der Links und deren Gültigkeitsdauer.

---

## Kundenseite

Die Kundenseite ermöglicht den einfachen Upload von Dateien über einen personalisierten Link. Keine technischen Kenntnisse erforderlich – die Optimierung erfolgt automatisch, und die optimierten Dateien stehen sofort zum Download bereit.

---

## Guthaben-System und Upload-Beschränkungen

Admins können ein Guthaben-System einrichten, das die Anzahl der hochladbaren Dateien oder die Dateigröße pro Kunde beschränkt. Kunden sehen den aktuellen Stand ihres Guthabens und erhalten Benachrichtigungen, wenn das Limit erreicht ist.

---

## Miro-Board

Eine visuelle Übersicht und detaillierte Projektplanung findest du auf dem Miro-Board:  
[Miro-Board - Web-Anwendung zur Dateikomprimierung](https://miro.com/app/board/uXjVLQGRIBo=/)

---

## FAQ

- **Welche Dateiformate werden unterstützt?**  
  Die Anwendung unterstützt die gängigsten Bild-, Video- und Audioformate wie JPEG, PNG, MP4 und MP3.

- **Wie lange sind die Links gültig?**  
  Links können zeitlich begrenzt werden, basierend auf den Einstellungen des Admins. Nach Ablauf des Zeitraums ist kein Zugriff mehr möglich.

- **Kann ich den Upload abbrechen?**  
  Ja, nach der Auswahl der Dateien können Dateien entfernt werden, falls diese falsch ausgewählt wurden.

---

## Kontakt & Support

Für Fragen oder Support wende dich bitte an das Entwicklungsteam:

- **Projektleiter**: Christian Noss  
  [Projektseite - Christian Noss](https://cnoss.github.io/entwicklungsprojekt/)
- **Entwicklungsteam Mitglieder:** [Mia Henrichsmeyer](https://github.com/miahenri), [Cosmia Zink](https://github.com/cosimazink) und [Ricardo Timm](https://github.com/ricardotimmr)

