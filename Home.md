### Projektidee 

Es soll eine Webapplikation erstellt werden, die es einem ermöglicht, bestimmte Benutzerinformationen graphisch darzustellen. Die Webapplikation ist für Überwachungszwecke gedacht und somit nur von Administratoren aufrufbar. Gewöhnliche User bekommen diese Ansicht nie zu sehen. Um an die Benutzerinformationen zu gelangen, wird eine Mobileapplikation bereitgestellt. Nur mit der Mobileapplikation können Benutzer Bilder erfassen, posten und in einer Galerie betrachten. Beim Hochladen von Bildern, in unserem Fall Fahrzeugbilder, werden zusätzliche Informationen mitgeliefert. Das können GPS Daten, Zeitpunkt der Aufnahme oder diverse benutzergenerierte Daten sein. Mithilfe dieser Daten, werden in der Webapplikation verschiedene Graphiken erzeugt. Sie bilden Verläufe, wie etwa «Anzahl neuer Uploads» in einem gewünschten Zeitbereich oder «am häufigsten fotografierte Automarke» etc. Um aussagekräftige Graphiken anzuzeigen, werden vorab programmierte Abfragen dargestellt. Eigene Abfragen sind nicht vorgesehen. Nebst den Abbildungen können auch Kartenausschnitte erzeugt werden, welche die Positionen ausgewählter Fahrzeuge anzeigen können. Damit wird ersichtlich, wo die meisten Fotos gepostet werden, bzw. wo die Community am aktivsten ist. Im Hintergrund arbeitet eine Datenbank, die alle erstellten Bilder speichert und verwaltet. Gelöschte Bilder tauchen nicht mehr in der Galerie auf, sind jedoch noch immer in der Datenbank hinterlegt. Das gleiche gilt für die Informationen zum Bild. 
Das Projekt gliedert sich in drei Teilbereiche

* Mobileapplikation
+    Nimmt mithilfe der Kamera Bilder auf. 
+    Nebst dem Bild, sendet es weitere Informationen zum Server
+    Erstellt eine Galerie, von den erfassten Bildern
* Webapplikation
+    Erstellt Datenbezogene Graphiken, die nur für Administratoren bestimmt sind.
+    Kartenausschnitte werden in Zusammenhang mit den Bildinformationen erstellt.
* Backend System
+    Verwaltet und legt Bilder ab. 
+    Erzeugt eine Verbindung zur Datenbank
+	Stellt API’s zur Verfügung


