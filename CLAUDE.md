# Mind Grind – Projektstand (Übergabe)

Stand: 27.11.2026

## Was ist Mind Grind?
Digitales Training für Schüler/innen aller Jahrgangsstufen, die Hauptzielgruppe ist zunächst NRW. Es trainiert Anstrengungsbereitschaft und lernförderliche Attribution, also wie man sich Erfolge und Misserfolge erklärt. Grundlage ist das Konzept „Konzept_Attributionstraining_Claude_Code.docx“. Mind Grind hat nichts mit der Husky-Lernakademie zu tun.

- **Name:** Mind Grind. „Grind“ heißt dranbleiben und sich durchbeißen, „Mind“ ist der Kopf. Der Reim ist gewollt.
- **Untertitel:** „anstrengend ist okay“
- **Abgelehnte Namen:** GRIPS (gibt es schon bei BR-alpha), Brain Gains, Anlauf, Mumm, Hard Mode, Unbequem und andere
- **Ton:** cool, nicht kindlich, Gym- und Gaming-Vibe. Wachstum und Anstrengung gehören zusammen. Raus aus der Komfortzone.

## Bausteine (Reihenfolge in der App)
0. **Start:** nur „Wie läuft's mit dem Lernen? Ganz schön anstrengend?“, ein kurzer Satz und der Knopf „Los geht's“. Es soll dort nicht viel erklärt werden.
1. **Fragebogen:** 10 Platzhalter-Aussagen, je mit vier Antwortstufen von „stimmt gar nicht“ bis „stimmt genau“. Sie erfassen Anstrengung und Ursachen. Die Aussagen sind selbst formuliert, nicht aus dem ASFAQ übernommen.
2. **Ergebnis:** zwei getrennte Werte von 0 bis 100, mit wertschätzenden Texten und ohne Etikett.
3. **Wissen:** 4 Karten zu Gehirn, Anstrengung, Energie und langfristigem Lernen, jeweils mit Platzhalter für ein Erklärvideo und einer Quizfrage.
4. **Ursachen:** drei Fragen zum Einordnen (wo liegt die Ursache, kann sie sich ändern, kann ich sie beeinflussen), dazu das Fallbeispiel „Mathearbeit lief schlecht“.
5. **Verantwortung:** von der Nutzerin ausdrücklich gewünscht. Schuld schaut zurück („Wer hat's verbockt?“), Verantwortung schaut nach vorn („Was mache ich jetzt?“). Dazu die Übung „Meins oder nicht meins?“ und der Satz „Ich übernehme Verantwortung für …“.
6. **Workout:** Übungen, die nach den eigenen Werten ausgewählt werden. Die App zeigt, warum sie diese Übungen vorschlägt, und man kann selbst andere wählen.
7. **Ziel:** ein Zwei-Wochen-Ziel aus 3 Vorschlägen oder ein eigenes, mit 14-Tage-Leiste, Check-in nach der Stunde und Abschluss-Reflexion.
8. **Verlauf:** Werte je Quartal. Die Klassenarbeits-Reflexionen stehen getrennt von den allgemeinen Werten. Am Ende lassen sich die Ergebnisse als Dokument mitnehmen: „Als PDF speichern oder drucken“ (Druckdialog mit eigener Druckansicht) oder „Als Datei herunterladen“ (HTML-Datei). Enthalten sind Werte, Wissens-Checks, Einstieg, nächster Schritt, Verantwortungs-Satz, Szenen-Wert (Vorschlag), Workouts, Ziel und Check-ins.

Dazu kommt die **Lehrkraftansicht**: Klassenübersicht, Auswahl nach Erhebungszeitpunkt, Verlauf je Person und ein pseudonymisierter CSV-Export.

**Fehlerkultur (Dezember 2026):** Der Artikel „Der andere ist schuld“ (Sophia Sichtermann, Soester Anzeiger / Frankfurter Rundschau) ist dreifach eingebaut: als Einstieg in „Ursachen“ (kurzes Zitat von Christoph Seckler mit Quelle und Frage „Kennst du das auch von dir?“), als Übung „Bei wem liegt's?“ unter „Verantwortung“ (fünf selbst formulierte Szenen: Ursache bei der Person, bei anderen oder Zufall, danach „Was kann die Person jetzt tun?“) und als aufklappbarer Hintergrund in der Lehrkraftansicht. Kein Artikeltext übernommen, nur ein kurzes Zitat mit Quellenangabe.

**Offen:** Soll Verantwortung auch ein eigener Wert im Fragebogen, im Ergebnis und in der Lehrkraftansicht werden? Vorschlag: Aus der Übung „Bei wem liegt's?“ wird ein Wert von 0 bis 100 berechnet (Anteil der Antworten, die nach vorn schauen). Er wird bisher nur unter der Übung angezeigt und nirgends gespeichert oder ausgewertet.

## Gestaltung (Entscheidungen der Nutzerin)
- **Gesamteindruck:** ruhig, nicht bunt. Die App soll nicht unruhig wirken.
- **Startseite:** eine einzige farbige Fläche mit großer Serifen-Überschrift. Das gefällt der Nutzerin („Erste Seite ist prima“).
- **Übrige Seiten:** immer heller Hintergrund, auch wenn das Gerät auf dunklen Modus gestellt ist. Jeder Baustein hat seine eigene zarte Hintergrundfarbe.
- **Schrift:** DM Serif Display für Überschriften, DM Sans für Text.
- **Farbschemata:** Drei stehen zur Auswahl, die Entscheidung ist noch offen. In der App gibt es dafür einen Umschalter.
  - **A: Pink #FF99DC, Navy #0D0D55, Neon #D9F103, Lila #D2C7FF.** Neon nur auf Navy. Ein „zu buntes“ Vierfelder-Layout wurde abgelehnt.
  - **C: Weiß mit Ingwer #EFEBD8, Gelb mit Heu #E0D2AA, Blau mit Seifenblasen #9BA5CA**
  - **D: Steingrau #E8E5E3, Hellblau #B6C9E6, Mauve #C8B6CB, Cognac #C07438**
  - **Abgelehnt:** Crab, Sand Dollar, Vista Blue, Butterscotch und Deep Ocean („zu bunt“)

## Regeln
- Nur erfundene Daten. Keine echten Schülerdaten in Prototypen oder in KI-Diensten, die nicht freigegeben sind.
- Fragebogen, Auswertung und Texte sind Platzhalter, bis sie wissenschaftlich geprüft sind. Nutzungsrechte und Gültigkeit des ASFAQ sind ungeklärt.
- Vor echtem Einsatz müssen Datenschutz und Schulrecht in NRW geklärt sein. Erst dann kommen Hosting, Supabase oder Ähnliches dazu.
- Fragen, Auswertung und Texte gehören später in eigene, versionierte Dateien, nicht fest in den Code.

## Dateien
- `index.html`: der klickbare Prototyp in einer einzigen Datei, ohne Server. Er speichert nur im Browser.

## Nächste Schritte (laut Konzept)
1. Klickbarer Prototyp: erledigt, Feinschliff läuft
2. Wissenschaftlich geprüfter Fragebogen und Auswertung
3. Rückmeldung an die Schüler/innen und interaktive Wissensmodule
4. Personalisierte Übungen, Ziele und Check-ins
5. Lehrkräfte-Dashboard und Vergleich der Quartale
6. Datenschutzfreigabe, Test mit kleinen Gruppen und fachliche Prüfung
