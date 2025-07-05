# Aktion (Action)

Führt Logik aus, die als eine singuläre Einheit gruppiert ist.

Die Gruppierung von Logik in der Softwareentwicklung, geschweige denn in der Spieleentwicklung, stellt eine nicht triviale Aufgabe dar. Eine beträchtliche Menge an Logik wird zudem zwischen unterschiedlichen Elementen geteilt, die ansonsten keinerlei Gemeinsamkeiten aufweisen. Die **Aktion** ermöglicht die Trennung von Code in individuelle Aufgaben zur Vereinfachung, Wiederverwendbarkeit und Flexibilität in der Spiellogik, Benutzeroberflächenlogik und weiteren Anwendungsbereichen.

# Aktionsfabrik (ActionFactory)

Schnittstelle zur Erstellung von Aktionen mit Editor-gesteuerten Parametern.

Diese Ressource entkoppelt die tatsächlichen Aktionen, die von Aktionslisten verarbeitet werden, von den Daten, die zu ihrer Erstellung verwendet werden. Dies ermöglicht eine dynamisch nachladbare Spiellogik, die zwischen Objekten geteilt werden kann, welche Aktionen nutzen, sowie für Anwendungsfälle, in denen die Logik unabhängig von der durch eine Instanz dieser Ressource erzeugten Aktion ist.

# Aktionsliste (ActionList)

Ein Allzweck-Befehlsmuster-System.

Das Befehlsmuster ist für die Spieleentwicklung äußerst wichtig. Viele Aktionen in Spielen erfolgen in diskreten Sequenzen, was sich manuell im Code nur mühsam definieren lässt. AnimationPlayers und Tweens erfüllen diesen Zweck bedingt, sind jedoch nicht flexibel genug für komplexe Verhaltensweisen. Die **Aktionsliste** bietet eine Lösung zur Ausführung beliebiger Spiellogik in der gewünschten Reihenfolge, mit Methoden zur Manipulation und Organisation der Spiellogik in trennbaren Aktionen, auf Weisen, die mit AnimationPlayers oder Tweens allein nicht möglich sind.

# Aktionsprozessor (ActionProcessor)

Verwaltet die Sammlung und Verarbeitung von Aktionslisten in Aktualisierungsschleifen.

Das manuelle Erstellen, Ausführen, Organisieren und Verflechten diskreter und kontinuierlicher Logik in den Aktualisierungsschleifen eines Spielobjekts (z. B. Godots Node und Node._process / Node._physics_process) ist stets umständlich. Der Aktionsprozessor vereinfacht dies, indem er die Aktualisierungsschleifen mithilfe von Aktionslisten abstrahiert und die Manipulation komplexer Logik auf die zuvor genannten Weisen ermöglicht, indem er Aktionen jeglicher Art zu diesen hinzufügt.

Man kann dies als eine "Aktor"-Klasse betrachten, ähnlich wie in anderen Spiel-Engines, aber im Gegensatz zu den Aktoren in anderen Engines ist ein "Aktionsprozessor" generischer und kann auf Objekte angewendet werden, die nicht notwendigerweise Teil der sichtbaren oder hörbaren Spielwelt sind (z. B. Spielsysteme, Spiel-Benutzeroberflächen usw.).
