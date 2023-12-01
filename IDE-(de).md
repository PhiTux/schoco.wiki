In der IDE (integrierten Entwicklungsumgebung) hat die Lehrkraft nun alle Möglichkeiten, eine Aufgabe zu erstellen.

[[https://github.com/PhiTux/schoco/blob/main/readme/IDE.png]]

## Dateibereich

Der Dateibereich ist links oben. Hier werden alle Dateien angezeigt, die zu einem Projekt gehören. Die Dateien können hier auch umbenannt oder gelöscht werden. Über den Menüpunkt "Projekt" können auch neue Dateien erstellt werden.

Zu Beachten sind folgende Dinge:
1. Mit der Option **Als Einstiegspunkt setzen** kann/muss diejenige Datei ausgewählt werden, welche die main-Methode beinhaltet. Diese Datei wird auch immer mit einem Haus 🏠 markiert. Zu Beginn eines leeren Projekts ist dies korrekt auf die Datei `Schoco.java` gesetzt.
2. Die Datei `Tests.java` kann nicht umbenannt werden. In dieser Datei müssen die JUnit-Tests geschrieben werden, welche beim Klicken auf "Testen" ausgeführt werden. Schüler/innen sehen diese Datei **nicht**; weder in Aufgaben noch in eigenen Projekten.


## Projektbeschreibung

Links unten ist die Projektbeschreibung. Diese ist auch in der Projektübersicht in Home unter dem Titel sichtbar.

Sie ist dafür da, den Schüler/innen eine Beschreibung der Aufgabe zu geben. Sie kann jederzeit geändert werden.


## Erstellen einer Aufgabe

Nutze die JUnit-Tests in der Datei `Tests.java`, um dort alle automatischen Testfälle für die Methoden abzudecken (siehe [[JUnit-Tests anlegen|JUnit-Tests-anlegen-(de)]]). Es empfiehlt sich, die Aufgaben für die Schüler/innen so zu stellen, dass ein Methodengerüst bereits definiert ist und nur noch der Methodenrumpf implementiert werden muss. Anschließend kann man mit JUnit die Methoden-Ausgabe für beliebig viele Parameter testen. Denke bei der Prüfung insbesondere an **Rand-/Sonderfälle** (leerer String, leeres Array, negative Zahlen, etc.).

Erst sobald die Aufgabe fix und fertig ist, sodass die Schüler/innen direkt mit der Bearbeitung beginnen könnten, klickt man oben auf "Aufgabe erstellen".

Im sich öffnenden Fenster wird erklärt, wie Aufgaben funktionieren. Lies dir die Erklärung aufmerksam durch!

Dort müssen drei Dinge getan werden (keine Sorge, all diese Einstellungen können später noch geändert werden):
1. Wähle den Kurs, an den die Aufgabe gestellt wird. Alle Schüler/innen dieses Kurses werden die Aufgabe sofort sehen, sobald sie sich einloggen.
2. Wähle die Abgabefrist. Diese ist dazu gedacht, dass die Schüler/innen bis zu diesem Zeitpunkt Zeit haben, die Aufgabe zu bearbeiten. Nach Ablauf der Zeit ändert sich allerdings aktuell <ins>noch nichts</ins> an dem Projekt. Es gibt also aktuell noch keinerlei programmierte Einschränkung die sich aus dem Ablauf der Frist ergibt. Die Abgabefrist dient also aktuell lediglich als "Orientierung" für die Schüler/innen, ab wann die Lehrkraft mit der Korrektur oder Kontrolle beginnen kann.
3. Setze eine vernüftige (möglichst kurze) Rechenzeit. 

Wenn die Aufgabe erfolgreich erstellt wurde, dann ist sie anschließend in "Home" zu finden. Sowohl für die Lehrkraft als auch für die Schüler/innen.

Um die IDE zu verlassen klickt man rechts oben und wird anschließend zu "Home" umgeleitet.

Als nächstes wechseln wir in die [[Sichtweise eines Schülers|Sichtweise-eines-Schülers-(de)]]