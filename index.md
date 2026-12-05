# Datenschutzerklärung für Phiking

Stand: 5. Dezember 2026

## Verantwortlicher und Kontakt

Philipp Schrock<br>
Deutschland<br>
[Philipp.Schrock@iCloud.com](mailto:Philipp.Schrock@iCloud.com)

## Aufzeichnung und Speicherung deiner Tracks

Mit Phiking kannst du auf dem iPhone und auf der Apple Watch Strecken aufzeichnen und auf dem iPhone oder iPad ansehen und organisieren. Du brauchst dafür kein Phiking-Konto. Die App enthält keine Werbung und keine eingebundenen Tracking- oder Analyse-SDKs.

Wenn du eine Aufzeichnung startest und den Standortzugriff erlaubst, speichert Phiking präzise Standortpunkte mit Zeitstempel, Höhe, Messgenauigkeit und, soweit verfügbar, Geschwindigkeit und Bewegungsrichtung. Bei Aufnahmen mit der Apple Watch kann außerdem die relative Höhe aus dem Barometer gespeichert werden. Aus diesen Messwerten erstellt die App die Streckenansicht, Höhen- und Geschwindigkeitsprofile sowie Statistiken zu Distanz und Dauer. Während einer laufenden Aufnahme kann Phiking den Standort auch im Hintergrund erfassen, etwa bei gesperrtem Bildschirm. Du kannst die Standortberechtigung in den Systemeinstellungen ändern. Ohne sie kann Phiking keine Strecke aufzeichnen.

Phiking speichert die Tracks, Tracknamen, Sammlungen und Einstellungen auf dem Gerät. Zur Fehlersuche kann ein Track ein Diagnoseprotokoll enthalten. Dazu gehören beispielsweise Zeitpunkt und Ergebnis der Standortmessungen. Bei Aufnahmen auf der Apple Watch kann das Protokoll auch Koordinaten der ersten Standortmessungen enthalten.

## Apple Watch und iPhone

Die Watch-App überträgt abgeschlossene Tracks einschließlich ihrer Messpunkte und vorhandener Diagnoseprotokolle über Apples WatchConnectivity an das gekoppelte iPhone. Bis das iPhone die Übernahme bestätigt, bleibt eine Kopie auf der Watch. Nach der Bestätigung entfernt Phiking diese Kopie. Die Apps tauschen auch Einstellungen zum Trainingstyp und zum Speichern in Health aus.

Für die Aufzeichnung führt Phiking auf der Watch zusätzlich eine lokale Arbeitsdatei mit dem Diagnoseprotokoll. Nach dem erfolgreichen Speichern des Protokolls im abgeschlossenen Track löscht Phiking diese Arbeitsdatei. Wenn das Speichern fehlschlägt, bleibt sie für den nächsten Versuch verfügbar.

## Optionale iCloud-Synchronisierung

Die Synchronisierung ist standardmäßig ausgeschaltet. Wenn du sie aktivierst, gleicht Phiking gespeicherte Tracks, Messpunkte, Sammlungen und vorhandene Diagnoseprotokolle zwischen deinem iPhone und iPad ab. Die Daten liegen in der privaten CloudKit-Datenbank deines Apple Accounts. Phiking betreibt dafür keinen eigenen Server. Ich habe als Entwickler über das Entwicklerportal keinen regulären Zugriff auf die Inhalte dieser privaten Datenbank. [Apple Account & Datenschutz](https://www.apple.com/de/legal/privacy/data/de/apple-account/)

Wenn du die Synchronisierung ausschaltest, bleiben bereits synchronisierte Daten in iCloud erhalten. Bei aktiver Synchronisierung wird das Löschen eines Tracks nach erfolgreichem Abgleich auch auf die anderen verbundenen Geräte übertragen. Ein Apple-Gerätebackup ist von der Phiking-Synchronisierung getrennt und richtet sich nach deinen Systemeinstellungen. [Apple Account & Datenschutz](https://www.apple.com/de/legal/privacy/data/de/apple-account/)

## Apple Health

Die Apple Watch nutzt für die Aufzeichnung eine HealthKit-Trainingseinheit. Diese ermöglicht die Aufnahme auch im Hintergrund. Während der Einheit kann die Apple Watch abhängig vom Trainingstyp automatisch Messwerte wie die Herzfrequenz erfassen. Phiking verwendet die Trainingseinheit auch bei ausgeschaltetem Speichern in Health. In diesem Fall verwirft Phiking beim Beenden die Ergebnisse der Trainingseinheit, ohne einen Trainingseintrag zu speichern. [Apple zur Aufzeichnung von Trainingseinheiten](https://developer.apple.com/documentation/healthkit/running-workout-sessions)

Die Option „Trainings in Health speichern“ ist standardmäßig ausgeschaltet. Wenn du sie einschaltest und Health den Zugriff erlaubt, kann das Gerät, mit dem du aufzeichnest, ein Training mit Trainingstyp, Beginn und Ende in Apple Health speichern. Bei einer Aufnahme auf der Apple Watch kann der Health-Eintrag zusätzlich automatisch erfasste Messwerte enthalten. Der GPS-Track bleibt in der Phiking-Bibliothek. Die von HealthKit automatisch erfassten Messwerte übernimmt Phiking nicht in diese Bibliothek. Du kannst die Berechtigungen in den Systemeinstellungen ändern und bereits gespeicherte Trainings in Apple Health löschen.

## Kartenansicht, Export und Löschen

Phiking nutzt Apple Karten als Hintergrund für die Streckenansicht und zeichnet die gespeicherte Strecke darüber auf deinem Gerät ein. Beim Abruf der Karte kann Apple Informationen zum angezeigten Kartenausschnitt verarbeiten. [Apple Karten & Datenschutz](https://www.apple.com/de/legal/privacy/data/de/apple-maps/)

Du kannst einzelne Tracks exportieren oder einen JSON-Export deiner Track-Bibliothek mit Messpunkten, Sammlungen und vorhandenen Diagnoseprotokollen erstellen. Du wählst beim Export, wo du die Datei ablegst oder mit wem du sie teilst. Exportierte Tracks und Diagnoseprotokolle können präzise Standortinformationen enthalten. Prüfe deshalb, mit wem du diese Dateien teilst.

Tracks bleiben gespeichert, bis du sie löschst oder die lokalen App-Daten entfernst. Wenn du einen Track in Phiking löschst, entfernt die App die damit verknüpften Messpunkte und das im Track gespeicherte Diagnoseprotokoll. Zuvor exportierte Dateien und separat gespeicherte Health-Einträge bleiben bestehen. Eine Deinstallation entfernt die lokalen App-Daten. Bereits synchronisierte iCloud-Daten können bei einer Neuinstallation und erneut aktivierter Synchronisierung wieder geladen werden.

## TestFlight und Support

Wenn du eine Betaversion über TestFlight nutzt, stellt mir Apple automatisch Nutzungs- und Absturzinformationen zur Fehlersuche bereit. Bei Einladungen per E-Mail kann ich auch deinen Namen und deine E-Mail-Adresse sehen. Wenn du freiwillig Feedback sendest, können dein Text, Screenshots sowie gegebenenfalls Name und E-Mail-Adresse übermittelt werden. Ich verwende diese Informationen für die Betreuung des Betatests und zur Untersuchung gemeldeter Probleme.

TestFlight-Feedback speichert Apple nach eigenen Angaben ein Jahr. Absturzprotokolle und Nutzungsinformationen kann Apple speichern, bis die betreffenden Fehler behoben sind. [TestFlight & Datenschutz](https://www.apple.com/de/legal/privacy/data/de/test-flight/)

Wenn du mir per E-Mail schreibst, verarbeite ich deine E-Mail-Adresse und die mitgeschickten Inhalte, um deine Anfrage zu beantworten. Dazu können ein Diagnoseprotokoll oder ein Screenshot gehören, wenn du sie freiwillig teilst. Für die E-Mail-Kommunikation nutze ich iCloud Mail. Ich bewahre die Korrespondenz so lange auf, wie sie zur Bearbeitung und für notwendige Rückfragen benötigt wird. [Apple Account & Datenschutz](https://www.apple.com/de/legal/privacy/data/de/apple-account/)

## Diese Website

Diese Datenschutzerklärung wird über GitHub Pages bereitgestellt. Laut GitHub werden die IP-Adressen von Besuchern aus Sicherheitsgründen protokolliert. Informationen zur Verarbeitung durch GitHub und zu möglichen internationalen Datenübermittlungen stehen in den Datenschutzhinweisen von GitHub. [GitHub Pages und Datenerfassung](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages#data-collection) · [GitHub-Datenschutzerklärung](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement)

## Deine Datenschutzrechte

Unter den gesetzlichen Voraussetzungen hast du das Recht auf Auskunft, Berichtigung, Löschung, Einschränkung der Verarbeitung und Datenübertragbarkeit. Soweit eine Verarbeitung auf einem berechtigten Interesse beruht, kannst du ihr unter den gesetzlichen Voraussetzungen widersprechen. Eine erteilte Einwilligung kannst du mit Wirkung für die Zukunft widerrufen.

Du kannst dich über die oben genannte E-Mail-Adresse an mich wenden. Du hast außerdem das Recht, dich bei einer Datenschutzaufsichtsbehörde zu beschweren.
