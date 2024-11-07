Die Webanwendung Shrinkify ermöglicht es, große Dateien, wie Bilder, Videos und Audiodateien, automatisch zu optimieren. Das bedeutet, die Dateigröße wird reduziert, ohne die Qualität wesentlich zu beeinträchtigen, sodass weniger Speicherplatz benötigt wird und die Dateien schneller verarbeitet und übertragen werden können.
Shrinkify sorgt dafür, dass diese Dateien vor dem Hochladen in ein Content-Management-System (CMS) komprimiert werden. Ein CMS ist eine Software, die zur Verwaltung und Veröffentlichung digitaler Inhalte wie Webseiten oder Social-Media-Plattformen verwendet wird. Mit Shrinkify lassen sich Speicherprobleme vermeiden und Leistungseinbußen verhindern, die auftreten, wenn zu große Dateien auf den Server hochgeladen werden und das CMS belasten.

Asset-Owner - Kunden - können über personalisierte Links ihre Dateien hochladen. Ein personalisierter Link ist ein eindeutiger, sicherer Link, der jedem Asset-Owner individuell zur Verfügung gestellt wird. Durch diesen Link können Asset-Owner einfach auf die Anwendung zugreifen, Dateien hochladen, und die Dateien werden automatisch komprimiert, ohne dass sie sich um technische Details kümmern müssen.
Content-Manager  – also Administratoren – haben dabei die Kontrolle über die Einstellungen der Dateioptimierung. Sie können festlegen, wie groß die Dateien nach der Komprimierung sein dürfen und wie stark sie optimiert werden sollen.
Die Anwendung verfolgt das Ziel, eine automatisierte Optimierung und Komprimierung von Dateien in verschiedenen Formaten wie JPEG, PNG, MP4 und MP3 zu ermöglichen. Dabei steht eine einfache und benutzerfreundliche Upload-Möglichkeit für Asset-Owner im Vordergrund. Content-Manager erhalten umfassende Kontrollmöglichkeiten, um spezifische Vorgaben hinsichtlich Dateigröße und -auflösung festzulegen und den gesamten Upload-Prozess zu überwachen. Die Anwendung ist darauf ausgelegt, skalierbar zu sein, sodass sie auch bei einer hohen Anzahl gleichzeitiger Nutzer zuverlässig funktioniert.

Zu den zentralen Funktionen gehört ein personalisierter Upload-Link, über den Asset-Owner ihre Dateien hochladen und automatisch optimieren lassen können. Für die Administratoren wird ein übersichtliches Dashboard bereitgestellt, das es ihnen erlaubt, Komprimierungsparameter sowie Dateigrößenlimits zu definieren und die Upload-Aktivitäten der Kunden zu verfolgen. Zudem können sie Guthaben- und Zeitbegrenzungen festlegen, die beispielsweise die maximale Anzahl hochladbarer Dateien oder das Ablaufdatum der Upload-Links regeln.

Die Anwendung richtet sich an Unternehmen und CMS-Administratoren, die sicherstellen wollen, dass hochgeladene Dateien optimiert sind, sowie an Endkunden, die ohne technisches Wissen Dateien hochladen möchten.

## Stakeholder
Asset-Owner von Shrinkify sind Unternehmen oder Einzelpersonen, die regelmäßig große Mediendateien in ein CMS hochladen und eine einfache Lösung zur Dateikomprimierung suchen. Dazu gehören Endnutzer ohne technische Vorkenntnisse, die Dateien über einen personalisierten Link hochladen möchten, ohne sich um technische Details der Komprimierung kümmern zu müssen. Weiterhin zählen Unternehmen mit hohem Datei-Upload-Volumen, wie Marketingagenturen, Redaktionen und Social-Media-Agenturen, dazu. Sie können durch Shrinkify Speicherplatz sparen und die CMS-Performance verbessern. Auch mittelständische und größere Unternehmen, die ein zentrales CMS nutzen und mehrere Abteilungen haben, profitieren, da die Anwendung eine optimierte und unkomplizierte Lösung für Datei-Uploads innerhalb verschiedener Teams bietet.

Content-Manager sind CMS-Administratoren oder IT-Mitarbeiter, die für das Datei-Management zuständig sind. Sie definieren die Komprimierungseinstellungen, legen also fest, wie stark Dateien komprimiert werden und welche Formate und Auflösungen zulässig sind. Zusätzlich überwachen sie die Nutzerkontingente, indem sie Limits für Dateigrößen und Upload-Volumen setzen, um Speicherressourcen effizient zu verwalten. Admins erstellen und verwalten personalisierte Upload-Links mit voreingestellten Komprimierungs- und Upload-Parametern, die auch zeitlich begrenzt oder wiederverwendbar sein können. Bei technischen Problemen erhalten sie automatische Benachrichtigungen und leisten bei Bedarf Support, um sicherzustellen, dass der Upload-Prozess reibungslos verläuft.

## Proof of Concepts
| **Priorität** | **Herausforderung**                      | **Beschreibung**                                                                                                               | **Unterherausforderungen**                                                                                                   |
|---------------|------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------|
| 1             | Umgang mit großen Dateien                | Sicherstellen, dass große Dateien schnell und ohne Verzögerungen verarbeitet werden können.                                   | - Effiziente Dateikomprimierung, um Dateigröße zu reduzieren <br> - Vermeidung von Upload-Verzögerungen <br> - Schnelle Ladezeiten sicherstellen <br> - Reduzierung der Serverbelastung bei großen Dateien <br> - Verwaltung von Datei-Uploads ohne Qualitätsverlust |
| 2             | Skalierbarkeit und Parallelverarbeitung  | Gewährleisten, dass das System bei gleichzeitiger Nutzung mehrerer Asset-Owner stabil bleibt.                                 | - Unterstützung von mehreren gleichzeitigen Uploads <br> - Optimierung der Systemarchitektur für Lastverteilung <br> - Server-Lastüberwachung <br> - Implementierung von Lastspitzen-Management <br> - Priorisierung kritischer Prozesse bei hoher Auslastung |
| 3             | Intuitiver Upload-Prozess                | Entwicklung eines benutzerfreundlichen Upload-Prozesses, der auch für unerfahrene Nutzer geeignet ist.                        | - Einfache und klare Benutzeroberfläche <br> - Fortschrittsanzeige für Uploads <br> - Fehlermeldungen, die für Nutzer verständlich sind <br> - Minimierung der benötigten Schritte für den Upload <br> - Automatische Verarbeitung nach dem Upload <br> - Mobile Kompatibilität |
| 4             | Sicherheitsanforderungen                 | Schutz vor unautorisiertem Zugriff durch sichere Links und Implementierung eines Dateiprüfungssystems.                        | - Implementierung von sicheren, einmaligen Links <br> - Authentifizierung von Nutzern <br> - Zugriffsbeschränkungen je nach Nutzerrolle <br> - Verschlüsselung der Daten während des Uploads <br> - Dateiscanner, um schädliche Inhalte zu erkennen und zu blockieren |
| 5             | Performance bei starker Auslastung       | Sicherstellen, dass die Leistung auch bei hoher Auslastung nicht beeinträchtigt wird.                                         | - Implementierung von Caching-Mechanismen <br> - Reduktion von Antwortzeiten <br> - Ressourcenoptimierung durch Load-Balancing <br> - Optimierung der Datenbankzugriffe bei hoher Last <br> - Einsatz von Server-Monitoring-Tools zur frühzeitigen Problem-Erkennung |


## Marktrecherche
Cloudinary bietet eine umfassende Lösung für das Management von Medienassets. Die Plattform ermöglicht nicht nur automatische Kompression und Auflösungsanpassungen, sondern optimiert auch das Streaming von Videos. Aufgrund ihrer Vielseitigkeit und Funktionalitäten wird Cloudinary häufig von großen Unternehmen genutzt, die eine komplexe Medienverwaltung benötigen. Das Tool unterstützt auch die Verbesserung der Ladezeiten von Webseiten, was es für viele Nutzer attraktiv macht.
TinyPNG fokussiert sich auf die Bildoptimierung für PNG- und JPEG-Formate. Es ist besonders benutzerfreundlich und richtet sich an Nutzer, die eine einfache Lösung zur Bildkompression suchen, ohne sich mit technischen Details auseinandersetzen zu müssen. Obwohl die Funktionen für Administratoren begrenzt sind, spricht TinyPNG eine ähnliche Zielgruppe an, da es auch technisch weniger versierte Nutzer bedient.
Kraken.io bietet sowohl verlustfreie als auch verlustbehaftete Kompression für Bilder. Es lässt sich in verschiedene CMS-Plattformen integrieren und bietet eine API zur Automatisierung von Prozessen. Die Unterstützung für Video- und Audioformate ist jedoch begrenzt, was Kraken.io in seiner Vielseitigkeit einschränkt.

Die gesamte Marktrecherche [hier](https://github.com/ricardotimmr/entwicklungsprojekt-shrinkify/wiki/Martkrecherche)

## Aktueller Stand
Aktuell wurde bereits eine Concept Map erstellt, alle Use Cases sowie User Flow Charts für Content-Manager und Unternehmen/Einzelpersonen verfasst. Zusätzlich wurde eine Marktrecherche durchgeführt, um bestehende Lösungen und deren Schwächen zu analysieren.

## Contributors
Die Projektmitwirkenden an Shrinkify sind:
Cosima Hiromi Zink
Mia Charlotte Henrichsmeyer
Ricardo Timm

## Modelle

Concept-Map: https://github.com/ricardotimmr/entwicklungsprojekt-shrinkify/wiki/Concept-Map

User Flows:       https://github.com/ricardotimmr/entwicklungsprojekt-shrinkify/wiki/User-Flows

## Marktrecherche
TBD

## Meilensteinplan
TBD