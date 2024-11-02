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

## Proof of Concepts -> in Tabelle umformen
Um sicherzustellen, dass Shrinkify die beabsichtigten Ziele erreicht, wurden bereits in der Planungsphase einige potenzielle Herausforderungen identifiziert und analysiert. Eine der größten Herausforderungen besteht im Umgang mit großen Dateien: Die Anwendung muss große Dateien schnell und ohne Verzögerungen verarbeiten können, was vor allem bei umfangreichen Video- oder Audiodateien zu Engpässen führen könnte.

Zusätzlich erfordert Shrinkify eine hohe Skalierbarkeit und Parallelverarbeitung, da die Anwendung für eine gleichzeitige Nutzung durch mehrere Asset-Owner ausgelegt ist. Es muss gewährleistet sein, dass das System auch bei starker Auslastung stabil bleibt und die Performance nicht nachlässt. Auch der Upload-Prozess spielt eine wichtige Rolle: Der Upload sollte intuitiv gestaltet sein, damit auch unerfahrene Nutzer problemlos Dateien hochladen können. Technische Herausforderungen könnten hier das Benutzererlebnis negativ beeinflussen.

Ein weiterer zentraler Aspekt sind die Sicherheitsanforderungen. Um unautorisierten Zugriff zu verhindern, müssen die generierten Links sicher gestaltet sein. Zudem sollte ein System zur Dateiprüfung implementiert werden, um potenziell schädliche Dateien frühzeitig zu erkennen und zu blockieren.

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