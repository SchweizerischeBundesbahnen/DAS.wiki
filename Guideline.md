## Prozess
Bis auf den Status "Rejected", welcher jederzeit gesetzt werden kann, handelt es sich in der Liste um einen Ablauf. Dies bedeutet, die Status werden in der Reihenfolge von oben nach unten durchlaufen.

| Status  | Bedeutung | Wer bearbeitet diesen Status? |
| ------------- | ------------- | ------------- |
| Backlog  | Story wurde noch nicht bearbeitet  | BA, PO, UX, Dev  |
| Entwicklungsteam Review  | Story ist ausgearbeitet und im Review beim Team (nicht für Enabler relevant)  | Entwicklungsteam  |
| Projekt Review  | Story ist durch das Entwicklungsteam gereviewed und im Review bei der Fachgruppe oder bei der technischen Projektgruppe  | Fachgruppe oder technische Projektgruppe (nicht für Enabler relevant)  |
| Ready  | Story hat alle Reivews erfolgreich durchlaufen  | BA, PO, UX, Dev  |
| In progress  | Story ist in Umsetzung  | BA, PO, UX, Dev  |
| Dev review  | Story ist umgestzt und in Review bei einem Dev (nicht auf PO-, BA- oder UX-Stories anwendbar)  | Dev  |
| Testing Team  | Story ist umgesetzt und wird durch PO getestet (nicht für Enabler relevant)  | PO, BA  |
| Testing Fach  | Story ist durch PO getestet und wird durch Fachgruppe oder ausgesuchte Testpersonen getestet (nicht für Enabler relevant) | Fachgruppe oder Testpersonen  |
| Done  | Story wurde erfolgreich getestet  | -  |
| Rejected  | Story wird nicht weiter verfolgt  | -  |

<br><br>

Der Status kann auf zwei Arten geändert werden. Direkt in der Story:

![image](https://github.com/SchweizerischeBundesbahnen/DAS/assets/159418487/8f9ccf5f-4529-462a-983b-a27c1f005b36)
<br><br>

Oder über das Verschieben in der [Status Übersicht](https://github.com/orgs/SchweizerischeBundesbahnen/projects/10/views/2):

![image](https://github.com/SchweizerischeBundesbahnen/DAS/assets/159418487/be6ebb10-e7e1-48d8-abab-b87e6f99fd8f)
<br><br>

## Story erstellen
Eine Story kann überall erstellt werden, wo Stories aufgelistet sind, indem am Ende einer Liste auf + geklickt wird. Zum Beispiel hier:

![image](https://github.com/SchweizerischeBundesbahnen/DAS/assets/159418487/d4b20ade-005c-4b07-8144-e664411ed03e)
<br><br>

Alternativ kann in der [Hauptseite von Issues](https://github.com/SchweizerischeBundesbahnen/DAS/issues) oben rechts auf "New issue" geklickt werden:

![image](https://github.com/SchweizerischeBundesbahnen/DAS/assets/159418487/7bd0b47b-e459-40c1-b81b-b91749ec1753)
<br><br>

### Story zu Use Case erstellen
Um eine Story zu erstellen, welche auf die direkt auf Erreichung eines Use Cases fokussiert, soll der Typ "Business Story" gewählt werden:

![image](https://github.com/SchweizerischeBundesbahnen/DAS/assets/159418487/e5f6cba7-0411-4251-aaa0-945e6c111114)
<br><br>

Bei einer Business Story müssen zwingend folgende Angaben gemacht werden (im Status Backlog so vollständig wie möglich, ab dem Review vollständig):
| Angabe  | Bedeutung |
| ------------- | ------------- |
| Titel  | Kurzzusammenfassung der Story  |
| Beschreibung - Ausgangslage  | Ausfüllen der Satzschablone (Als <Rolle> möchte ich <Funktion>, damit <Nutzen>) und allfällige weitere generell Informationen zur Anforderung  |
| Beschreibung - Weiterführende Links  | Link zu weiteren Beschreibungen, Beispielen, UX-Konzepte, etc.  |
| Beschreibung - Out of Scope  | Definition von was nicht in der Anforderung abgedeckt ist, falls die Trennung aufgrund der Beschreibung nicht klar genug ist  |
| Beschreibung - Akzeptanzkriterien  | Auflistung der umzusetzenden Punkte dieser Anforderung  |
| Beschreibung - Testfälle  | Konkret ausführbare Testfälle, die nach der Umsetzung geprüft werden müssen  |
| Projekt  | Hier muss immer "Driver Advisory System" ausgewählt werden  |
| Release  | Abtrennung, in welchem Release eine Anforderung angegangen wird  |
| Priorität  | Reihenfolge, in der die Anforderungen angegangen werden  |
| Use Case  | Zuteilung zu einem Use Case  |
| Estimate oder Size  | Abtrennung, in welchem Release eine Anforderung angegangen wird  |
| PI  | Planerische Einteilung, wann die Anforderung umgesetzt werden soll  |

<br><br>

Im ersten Schritt werden der Titel, die Beschreibung, das Projekt und der Release angegeben und mit "Submit new issue" erstellt:
![image](https://github.com/SchweizerischeBundesbahnen/DAS/assets/159418487/b08a6994-bc5d-4631-935f-28ce9517e6c2)
<br><br>

Nach der Erstellung werden auf der rechten die Priorität und der Use Case eingefügt:

![image](https://github.com/SchweizerischeBundesbahnen/DAS/assets/159418487/e75bf780-7bb0-498d-8d64-9465def2446b)
<br><br>

Die Informationen zur Schätzung sowie dem PI für die Umsetzung werden im weiteren Verlauf ausgefüllt.
<br>

### Enabler Story erstellen
Um eine Story zu erstellen, welche nicht direkt zu einem Use Case gehört (z.B. Aufbau Architektur, Voranalysen, Umsetzung Nichtfunktionale Anforderungen), soll der Typ "Enabler Story" gewählt werden:

![image](https://github.com/SchweizerischeBundesbahnen/DAS/assets/159418487/e5f6cba7-0411-4251-aaa0-945e6c111114)
<br><br>

Die Story Erstellung ist analog bei Business Stories, aber auf die Angaben zum Use Case und den Testfällen wird verzichtet. Zusätzlich muss jedoch das Label "enabler" gesetzt sein.
<br>

## Anforderung reviewen
Beim Review soll die Korrektheit, Vollständigkeit und soweit möglich Machbarkeit geprüft werden.
Stories, welche im Review der Fachgruppe sind, werden in [dieser Übersicht](https://github.com/orgs/SchweizerischeBundesbahnen/projects/10/views/5) aufgelistet: 

![image](https://github.com/SchweizerischeBundesbahnen/DAS/assets/159418487/0970a63b-dcf6-47d0-a245-5393431793c5)
<br><br>

Rückmeldungen im Review sollen über einen Kommentar erfasst werden:

![image](https://github.com/SchweizerischeBundesbahnen/DAS/assets/159418487/45ff80de-a975-438c-9028-742c0dcd98cc)
<br><br>


## Aufforderung für Input
Teilweise gibt es Fragen oder Rückfragen zu einer Anforderung. Personen können in diesem Fall mit @ addressiert werden und erhalten entsprechend eine Email:

![image](https://github.com/SchweizerischeBundesbahnen/DAS/assets/159418487/f21d3341-f844-4334-82b9-032ff11bc96c)
<br><br>

Die Antwort zu den Fragen kann auch innerhalb von Kommentaren oder in anderer Form gegeben werden.
<br>

## Profil vervollständigen
Das Profil kann über den Kreis oben rechts geöffnet werden:

![image](https://github.com/SchweizerischeBundesbahnen/DAS/assets/159418487/f1b9a6e6-a416-4ecd-bd7b-059996874c41)
<br><br>

Danach "Your profile" auswählen:

![image](https://github.com/SchweizerischeBundesbahnen/DAS/assets/159418487/0f5abb33-3484-4e52-8b36-fe4d6a437160)
<br><br>

Und für die Bearbeitung des Namens "Edit profile" und für die Bearbeitung des Bilds das Profilbild anklicken:

![image](https://github.com/SchweizerischeBundesbahnen/DAS/assets/159418487/328e921e-5f71-4bdd-931e-5963acc542c7)
<br><br>

Um eine bessere Übersichtlichkeit zu wahren, soll der Name eingetragen und bei Bedarf das Bild aktualisiert werden:

![image](https://github.com/SchweizerischeBundesbahnen/DAS/assets/159418487/84cd0fbe-e4d2-484e-98be-c3fd06af6562)
<br><br>

