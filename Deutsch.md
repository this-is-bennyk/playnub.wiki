# Aktion (Action)

Führt Logik aus, die als eine singuläre Einheit gruppiert ist.

Die Gruppierung von Logik in der Softwareentwicklung, geschweige denn in der Spieleentwicklung, stellt eine nicht triviale Aufgabe dar. Eine beträchtliche Menge an Logik wird zudem zwischen unterschiedlichen Elementen geteilt, die ansonsten keinerlei Gemeinsamkeiten aufweisen. Die **Aktion** ermöglicht die Trennung von Code in individuelle Aufgaben zur Vereinfachung, Wiederverwendbarkeit und Flexibilität in der Spiellogik, Benutzeroberflächenlogik und weiteren Anwendungsbereichen.

# Aktionsliste (ActionList)

Ein Allzweck-Befehlsmuster-System.

Das Befehlsmuster ist für die Spieleentwicklung äußerst wichtig. Viele Aktionen in Spielen erfolgen in diskreten Sequenzen, was sich manuell im Code nur mühsam definieren lässt. AnimationPlayers und Tweens erfüllen diesen Zweck bedingt, sind jedoch nicht flexibel genug für komplexe Verhaltensweisen. Die **Aktionsliste** bietet eine Lösung zur Ausführung beliebiger Spiellogik in der gewünschten Reihenfolge, mit Methoden zur Manipulation und Organisation der Spiellogik in trennbaren Aktionen, auf Weisen, die mit AnimationPlayers oder Tweens allein nicht möglich sind.
