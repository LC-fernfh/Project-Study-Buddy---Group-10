## Missverständnisse aus dem Video
### 1. Missverständnis
| Schritt | Anweisung                                                         | Was tatsächlich geschah                                                               |
| ------- | ----------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| 1       | Zwei Scheiben Brot holen, Buttermesser und Erdnussbutter besorgen | Anweisung brauchbar                                                                   |
| 2       | Eine Scheibe Brot nehmen und mit dem Buttermesser bestreichen     | Brot wurde mit dem Messer auf dem Tisch **ohne Erdnussbutter** verschmiert            |
| 3       | (implizit angenommen) Erdnussbutter aus dem Glas holen            | Fehlte – es wurde nicht gesagt, wie viel und wie die Erdnussbutter aus dem Glas kommt |
| 4       | Marmelade auf die andere Brotseite verteilen                      | Marmeladentube wurde **ungeöffnet** auf das Brot gedrückt                             |
| 5       | Beide Brotscheiben übereinanderlegen und abbeißen                 | Brote wurden **ohne** Erdnussbutter und Marmelade übereinandergelegt                  |
|         | **Endresultat**                                                   | Unklar: welche Scheibe oben/unten liegt, zwei unbeschmierte Brothälften.              |

**Fazit**: Implizites Wissen ("das ist doch klar") nicht voraussetzen. Auch scheinbar triviale Zwischenschritte genau benennen.

### 2. Missverständnis

| Schritt | Anweisung                                                       | Was tatsächlich geschah                                                           |
| ------- | --------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| 1       | Zwei Scheiben Weißbrot holen, Deckel der Erdnussbutter abnehmen | Anweisung verständlich, funktionierte                                             |
| 2       | Buttermesser nehmen und in das Erdnussbutterglas stecken        | Messer wurde ins Glas gesteckt – Formulierung funktionierte, war aber unglücklich |
| 3       | Etwas Erdnussbutter mit dem Messer entnehmen                    | Menge unklar – Auftraggeberin meinte "viel", schrieb es aber nicht                |
| 4       | Marmelade öffnen und aufs Brot drücken                          | Tube wurde aufs Brot gedrückt, **ohne Marmelade zu verteilen**                    |
|         | **Endresultat**                                                     | Die geschlossene Marmeladentube lag zwischen den beiden Toastscheiben             |

**Fazit**: Mengen präzise definieren (z. B. "ca. 2 EL"). Jede Zutat braucht die vollständige Handlungskette: öffnen → entnehmen → auftragen → verteilen.

### 3. Missverständnis
| Schritt | Anweisung                                                           | Was tatsächlich geschah                                                                         |
| ------- | ------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| 1       | Zwei Toastbrote und Erdnussbutter holen                             | Funktionierte wunderbar                                                                         |
| 2       | Deckel abschrauben, Messer in das Glas stecken                      | Wurde korrekt ausgeführt, Messer steckte im Erdnussbutterglas                                   |
| 3       | Marmelade besorgen, Glas öffnen, viel Marmelade aufs Brot schmieren | "Viel" war keine konkrete Mengenangabe, es wurde sehr viel Marmelade verschmiert.               |
| 4       | Buttermesser mit dem Erdnussglas nehmen und aufs Brot streichen     | **Das Glas selbst** wurde auf das Brot geschmiert, nicht das Messer mit Erdnussbutter.          |
| 5       | Buttermesser nehmen, Marmelade auf das gesamte Brot schmieren       | Marmelade wurde auf **Vorder- und Rückseite** des Brotes geschmiert – Seite war nicht definiert |
| 6       | Beide Scheiben übereinanderlegen                                    | Unklar, welche Seiten aufeinander liegen sollen                                                 |
|         | **Endresultat**                                                     | Die Brotscheiben wurden unliebsam aufeinander gelegt.                                           |


**Fazit:** Formulierungen eindeutig halten – Grammatik entscheidet darüber, ob das Glas oder das Messer das Werkzeug ist. Seiten (obere/untere Brotsseite) explizit benennen.


## Transfer zum Study Buddy
**Ausgangsanforderung:**
Ausgangspunkt ist die Randbedingung REQ-005 „Einbindung in bestehende Prozesse“, Kategorie Business, Quelle Studienadministration, Status Entwurf. Sie besagt bisher lediglich, dass der Study Buddy in bestehende Studienprozesse eingebunden wird und keine Parallelstrukturen entstehen sollen.

**Mögliche Missverständnisse:**
Wie in der Exact Instructions Challenge führt diese vage Formulierung zu Interpretationsspielräumen. Es ist weder definiert, was „Einbindung“ technisch bedeutet (bloßer Link vs. Schnittstelle), noch welche konkreten Prozesse gemeint sind. Ohne genaue Abgrenzung könnte das Entwicklerteam eine eigene Wissensdatenbank anlegen, was genau jene doppelte Datenpflege und widersprüchlichen Auskünfte erzeugt, die verhindert werden sollen. Zudem fehlt ein objektives Kriterium zur Überprüfung.
Verbesserte Anforderung als User Story

**Um dies zu präzisieren, lautet die überarbeitete User Story:** 
Als Mitarbeiter:in der Studienadministration möchte ich, dass der Study Buddy bei organisatorischen Fragen ausschließlich auf bestehende Quellen Online Campus, Studienhandbuch, Ticketsystem verweist bzw. diese über Schnittstellen abruft, ohne eigene Inhaltsdatenbanken oder Kontaktkanäle aufzubauen, damit Studierende verlässliche Auskünfte erhalten und kein doppelter Pflegeaufwand entsteht.

**Überprüfbarkeit und Akzeptanzkriterien:**
Die Anforderung ist überprüfbar, wenn der Study Buddy erstens keine eigenen Kopien von Fristen oder Zuständigkeiten speichert Single Source of Truth, zweitens Anfragen direkt an bestehende Support-Kanäle übergibt, drittens per Single Sign-On im Online Campus integriert ist und viertens von der Studienadministration anhand von zehn definierten Standard-Anwendungsfällen erfolgreich getestet wurde.


## Reflexion
Die Übung hat uns gezeigt, dass Anforderungen nicht an fehlendem Fachwissen scheitern, sondern an stillschweigenden Annahmen: Was für die Auftraggeber:innen selbstverständlich ist, wird bei wörtlicher Umsetzung schnell zu einem völlig anderen Ergebnis. Für das Requirements Engineering nehmen wir deshalb mit, Anforderungen vollständig, eindeutig formuliert und mit konkreten Mengen bzw. Grenzen zu beschreiben und sie durch überprüfbare Akzeptanzkriterien abzusichern. Außerdem lohnt es sich die Anforderungen aus der Sicht der Umsetzenden gegenzulesen, um Interpretationsspielräume früh zu erkennen.
