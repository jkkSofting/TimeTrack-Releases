<!--
  Diese Datei wird nicht von Hand gepflegt: Im Quell-Repo erzeugt Scripts\Update-ReleasesReadme.ps1 sie aus
  ReleasesRepo\README.template.md und traegt Version und Changelog aus Helpers\Changelog.cs ein.
  Aenderungen direkt hier gehen beim naechsten Lauf verloren.
-->

# TimeTrack

**Zeiterfassung für Windows.** Projekte anlegen, Stunden buchen, auswerten – und mit einem Klick zwischen Projekten wechseln. TimeTrack läuft unauffällig im Infobereich der Taskleiste.

Aktuelle Version: **2026.51.1** &nbsp;·&nbsp; [**Zum Download**](https://github.com/jkkSofting/TimeTrack-Releases/releases/latest)

Dieses Repository enthält die fertigen Installer (unter [Releases](https://github.com/jkkSofting/TimeTrack-Releases/releases)), die Anleitung und die Versionshistorie von TimeTrack.

**Inhalt:** [Installation](#installation) · [Updates](#updates) · [Erste Schritte](#erste-schritte) · [Funktionen](#funktionen) · [Deine Daten](#deine-daten) · [Deinstallation](#deinstallation) · [Fragen und Probleme](#fragen-und-probleme) · [Changelog](#changelog)

## Installation

**Voraussetzungen:** Windows 10 (ab Version 1903) oder Windows 11. Das benötigte .NET Framework 4.8 ist dort bereits enthalten.

1. Öffne die [neueste Version](https://github.com/jkkSofting/TimeTrack-Releases/releases/latest) und lade unter **Assets** die Datei `TimeTracker-<Version>.exe` herunter.
2. Starte die heruntergeladene Datei. Windows fragt einmal nach der Administratorfreigabe (UAC), weil TimeTrack nach `Programme` installiert wird.
   Der Installer ist nicht digital signiert, deshalb zeigt Windows SmartScreen unter Umständen „Der Computer wurde durch Windows geschützt“. Wähle dann **Weitere Informationen → Trotzdem ausführen**.
3. Folge dem Installationsassistenten. Optional kannst du ein Desktop-Symbol anlegen lassen und festlegen, dass TimeTrack mit Windows startet.
4. Am Ende startet TimeTrack. Beim ersten Start legt es seine Datenbank selbst an.

## Updates

TimeTrack aktualisiert sich selbst – du musst nichts von Hand herunterladen.

- Die App sucht kurz nach dem Start und danach alle 10 Minuten nach einer neueren Version. Gibt es eine, erscheint ein Hinweis am Tray-Symbol.
- **Einstellungen → Updates → Installieren** lädt die neue Version herunter und spielt sie im Hintergrund ein. TimeTrack beendet sich dafür kurz und startet danach von selbst wieder. Windows fragt dabei einmal nach der Administratorfreigabe.
- „Nach Updates suchen“ prüft sofort, ohne auf die nächste Runde zu warten. Die automatische Suche lässt sich in den Einstellungen abschalten.
- Einstellungen und Buchungen bleiben bei einem Update erhalten.
- Du kannst auch jederzeit den neuesten Installer von Hand herunterladen und über die vorhandene Installation spielen.

Die Updates kommen aus den [Releases](https://github.com/jkkSofting/TimeTrack-Releases/releases) dieses Repositories. Ältere Versionen (bis 2026.45.0) haben früher in einem anderen Repository gesucht und wechseln mit dem nächsten Update von selbst hierher – dafür ist nichts zu tun.

## Erste Schritte

1. Lege unter **Projekte** deine Projekte an – mit Kunde und Kostenträger, und als „extern“ markiert, wenn der Kunde die Zeit bezahlt.
2. Öffne in der Seitenleiste **Quick Switch** und wähle ein Projekt: Die Buchung startet sofort. Mit Pause, Stop und Start wechselst du zwischen Projekten.
3. Jede Buchung landet automatisch in der **Stundenbuchung**, wo du sie korrigieren oder nachtragen kannst.
4. Für den Alltag praktisch: Das kleine **Quick-Switch-Fenster** kann immer sichtbar bleiben.

Eine ausführlichere Erklärung aller Bereiche findest du in TimeTrack selbst unter **Hilfe & Neuigkeiten**.

## Funktionen

| Bereich | Wofür |
| --- | --- |
| **Dashboard** | Heute gebuchte Zeit, Durchschnitt der letzten Werktage, Top-Projekt und eine Aktivitäts-Heatmap der letzten 12 Monate. |
| **Quick Switch** | Kleines Fenster zum Starten, Pausieren und Stoppen von Projekten – bis zu 4 gleichzeitig, auf Wunsch immer sichtbar. Jeder beendete Abschnitt wird sofort als Buchung gespeichert. Bekommt einen roten Rahmen, solange du in Teams deinen Bildschirm teilst. |
| **Stundenbuchung** | Alle Buchungen eines Tages als Zeitstrahl ansehen, nachtragen und korrigieren. Zeigt Pausen (auch die gesetzliche Pause) und die real gearbeitete Zeit. |
| **Fragmentierung** | Wie zersplittert war dein Tag, deine Woche oder dein Monat? |
| **SAP-Verrechnung** | Was am Monatsende wirklich im SAP gebucht werden muss: Externe Zeit deckt parallele interne Zeit ab. |
| **Projektcontrolling** | SAP-Plan- und Ist-Kosten aus einer Excel-Datei zu deinen Kostenträgern ansehen (nur lesend), mit Kostenverlauf nach SAP-Stand. Mit dem Stundensatz, den du je Projekt einträgst, lassen sich die Beträge auch als rechnerische Stunden anzeigen. Daneben der lokale Stundenverlauf aus deinen Buchungen – getrennt von den Geldbeträgen. |
| **Projekte** | Projekte anlegen, bearbeiten und auswerten; festlegen, welche im Quick Switch wählbar sind. |
| **Einstellungen** | Design (hell/dunkel, mehrere Motive, saisonale Designs), Programmstart, Automatisierung, Updates und Datensicherung. |
| **Tray-Symbol** | TimeTrack läuft im Infobereich weiter und meldet sich, wenn eine Buchung automatisch beendet wurde, länger kein Projekt läuft oder ein Update bereitsteht. |
| **Der Pinguin** | Das Maskottchen von TimeTrack. Klick ihn rechtzeitig an, dann wirft er dir einen Fisch zu. |

## Deine Daten

- Die Buchungen liegen lokal in einer Datenbank: `C:\ProgramData\Kaltenmark-Engineering\TimeTracker\timetracker.db`. TimeTrack schickt keine Daten ins Netz; Verbindung zum Internet braucht nur die Suche nach Updates.
- **Datensicherung:** Unter **Einstellungen → Datensicherung** erstellst du Sicherungen und spielst eine vorhandene wieder ein. Sie liegen im Ordner `Backups` neben der Datenbank (`*.timetrack-backup`). Fehlt beim Start die Datenbank, bietet TimeTrack an, die neueste Sicherung zu laden.
- Das **Projektcontrolling** speichert importierte SAP-Kosten ebenfalls in dieser Datenbank (und damit in Sicherungen). Die Excel-Datei wird nur gelesen, nicht verändert oder behalten, und es werden nur Zeilen zu deinen eigenen Kostenträgern übernommen.
- Updates und Deinstallation löschen die Datenbank nicht.

## Deinstallation

**Windows-Einstellungen → Apps → Installierte Apps → TimeTracker → Deinstallieren.** Deine Daten bleiben dabei bewusst erhalten. Wenn du sie nicht mehr brauchst, kannst du den Ordner `C:\ProgramData\Kaltenmark-Engineering\TimeTracker` anschließend selbst löschen.

## Fragen und Probleme

- **Windows blockiert den Installer** → siehe Hinweis zu SmartScreen unter [Installation](#installation).
- **Das Update lässt sich nicht installieren** → lade den neuesten Installer von Hand herunter und starte ihn; er aktualisiert die vorhandene Installation.
- **Die Datenbank ist weg** → starte TimeTrack neu und lade die angebotene Sicherung, oder spiele eine Sicherung unter Einstellungen → Datensicherung ein.
- Weitere Fragen: [Kontakt und Support](https://sites.google.com/view/janick-kaltenmark/startseite).

## Changelog

Die Einträge entsprechen der Seite **Hilfe & Neuigkeiten** in der App. Die neueste Version steht oben.

### 2026.51.1

*17. Dezember 2026*

- **Verbessert:** Rundung auf die Tagessumme: Gerundet wird jetzt erst am Ende des Tages. Die SAP-Verrechnung rechnet den Tag mit deinen echten Zeiten, zählt je Kostenträger alles zusammen, was an diesem Tag zu buchen ist (samt übertragener Zeit), und rundet diese Summe auf. Aufgerundete externe Zeit deckt weiterhin die interne Zeit ab, die parallel lief (15 Minuten intern und parallel 12 Minuten extern: 15 Minuten extern, intern nichts). Sie erzeugt aber keinen Überschuss mehr.
- **Verbessert:** Passen nicht mehr alle Aufrundungen in die 10 Stunden (oder deine Wochenstunden), behält jeder Kostenträger seine vollen Einheiten, und aufgerundet wird zuerst der mit der meisten Zeit. Der Rest der anderen wandert auf den nächsten Tag mit Buchungen und wird dort vor dem Runden dazugezählt (Hinweis „passt nicht mehr: nächster Tag“). Bereits abgehakte SAP-Zeilen, deren Zeit sich dadurch ändert, erscheinen wieder als offen.
- **Behoben:** Die Aufrundung einer Buchung überlappte die nächste und wurde dann wie parallele Arbeit behandelt: Die Zeile des Kostenträgers blieb krumm (zum Beispiel 9:20 h statt 9:30 h). Übertragene Zeit brachte wegen der minutengenauen 10-Stunden-Grenze ebenfalls krumme Werte.

### 2026.51.0 - Höchste Arbeitsstunden pro Woche, Rundung auf die Tagessumme

*14. Dezember 2026*

- **Neu:** Unter „Einstellungen“ → „Arbeitszeit & Kalender“ legst du fest, wie viele Stunden du höchstens pro Woche arbeiten darfst. Ab Werk sind es 48.
- **Neu:** Kommt eine Woche (Montag bis Sonntag, ohne Pausen) über diese Stunden, schneidet die SAP-Verrechnung den Rest am Freitag bzw. am letzten Arbeitstag ab und rechnet ihn auf den nächsten Tag mit Buchungen. Dort gelten die gewohnten Regeln: hinter deinen eigenen Buchungen, mit Tagesgrenze von 10 Stunden und ergänzter Pause. Auch aufgerundete Zeit und abgebauter Überschuss zählen mit. Die Tageskarten nennen die Wochenstunden als Grund; deine Buchungen bleiben unverändert.
- **Neu:** Unter „Einstellungen“ → „Arbeitszeit & Kalender“ → „Rundung anwenden auf“ wählst du, ob die Rundung der Projekte auf die Tagessumme je Kostenträger oder auf jede einzelne Buchung wirkt. Das gilt für SAP-Verrechnung, Stundenbuchung, die Spalte „Stunden“ (Gerundet) unter „Projekte“ und den Tätigkeitsnachweis.
- **Verbessert:** Standard ist jetzt die Tagessumme: Die Buchungen aller Projekte eines Kostenträgers werden je Tag (intern und extern getrennt) zusammengezählt und einmal aufgerundet (bei 15 Minuten: 2 + 17 Minuten → 30 statt 15 + 30). Projekte ohne Kostenträger werden einzeln gerundet. Das gilt auch für frühere Monate; bereits abgehakte SAP-Zeilen, deren Zeit sich dadurch ändert, erscheinen wieder als offen. Für das bisherige Verhalten wähle „jede einzelne Buchung“.

### 2026.50.2 - Überschuss wird beim Verursacher gebucht, Buchungstexte je Kostenträger

*9. Dezember 2026*

- **Verbessert:** Buchungstexte kopieren: Der Link „Buchungstexte kopieren“ steht jetzt bei jedem Kostenträger im Kasten „Im SAP buchen“ und kopiert nur dessen Buchungstexte (statt aller Buchungen des Tages), eine Zeile je Buchung. Von früheren Tagen übernommene Buchungen sind dabei, ebenso Überschuss, der an einem späteren Tag gebucht wird. Ein Rechtsklick kopiert die Zeilen mit Uhrzeit und Projekt. Der Link unter dem Datum der Tageskarte entfällt.
- **Behoben:** Überschuss auf einem vollen Tag wurde noch an diesem Tag gebucht: Arbeitest du 10 Stunden und läuft dabei ein zweites externes Projekt parallel (zum Beispiel 15 Minuten mit Aufrundung), standen im SAP mehr Stunden als du anwesend warst. Jetzt trägt das Projekt mit den meisten Tagesstunden die reale Zeit, die Zeit des anderen ist Überschuss und steht an diesem Tag nicht in den Zeilen. Sie wird am nächsten Tag mit Buchungen gebucht, beim Projekt, das sie verursacht hat (Hinweis „Überschuss von früher“), und verrechnet sich dort zuerst mit freier interner Zeit. Die Zeile des vollen Tages zeigt „Überschuss: wird später gebucht“.

### 2026.50.1 - Übertrag und Überschuss nur auf Tage mit Buchungen, Buchungstexte kopieren

*9. Dezember 2026*

- **Neu:** Neu in der SAP-Verrechnung: Unter dem Datum jeder Tageskarte kopiert „Texte kopieren“ die Buchungstexte aller Buchungen des Tages in die Zwischenablage, eine Zeile je Buchung. Buchungen, die von früheren Tagen auf den Tag übernommen wurden (über 10 Stunden, Wochenende, Feiertag, Urlaub), sind dabei und stehen zuerst. Ein Rechtsklick kopiert die Zeilen mit Uhrzeit und Projekt, bei Buchungen früherer Tage mit Datum. Buchungen ohne Text fehlen; hat kein Eintrag des Tages einen Text, erscheint die Schaltfläche nicht.
- **Behoben:** Übertragene Zeit (Zeit über 10 Stunden am Tag sowie Buchungen von Wochenende, Feiertag und Urlaub) kommt nur noch auf Tage, an denen du selbst Buchungen hast. Zuvor entstanden Tage ohne eigene Buchungen, die nur aus übertragener Zeit bestanden. Jetzt wartet die Zeit auf den nächsten Arbeitstag mit Buchungen; gibt es noch keinen, bleibt sie offen, bis du wieder gearbeitet hast.
- **Behoben:** Hast du an einem Tag schon 10 Stunden gearbeitet, passt kein Wochenendübertrag und kein Überschuss mehr hinein: Beides wandert einen Tag weiter. Der Überschuss bleibt dabei nicht mehr bis zum Monatsende im Speicher liegen, sondern verlängert den nächsten Tag mit Buchungen, nachdem er zuerst mit freier interner Zeit verrechnet wurde. Ist auch dieser Tag voll, geht er noch einen Tag weiter.
- **Behoben:** Auf einem Tag mit genau 10 Stunden Arbeit, dessen Übertrag komplett weiterwandert, steht die ergänzte Pause (45 Minuten) jetzt hinter dem Tagesende; das Ende im SAP war zuvor um die Pause zu früh.
- **Verbessert:** Die Tageskarten nennen den von früheren Tagen weitergetragenen Überschuss in einer Erklärzeile, Kennzahlen, Statustext, Hilfe und Hinweise sprechen vom „nächsten Arbeitstag mit Buchungen“.

### 2026.50.0 - Überschuss am selben Tag abbauen, Wochenende auf Arbeitstage übertragen

*9. Dezember 2026*

- **Neu:** Überschuss entsteht, wenn mehrere externe Projekte parallel laufen. Was davon am selben Tag nicht mit freier interner Zeit verrechnet wird, baut die SAP-Verrechnung jetzt noch am selben Tag ab: Der Tag wird im SAP um diese Zeit verlängert, genau wie bei der Aufrundung. So passt im SAP alles in den Tag, und der Überschuss wird nicht zu Überstunden.
- **Neu:** Das geschieht nur, solange der Tag danach höchstens 10 Stunden Arbeit hat. Fehlt durch die Verlängerung die gesetzliche Pause (über 6 Stunden 30 Minuten: 30 Minuten, über 9 Stunden 45 Minuten: 45 Minuten), wird sie ergänzt. Was nicht mehr hineinpasst, bleibt im Überschuss-Speicher und wird wie bisher mit späterer freier interner Zeit verrechnet; was am Monatsende übrig bleibt, sind Überstunden.
- **Neu:** Abgebaut wird nur der Überschuss des jeweiligen Tages. Überschuss aus früheren Tagen wirkt weiter nur auf spätere freie interne Zeit.
- **Neu:** Buchungen am Samstag und Sonntag sowie an Feiertagen und Urlaubstagen werden nicht mehr an diesen Tagen verrechnet. Ihre Zeit wird wie übertragene Zeit auf den nächsten möglichen Arbeitstag gerechnet, hinter seine eigenen Buchungen, und beeinflusst dort Beginn, Ende und Pause des Tages. Reicht der Tag wegen der 10-Stunden-Grenze nicht, wandert der Rest auf den nächsten Arbeitstag. Solche Tage haben deshalb keine Tageskarte mehr. Fällt der Tag ans Monatsende, erscheint seine Zeit im folgenden Monat.
- **Neu:** Neue Kennzahl „Überschuss abgebaut“. Die Zeitleiste der Tageskarten zeigt die Verlängerung in der Überschussfarbe, eine Erklärzeile und der Hinweis „↷“ nennen sie, und die Legende erklärt sie. Übertragene Zeit nennt jetzt den Grund: Wochenende oder mehr als 10 Stunden. In der Stundenbuchung steht der abgebaute Überschuss im Tooltip der gestrichelten SAP-Zeit.
- **Verbessert:** Die Kennzahl „Arbeitszeit im SAP“ und der Statustext berücksichtigen den abgebauten Überschuss; „Überschuss offen“ bzw. „Überstunden“ zeigt nur noch den Rest, der sich nicht mehr in einen Tag einbauen ließ.

### 2026.49.1 - Rundung verlängert den Tag statt ihn zu überbuchen

*30. November 2026*

- **Neu:** Im SAP wird nie mehr gebucht, als du anwesend warst. Muss aufgerundete Zeit gebucht werden und passt sie nicht in deine Arbeitszeit, verlängert sie den Tag. Fehlt dadurch die gesetzliche Pause, wird sie bei Bedarf ergänzt. Ein Tag wird dabei höchstens 10 Stunden lang, alles darüber wandert wie bisher auf den nächsten Arbeitstag.
- **Neu:** Aufrundung, die durch externe Zeit oder den Überschuss-Speicher gedeckt ist, ändert nichts: Sie muss nicht gebucht werden und verlängert den Tag deshalb nicht.
- **Neu:** Die Tageskarten zeigen zuerst deine tatsächlich gebuchte Zeit („Gebucht“). Ist der Tag im SAP anders, steht darunter hervorgehoben die neue Zeit „Im SAP“ mit Ende und Dauer. Tage, an denen nur übernommene Zeit liegt, sagen „keine eigenen Buchungen“.
- **Neu:** Neue Kennzahlen in der SAP-Verrechnung: „Arbeitszeit im SAP“ und „Tag verlängert“. Die Kennzahl „Arbeitszeit“ zeigt jetzt die tatsächlich gebuchte Zeit.
- **Neu:** In der Stundenbuchung hängt am Ende des Tages gestrichelt die Zeit, die der Tag im SAP länger ist als gebucht: durch Aufrundung, ergänzte Pause oder von früheren Tagen übernommene Zeit. Der Tooltip schlüsselt auf, woher sie kommt. So siehst du auf einen Blick, wie sich deine Zeiten verändern.
- **Verbessert:** Die Zeitleisten der Tageskarten reichen jetzt bis zum neuen Ende im SAP, und die Erklärzeilen nennen die Verlängerung ausdrücklich.
- **Neu:** Die Übersicht über den Tageskarten (Kennzahlen, Legende und Monatssumme je Kostenträger) lässt sich mit dem Knopf „Übersicht ausblenden“ in der Kopfzeile der SAP-Verrechnung ausblenden und wieder einblenden. Die Wahl wird gemerkt.
- **Neu:** Eingetragene Stunden abhaken: In „Im SAP buchen“ jeder Tageskarte hat jeder Kostenträger ein Häkchen „Im SAP schon eingetragen“. Sind alle Zeilen eines Tages abgehakt, steht dort „✓ eingetragen“. Die neue Kennzahl „Schon eingetragen“ zeigt, wie viele der zu buchenden Stunden des Monats schon im SAP stehen. Die Häkchen werden in der Datenbank gespeichert und sind Teil der Sicherung. Ändert sich die zu buchende Zeit einer Zeile nach dem Abhaken (neue Buchung, andere Rundung), gilt sie wieder als offen.

### 2026.49.0 - Tagesgrenze in der SAP-Verrechnung

*30. November 2026*

- **Neu:** Die SAP-Verrechnung kennt jetzt die Tagesgrenze von 10 Stunden: Arbeitest du an einem Tag länger (parallele Buchungen zählen einmal), wird die Zeit danach auf den nächsten Arbeitstag gerechnet, nie auf Samstag, Sonntag, einen Feiertag oder einen Urlaubstag, und dort hinter deine eigenen Buchungen gesetzt. Reicht auch dieser Tag nicht, geht der Rest weiter. Das gilt auch über den Monatswechsel hinweg.
- **Neu:** Übertragene Stunden sind sichtbar: Die Tageskarte zeigt „↷ +1:00 h übertragen“ oder „↷ −1:00 h übertragen“, Erklärzeilen nennen die beteiligten Tage, übernommene Abschnitte erklären sich im Tooltip, und eine Kennzahl „Übertragen“ summiert den Monat.
- **Neu:** Beginn und Ende der betroffenen Tage werden angepasst, samt Pause: Wurde die gesetzliche Pause (über 6 Stunden 30 Minuten, über 9 Stunden 45 Minuten) nicht oder nicht ganz gemacht, ergänzt die SAP-Verrechnung sie und verschiebt das Ende entsprechend. Die ergänzte Pause erscheint grau in der Zeitleiste.
- **Neu:** Neue Karte „Feiertage & Urlaub“ in den Einstellungen: Du wählst dein Bundesland (die gesetzlichen Feiertage kommen dann automatisch, etwa Fronleichnam in Bayern oder der Buß- und Bettag in Sachsen) und trägst Urlaub mit erstem und letztem Tag ein. Beides wird sofort gespeichert. Auf diese Tage wird in der SAP-Verrechnung nichts übertragen; eigene Buchungen an solchen Tagen werden normal verrechnet.
- **Verbessert:** Buchungen, Auswertungen und Exporte bleiben unverändert; nur die SAP-Verrechnung rechnet mit der Tagesgrenze.

### 2026.48.1.1 - Korrektur der Filterleiste und Hotfix-Versionen

*27. November 2026*

- **Behoben:** In der Filterleiste der Seite „Projekte“ zeigten „Rundung“ und „Sortieren nach“ im geschlossenen Zustand den Typnamen des Eintrags statt der gewählten Option. Jetzt steht dort wieder der tatsächliche Wert.
- **Verbessert:** Versionsnummern mit vierter Stelle, etwa 2026.48.1.1, werden unterstützt: Die Update-Prüfung erkennt sie als neuer als 2026.48.1, und „Hilfe & Neuigkeiten“ führt sie als eigene Version. So lassen sich Hotfixes veröffentlichen, ohne die Versionsnummer weiterzuzählen.

### 2026.48.1 - Papierkorb und aufgeräumte Projekte

*27. November 2026*

- **Neu:** Inaktive Projekte sind auf der Seite „Projekte“ jetzt standardmäßig ausgeblendet. Der Schalter „Inaktive anzeigen“ in der Kopfzeile blendet sie wieder ein; sie erscheinen dann ausgegraut, und ein Hinweis zählt die ausgeblendeten Projekte. Die Spalte „Quick Switch“ heißt jetzt „Aktiv“: Ein Projekt ist aktiv und im Quick Switch wählbar, oder inaktiv, dann wird es ausgeblendet und dort nicht angeboten. Buchungen bleiben in beiden Fällen unberührt.
- **Neu:** Auf der Seite „Projekte“ lassen sich die Stunden umschalten: „Netto“ zeigt die tatsächlich gebuchte Zeit, „Gerundet“ rundet jede Buchung auf die Rundung des Projekts auf, wie in der SAP-Verrechnung. Im gerundeten Modus nennt ein Tooltip an der Stundenzelle den Netto- und den gerundeten Wert. Die Wahl gilt bis zum Beenden des Programms.
- **Neu:** Neuer Papierkorb unter „Verwaltung“: Gelöschte Projekte und einzeln gelöschte Buchungen liegen dort, getrennt in zwei Tabs. Du kannst sie wiederherstellen oder endgültig löschen, und „Papierkorb leeren“ entfernt alles auf einmal.
- **Neu:** Ein Projekt im Papierkorb blendet seine Buchungen aus allen Ansichten und Summen aus. Stellst du es wieder her, kommen die Buchungen mit zurück – außer die, die du einzeln gelöscht hast.
- **Neu:** Eine einzeln gelöschte Buchung, deren Projekt ebenfalls im Papierkorb liegt, stellt beim Wiederherstellen das Projekt mit wieder her.
- **Neu:** Ist der Projektname beim Wiederherstellen inzwischen vergeben, erhält das Projekt den Zusatz „(wiederhergestellt)“. Ein Hinweis nennt den neuen Namen.
- **Neu:** Auf der Seite „Projekte“ gibt es weitere Filter und eine Sortierung: Der Schalter „Filter“ neben der Suche klappt eine Leiste auf, in der du nach Typ (Intern/Extern), Kunde, Rundung (Standard, eigene oder keine) und „Nur Projekte mit Buchungen“ filterst. Mit „Sortieren nach“ ordnest du die Liste nach Name, Kunde, Kostenträger, Typ, Buchungen, Stunden, Rundung oder Aktiv, aufsteigend oder absteigend. Bei gleichen Werten gilt die Reihenfolge nach Name. Ein Klick auf einen Spaltenkopf stellt „Sortieren nach“ passend um, und umgekehrt zeigt der Spaltenkopf die gewählte Sortierung. Am Schalter steht, wie viele Filter aktiv sind; „Filter zurücksetzen“ löscht die Filter der Leiste. Unter dem Titel steht zum Beispiel „4 von 12 Projekten“, und eine leere Liste erklärt, dass keine Projekte zu den Filtern passen. Filter und Sortierung gelten bis zum Beenden des Programms.
- **Verbessert:** Projekte und Buchungen löschst du jetzt in den Papierkorb: Vorher fragt TimeTrack nach, und „Nein“ ist der Standard. Der Knopf im Buchungs-Overlay heißt entsprechend „In den Papierkorb“.
- **Verbessert:** Endgültiges Löschen und „Papierkorb leeren“ fragen ebenfalls nach und lassen sich nicht rückgängig machen.
- **Verbessert:** Wird eine laufende Quick-Switch-Buchung gestoppt, deren Projekt inzwischen im Papierkorb liegt, erklärt TimeTrack das in einer Meldung, statt eine Buchung anzulegen, die es nicht gibt. Die Zeit geht in diesem Fall verloren; stelle das Projekt wieder her und trage sie unter „Buchungen“ nach.

### 2026.48.0 - Standardrundung, Overlays und nur eine Instanz

*23. November 2026*

- **Neu:** TimeTrack läuft jetzt nur noch einmal: Startest du es ein zweites Mal – etwa über die Verknüpfung oder den Autostart –, wird das bereits laufende Fenster in den Vordergrund geholt und ein Hinweis eingeblendet, statt eine zweite Instanz zu öffnen. Lässt sich die laufende Instanz nicht erreichen, erklärt eine Meldung, was zu tun ist. So greifen nie zwei Instanzen gleichzeitig auf dieselbe Datenbank zu.
- **Neu:** Globale Standardrundung: Die SAP-Verrechnung rundet jede Buchung auf die nächste angefangene Zeiteinheit auf. Die Standardrundung gilt ab Werk für 15 Minuten und ist für alle Projekte gleich, die sie erben.
- **Neu:** Jedes Projekt wählt unter „Projekte“ seine Rundung: die Standardrundung erben, eine eigene Rundung (5, 10, 15 oder 60 Minuten) festlegen oder die Rundung für dieses Projekt ausschalten.
- **Neu:** Auf der Seite „Projekte“ steht die Standardrundung über der Tabelle, und ein Stift-Button daneben ändert sie in einem Overlay. Die Spalte „Rundung“ zeigt „Standard (15 Minuten)“, „Aus“ oder den eigenen Wert.
- **Verbessert:** Beim Neustart aus den Einstellungen (Sicherung wiederherstellen, Plugins) wartet die neue Instanz, bis die alte beendet ist.
- **Verbessert:** Bestehende Projekte mit eigener Rundung behalten sie. Projekte ohne eigene Rundung nutzen künftig die Standardrundung. Wenn ein Projekt nicht gerundet werden soll, stelle es in seinen Einstellungen auf „Keine Rundung“.
- **Verbessert:** Projekte anlegen und bearbeiten sowie Buchungen bearbeiten in der Stundenbuchung öffnen sich jetzt in einem Overlay über dem Fenster statt in einem Panel auf der Seite. Esc bricht ab. Neue Buchungen in der Stundenbuchung werden weiterhin direkt auf der Seite angelegt.

### 2026.47.8 - Navigation, Datumssprünge, Stundenbuchung und Tätigkeitsbericht

*20. November 2026*

- **Verbessert:** Das Scroll-Verhalten in der SAP-Buchung wurde verbessert.

### 2026.47.7 - Navigation, Datumssprünge, Stundenbuchung und Tätigkeitsbericht

*20. November 2026*

- **Verbessert:** Das „Tatsächliche Ende“ wurde aus der Stundenbuchung entfernt.
- **Neu:** In der Stundenbuchung lässt sich über „Rundungen anzeigen“ zusätzlich die Aufrundung pro Projekt einblenden: pro Buchung in der Timeline und als Summe in der Kennzahlenleiste.
- **Neu:** In der SAP-Verrechnung und der Fragmentierung springt ein Klick auf das Datum direkt zu diesem Tag in der Stundenbuchung.
- **Neu:** Zurück/Vor: Ein Verlauf der besuchten Seiten ermöglicht das Vor- und Zurücknavigieren – über die Pfeile oben in der Seitenleiste, Alt+Links/Alt+Rechts oder die Maus-Zusatztasten. Auch die Sprünge zu einem Tag in der Stundenbuchung landen im Verlauf.
- **Neu:** Im Tätigkeitsbericht wird jetzt die Rundung je Projekt berücksichtigt und ausgewiesen (Option „Rundung je Projekt anwenden“, standardmäßig an): Aufrundungen stehen in PDF, CSV und Vorschau, die reale Summe bleibt sichtbar.

### 2026.47.6 - Quick Switch beim Update sauber speichern

*18. November 2026*

- **Behoben:** Beim Installieren einer neuen Version wurden laufende Quick-Switch-Buchungen nicht zuverlässig gespeichert, weil der Installer TimeTrack beenden konnte, bevor es fertig gespeichert hatte. Jetzt werden die laufenden Abschnitte gespeichert, bevor das Update startet, und auch dann, wenn der Installer TimeTrack selbst schließt oder Windows herunterfährt. Die Einträge sind danach pausiert.
- **Behoben:** Auch wenn das Hauptfenster bereits geschlossen war, konnte das Speichern beim Beenden übersprungen werden. Das ist behoben.

### 2026.47.5 - Pinguin: Fisch fangen, Wurfobjekte und Übungsmodus

*17. November 2026*

- **Neu:** Der Pinguin wirft je nach Design etwas anderes: im Standard den Fisch, im „Wald“ einen Fliegenpilz, im „Ozean“ einen Seestern, an Halloween einen Kürbis, an Weihnachten eine Christbaumkugel, an Ostern ein Osterei, bei „GTA VI“ ein Geldbündel, bei „Star Wars“ den Todesstern und bei den Vereinsdesigns einen Fußball in Vereinsfarben. Gefangen wird es wie der Fisch und zählt in der Statistik „Fisch gefangen“.
- **Neu:** Zum Üben gibt es in den Einstellungen unter „Pinguin“ den Button „Pinguin zum Üben rufen“. Der Pinguin kommt sofort, auch wenn er sonst ausgeschaltet ist. Was du dabei fängst, zählt nicht in die Statistik.
- **Neu:** Die Fangstatistik (Pinguin gefangen, Fisch gefangen) lässt sich in den Einstellungen mit „Statistik zurücksetzen“ wieder auf 0 setzen, nach einer Rückfrage.
- **Neu:** In den Einstellungen unter „Pinguin“ und in der Hilfe unter „Der Pinguin“ steht jetzt, wie du den Fisch fängst.
- **Verbessert:** Der Fisch ist leichter zu fangen: Er lässt sich schon fangen, sobald er an der Scheibe klebt, bleibt dort etwa eine Sekunde hängen, rutscht dann gut drei Sekunden lang langsam nach unten und zappelt dabei weniger.
- **Verbessert:** Um das Wurfobjekt liegt eine unsichtbare Fangfläche, die etwa 30 Pixel über seinen Rand hinausreicht. Ein Klick knapp daneben fängt es, und du klickst nicht versehentlich etwas dahinter an.
- **Behoben:** Der Fisch ließ sich gar nicht anklicken, weil sein Fenster alle Mausklicks durchgelassen hat. Jetzt fängst du ihn mit einem Klick.

### 2026.47.3 - SAP-Verrechnung zum Kopieren

*16. November 2026*

- **Neu:** SAP-Verrechnung: Ein Klick auf einen Kostenträger kopiert seine Bezeichnung in die Zwischenablage, ein Klick auf die Stunden kopiert sie als „h:mm“. Das geht in der Monatstabelle und in den Tageskarten unter „Im SAP buchen“. Die Fläche färbt sich kurz ein, damit du siehst, dass kopiert wurde.
- **Neu:** Zusätzlich gilt beim Kostenträger: Rechtsklick kopiert den ganzen Text samt „(KTR-ID)“, Mausradklick nur die ID (nur wenn der Kostenträger eine ID in Klammern hat). Bei den Stunden kopiert der Rechtsklick sie mit Einheit, zum Beispiel „0:49 h“. Der Tooltip beim Überfahren nennt, was welcher Klick kopiert.
- **Verbessert:** Beim Linksklick fällt die Kostenträger-ID weg: Aus „Bezeichnung (1500420C26FX001.01)“ wird „Bezeichnung“, denn die ID trägst du im SAP in ein eigenes Feld ein. Kostenträger ohne ID in Klammern kopiert TimeTrack unverändert.

### 2026.47.2 - Tickets im Quick Switch

*12. November 2026*

- **Neu:** Quick Switch hat zwei Modi: „Projekte“ wie bisher und „Tickets“. Im Modus „Tickets“ wählst du ein To-Do-Ticket; die Buchung startet sofort und läuft auf das Projekt, zu dessen Board das Ticket gehört. Als Buchungstext steht der Titel des Tickets statt „Quick Select“. TimeTrack merkt sich den Modus.
- **Neu:** Welche Tickets der Quick Switch anbietet, legst du unter „To-Do“ fest: Im Editor einer Spalte (Stift-Symbol) schaltest du „Tickets im Quick Switch anbieten“ ein. Ein Blitz im Spaltenkopf zeigt, welche Spalten es sind. Neue Boards und bestehende Spalten „To Do“ eines Projekts bieten ihre Tickets von Anfang an an.
- **Neu:** Die Liste der Tickets passt sich sofort an, wenn du ein Ticket anlegst, verschiebst, umbenennst oder löschst, oder ein Projekt umbenennst oder löschst.
- **Verbessert:** Auf ein Projekt läuft immer nur eine Buchung. Ist es schon aktiv, nennt das Quick-Switch-Fenster den Grund, statt nichts zu tun. Die Liste im Fenster heißt jetzt „Aktive Buchungen“.

### 2026.47.1.1

*12. November 2026*

- **Behoben:** To-Do und Notizen: Nach dem Speichern eines Tickets sprang die Auswahl bei „Board von“ auf leer. Das Projekt bleibt jetzt gewählt; dasselbe gilt für die Projektwahl und den Filter bei den Notizen.

### 2026.47.1 - To-Do und Notizen

*12. November 2026*

- **Neu:** „To-Do“ in der Seitenleiste (Gruppe „Organisation“): ein Board wie bei Trello oder Jira, und zwar je Projekt ein eigenes. Oben wählst du unter „Board von“ das Projekt; „Ohne Projekt“ ist für alles, was zu keinem Projekt gehört. Du legst Tickets mit Titel und Beschreibung an und ordnest sie in Spalten.
- **Neu:** Jedes Board startet mit den Spalten „To Do“, „In Arbeit“ und „Erledigt“. Spalten legst du mit „Neue Spalte“ oder „Spalte hinzufügen“ am Ende des Boards an, benennst sie um, schiebst sie nach links oder rechts und löschst sie mit dem Papierkorb im Spaltenkopf. Hat die Spalte Tickets, fragt TimeTrack vorher nach, denn die Tickets gehen mit.
- **Neu:** Tickets verschiebst du mit der Maus per Ziehen, in eine andere Spalte oder an eine andere Stelle derselben Spalte; ein farbiger Strich zeigt, wo das Ticket landet. Ein Klick auf ein Ticket öffnet es zum Bearbeiten, dort kannst du es auch einer anderen Spalte zuordnen oder löschen.
- **Neu:** „Notizen“ in der Seitenleiste: Notizen mit Titel, Text und auf Wunsch einem Projekt. Die Liste ist durchsuchbar und nach Projekt filterbar; wählst du ein Projekt als Filter, gehört eine neue Notiz gleich dazu. TimeTrack speichert Änderungen kurz nach dem Tippen von selbst.
- **Neu:** Boards und Notizen liegen in der TimeTrack-Datenbank und sind in jeder Datensicherung enthalten. Löschst du ein Projekt, verschwindet sein Board mit; seine Notizen bleiben erhalten, nur ohne Projekt.

### 2026.47.0 - Plugins

*12. November 2026*

- **Neu:** TimeTrack lässt sich mit Plugins erweitern. Ein Plugin bringt eigene Seiten mit, die in der Seitenleiste unter „Plugins“ erscheinen, und kann Einstellungen ergänzen. Ohne Plugin ändert sich nichts.
- **Neu:** Einstellungen → Plugins zeigt alle gefundenen Plugins mit Version und Status. Ein neu gefundenes Plugin ist zunächst aus und wird erst geladen, wenn du es einschaltest und TimeTrack neu startest. „Plugin-Ordner öffnen“ führt direkt zum Ordner, „Nach Plugins suchen“ findet neu abgelegte Plugins ohne Neustart (das passiert auch bei jedem Öffnen der Einstellungen) und erkennt ausgetauschte Dateien laufender Plugins.
- **Neu:** Ein fehlerhaftes Plugin verhindert den Start nicht: Es bleibt aus, und die Einstellungen nennen den Grund, zum Beispiel eine aus dem Internet geladene, von Windows blockierte Datei.
- **Neu:** Was ein Plugin speichert, liegt in der TimeTrack-Datenbank und ist in jeder Datensicherung enthalten. Zugangsdaten verschlüsselt Windows für deinen Benutzer; nach dem Wiederherstellen auf einem anderen Rechner musst du sie neu eingeben.
- **Behoben:** Tätigkeitsnachweis, „Nach Tag“: Die Tagessumme stand nur unter Tagen mit mehreren Buchungen und las sich dadurch wie eine zu niedrige Summe über mehrere Tage. Jetzt hat jeder Tag seine eigene Tagessumme.
- **Verbessert:** Tätigkeitsnachweis: Die Zusammenfassung im PDF (Gesamtzeit, Buchungen, Arbeitstage, Durchschnitt) lässt sich unter „Dokument“ mit „Zusammenfassung zeigen“ ausblenden.

### 2026.46.1 - Tätigkeitsnachweis

*11. November 2026*

- **Neu:** „Tätigkeitsnachweis“ in der Seitenleiste: Du wählst einen Zeitraum (Schnellwahl wie „Letzter Monat“, „Alle Buchungen“ der gewählten Projekte oder Von/Bis) und deine Projekte und exportierst die Buchungen als PDF oder CSV. Eine Vorschau zeigt vorher, was im Nachweis steht, mit Gesamtzeit, Arbeitstagen und jeder Buchung.
- **Neu:** Das PDF ist ein A4-Dokument: Titel und Zeitraum, Auftragnehmer und Auftraggeber, Eckdaten mit Kostenträger, Zusammenfassung (bei mehreren Projekten mit Stunden und Kostenträger je Projekt), Einzelnachweis mit Zwischen- und Gesamtsumme und eine Bemerkung. Die Tabellenkopfzeile wiederholt sich auf jeder Seite, die Fußzeile nennt die Seitenzahl.
- **Neu:** Gliederung nach Tag (die Tagessumme lässt sich abschalten), Projekt oder Kalenderwoche, Dauer dezimal (1,50), als h:mm (1:30) oder beides, Uhrzeiten sowie Projekt- und Kostenträger-Spalte nach Wunsch, auf Wunsch im Querformat. Dein Name und deine Anschrift als Auftragnehmer bleiben für den nächsten Nachweis gespeichert.
- **Neu:** Standard ist die minutengenaue Dauer: Es wird nichts gerundet. Nur auf ausdrücklichen Wunsch rundet der Nachweis die Dauer jeder Buchung kaufmännisch auf 5, 10, 15 oder 30 Minuten und nennt dann die ungerundete Summe. Die Rundung wird nie gemerkt, jeder Nachweis beginnt wieder ohne.
- **Neu:** Die CSV-Datei hat eine Zeile je Buchung und passt zum deutschen Excel (UTF-8, Semikolon, Dezimalkomma); alternativ international mit Komma und Dezimalpunkt. Text, der mit = + - oder @ beginnt, wird entschärft, damit Excel ihn nicht als Formel ausführt.
- **Neu:** „PDF-Vorschau“ erzeugt den Nachweis als temporäre Datei und öffnet ihn im PDF-Programm, ohne zu speichern. So prüfst du das Aussehen, bevor du den Nachweis ablegst.
- **Neu:** Auftrags-/Bestellnummer und Auftraggeber (Name, Anschrift) trägst du einmal ein; TimeTrack merkt sie für das Projekt und füllt sie beim nächsten Nachweis wieder ein. Auftragnehmer und Auftraggeber sind optional: Der Auftraggeber steht nur im PDF, wenn du „Auftraggeber im Dokument zeigen“ wählst. Optional steht ein eigenes Logo oben rechts im PDF.
- **Neu:** TimeTrack merkt sich deine letzte Auswahl: Optionen, Projekte und die Schnellwahl des Zeitraums. „Letzter Monat“ gilt beim nächsten Mal für den dann letzten Monat.
- **Neu:** Unter „Projekte“ öffnet ein Symbol in der Zeile den Tätigkeitsnachweis mit diesem Projekt.
- **Neu:** Vor dem Export prüft TimeTrack die Buchungen und warnt vor fehlenden Beschreibungen, Überschneidungen im selben Projekt, nicht lesbaren Zeiten (diese Buchungen fehlen im Nachweis, sie werden nie mit erfundener Dauer gezählt), Dauer 0 und mehr als 12 Stunden an einem Tag. Betroffene Zeilen sind in der Vorschau hinterlegt.
- **Neu:** Projektcontrolling: Ein Standard-Stundensatz in der Kopfzeile gilt für jedes Projekt ohne eigenen Satz (je Währung des Imports). Der Stundensatz in den Details eines Projekts überschreibt ihn nur für dieses Projekt, ein leeres Feld nimmt den Standard. Ohne Standard bleibt alles wie bisher.
- **Verbessert:** Buttons, Eingabefelder, Auswahllisten und ihre Aufklapp-Fenster haben nur noch einen sehr kleinen Eckenradius und wirken eckiger. Ebenso Karten und Innenflächen; nur kleine Kapseln (Status, „Neu“-Marken) bleiben rund.

### 2026.46.0 - Projektcontrolling

*10. November 2026*

- **Neu:** „Projektcontrolling“ in der Seitenleiste: „Excel importieren“ liest Plan- und Ist-Kosten aus einer SAP-Projektcontrolling-Datei (.xlsx) – nur lesend. Importiert werden nur PSP-Elemente, die in einem Kostenträger deiner Projekte enthalten sind; der Kostenträger muss die PSP-Element-ID enthalten, aber nicht genau so heißen.
- **Neu:** Die Vorschau zeigt vor dem Speichern, was übernommen wird, samt Warnungen und Fehlern mit Blatt und Zelle. Der SAP-Stand kommt aus der Datei (fehlt er, gibst du ihn an), die Währung ist optional.
- **Neu:** Jeder Import ist ein Stand: Der Kostenverlauf zeigt die Stände nach SAP-Datum. Ein erneuter Import desselben Stands wird nicht doppelt gespeichert, eine Korrektur wird als Revision abgelegt.
- **Neu:** Lokaler Stundenverlauf je Kostenträger (Tag, Woche, Monat) aus deinen Buchungen. Er steht getrennt von den SAP-Geldbeträgen und ist nicht mit SAP abgestimmt.
- **Neu:** Stundensatz je Projekt: In den Details trägst du für jedes Projekt seinen Stundensatz ein (je Währung des Imports). Damit rechnet TimeTrack Plan, Ist und Rest zusätzlich in rechnerische Stunden um (Betrag ÷ Stundensatz). Haben Projekte am selben Kostenträger unterschiedliche Sätze, wird nicht umgerechnet. Die Stunden sind eine Schätzung aus Geld, keine gebuchte Zeit.
- **Neu:** Die erste Spalte der Übersicht, „Stand“, zeigt den Budgetverbrauch in Prozent mit einem kleinen Fortschrittsbalken. Sie bleibt beim horizontalen Scrollen stehen, sodass der Stand immer sichtbar ist.
- **Neu:** Berechnete Stunden (aus Geld umgerechnet) lassen sich mit „Berechnete Stunden (h) zeigen“ ein- und ausblenden. Die Wahl bleibt gespeichert.
- **Neu:** Diagramm: Im Projektcontrolling schaltest du zwischen „Tabelle“ und „Diagramm“ um. Das Diagramm zeigt den Stand je PSP-Element über die SAP-Daten – relativ in Prozent des Plans oder in Stunden (aus Geld umgerechnet, dazu für die gewählte Zeile Plan in Stunden und deine lokal gebuchten Stunden, kumuliert). Fährst du mit der Maus über einen Punkt, siehst du den Stand dort; neben einem Punkt zeigt eine Linie alle Werte zum nächsten SAP-Datum. Mit „Kostenträger“ blendest du einzelne Kostenträger im Diagramm ein und aus (mit Suche, „Alle einblenden“ und „Alle ausblenden“).
- **Verbessert:** Unter „Projekte“ öffnet ein Symbol in der Zeile das Projektcontrolling mit dem Kostenträger des Projekts.

### 2026.45.3 - Quick Switch statt Quick Select

*5. November 2026*

- **Neu:** „Quick Switch“ in der Seitenleiste öffnet das Quick-Switch-Fenster direkt, ebenso „Quick Switch öffnen“ im Menü des Tray-Symbols.
- **Verbessert:** Die Seite „Quick Select“ entfällt: Welche Projekte im Quick Switch wählbar sind, bestimmt allein der Schalter unter „Projekte“. Er heißt jetzt „Quick Switch“.

### 2026.45.2

*5. November 2026*

- **Behoben:** Der Schalter „Quick Select“ unter „Projekte“ wurde nicht übernommen: Ein ausgeschaltetes Projekt blieb im Quick Switch und im Quick Select wählbar. Der Schalter wirkt jetzt sofort.

### 2026.45.1

*4. November 2026*

- **Verbessert:** Updates kommen jetzt aus einem eigenen Release-Repository (github.com/jkkSofting/TimeTrack-Releases), in dem auch eine Anleitung und alle Neuigkeiten stehen. Für dich ändert sich nichts.

### 2026.45.0 - Alle Projekte im Quick Select

*4. November 2026*

- **Neu:** Unter „Projekte“ legt der Schalter „Quick Select“ fest, ob ein Projekt im Quick Select und im Quick Switch wählbar ist. Standardmäßig sind alle Projekte dabei.
- **Verbessert:** Das Quick-Switch-Fenster bietet jetzt alle Projekte zum Starten an, nicht mehr nur die im Quick Select eingerichteten.
- **Behoben:** Neu angelegte, umbenannte oder gelöschte Projekte erscheinen sofort im Quick Select und im Quick Switch, nicht erst nach einem Neustart.

### 2026.44.0 - Designs, Hilfe & Neuigkeiten

*30. Oktober 2026*

- **Neu:** Hilfe & Neuigkeiten: Diese Seite erklärt alle Bereiche von TimeTrack und zeigt, was sich mit jeder Version geändert hat. Nach einem Update weist ein „Neu“ in der Seitenleiste darauf hin.
- **Neu:** Designs: Standard, Wald, Ozean, Halloween, Weihnachten, Ostern, VfB Stuttgart und Werder Bremen – jedes in einer hellen und einer dunklen Variante. Auswahl in den Einstellungen, wird sofort übernommen.
- **Neu:** Rund um Halloween, Weihnachten und Ostern schaltet sich das passende Design automatisch ein (abschaltbar).
- **Neu:** Hell/Dunkel-Schalter unten in der Seitenleiste.
- **Neu:** Der Pinguin zieht sich passend zum Design an: Hexenhut, Weihnachtsmütze, Hasenohren, Bommelmütze, Matrosenmütze oder Fanschal.
- **Neu:** Den Fisch, den der Pinguin wirft, kannst du jetzt fangen. Die Einstellungen zeigen deine Fangstatistik.
- **Neu:** Wie oft der Pinguin auftaucht, lässt sich in den Einstellungen festlegen (Standard: alle 60 bis 90 Minuten).
- **Verbessert:** Neues Aussehen: gruppierte Navigation mit Icons, Uhr und Datum in der Seitenleiste und einheitliche Karten, Schaltflächen und Eingabefelder auf allen Seiten.
- **Verbessert:** Diagramme, Heatmap und Zeitstrahl nutzen zum Design passende Farben, die auch bei Farbsehschwäche gut unterscheidbar sind.
- **Verbessert:** Quick Select zeigt pro Zeile Laufzeit und Status.
- **Verbessert:** Einstellungen mit Design-Vorschau und einer immer sichtbaren Leiste zum Speichern und Verwerfen.
- **Verbessert:** Der Pinguin ist jetzt ein Kaiserpinguin.

### 2026.43.0 - Der Pinguin ist da

*22. Oktober 2026*

- **Neu:** Maskottchen: ein Pinguin mit einer Uhr auf dem Bauch – im App-Icon, in der Seitenleiste, im Quick Switch und im Dashboard, dort mit einer Sprechblase passend zu Tageszeit und gebuchten Stunden.
- **Neu:** Ab und zu schaut ein Pinguin hinter der Taskleiste hervor. Wer ihn rechtzeitig anklickt, bekommt einen Fisch zugeworfen. Lässt sich in den Einstellungen abschalten.
- **Neu:** Solange du in Teams deinen Bildschirm teilst, hat das Quick-Switch-Fenster einen roten Rahmen – zur Erinnerung, dass es im Meeting zu sehen ist.
- **Verbessert:** Das Projekt einer laufenden Quick-Select-Zeile lässt sich nicht mehr versehentlich ändern.

### 2026.42.3

*22. Oktober 2026*

- **Verbessert:** „Projekt starten“ im Quick Switch ist alphabetisch sortiert.

### 2026.42.1

*14. Oktober 2026*

- **Verbessert:** Die SAP-Verrechnung zeigt Kostenträger statt Projektnamen.

### 2026.42.0

*14. Oktober 2026*

- **Verbessert:** SAP-Verrechnung: Laufen ohne externes Projekt mehrere interne Projekte parallel, zählt nur das Projekt mit weniger Stunden an diesem Tag, die parallele Zeit der anderen wird verworfen.
- **Verbessert:** Die Stundenbuchung zeigt in Klammern die real gearbeitete Zeit (ohne Pausen, parallele Buchungen nur einmal gezählt).

### 2026.40.1 - SAP-Verrechnung

*30. September 2026*

- **Neu:** SAP-Verrechnung: zeigt pro Monat und Kostenträger, was wirklich im SAP gebucht werden muss. Externe Zeit deckt parallele interne Zeit ab, Überschuss wird bis Monatsende mit freien internen Zeiten verrechnet.
- **Neu:** Projekte lassen sich als „extern (vom Kunden bezahlt)“ markieren.

### 2026.40.0

*28. September 2026*

- **Neu:** Buchungen in Quick Select und Quick Switch lassen sich pausieren und fortsetzen.

### 2026.39.12

*24. September 2026*

- **Verbessert:** Übersichtlichere Anzeige des Arbeitstags in der Stundenbuchung.

### 2026.39.11

*23. September 2026*

- **Neu:** Die Buchungen eines Tages erscheinen als Zeitstrahl statt als Tabelle, parallele Buchungen nebeneinander.

### 2026.39.10

*23. September 2026*

- **Verbessert:** Auch im Quick Switch startet die Buchung sofort, sobald ein Projekt gewählt ist.

### 2026.39.9

*23. September 2026*

- **Verbessert:** Im Quick Select startet die Buchung sofort, sobald ein Projekt gewählt ist.

### 2026.39.8

*22. September 2026*

- **Neu:** Die Stundenbuchung berechnet die gesetzliche Pause (30 Minuten ab 6 Stunden, 45 Minuten ab 9 Stunden) und warnt, wenn der Arbeitstag zu lang wird.

### 2026.39.7

*22. September 2026*

- **Verbessert:** Nach Updates wird alle 10 Minuten statt alle 6 Stunden gesucht.

### 2026.39.6

*22. September 2026*

- **Neu:** Quick Select hat beliebig viele Zeilen, bis zu 4 Buchungen laufen gleichzeitig.
- **Behoben:** Einstellungen gingen bei einem Update verloren.

### 2026.39.2

*22. September 2026*

- **Verbessert:** Updates installieren sich komplett im Hintergrund, ohne Assistent.

### 2026.39.0 - Updates, Dashboard & Automatik

*22. September 2026*

- **Neu:** Automatische Updates: TimeTrack sucht neue Versionen und installiert sie per Klick in den Einstellungen.
- **Neu:** Dashboard mit Aktivitäts-Heatmap der letzten 12 Monate und Vergleichen, wie lange du schon gearbeitet hast.
- **Neu:** Buchungen werden bei Sperrbildschirm oder Ruhemodus automatisch beendet, und TimeTrack erinnert dich, wenn kein Projekt läuft.
- **Neu:** Pausen zwischen Buchungen werden berechnet und angezeigt.
- **Neu:** Unplausible Buchungen werden markiert, Überschneidungen beim Eintragen gemeldet.
- **Neu:** Datensicherung: Sicherungen erstellen und wiederherstellen.
- **Verbessert:** Der Installer kommt ohne Lizenz- und Infoseiten aus.

### 2026.29.2

*14. Juli 2026*

- **Behoben:** Das Quick-Switch-Fenster erscheint zuverlässig mittig.

### 2026.29.1

*14. Juli 2026*

- **Neu:** Einstellungen für den Programmstart (normal oder minimiert, auf Wunsch mit Quick Switch).
- **Neu:** TimeTrack kann mit Windows starten, auch direkt im Installer wählbar.

### 2026.29.0 - Quick Switch & Fragmentierung

*14. Juli 2026*

- **Neu:** Quick Switch: ein kleines, immer sichtbares Fenster zum schnellen Projektwechsel.
- **Neu:** Fragmentierung: zeigt, wie zersplittert ein Tag war, mit Details zu jedem Abschnitt.
- **Verbessert:** Buchungen werden genauer geprüft (Ende nach Start), Fehlermeldungen sind verständlicher.
- **Behoben:** Fehler bei der Zuordnung von Buchungen und beim Tageswechsel um Mitternacht.

### 2026.22.1

*29. Mai 2026*

- **Verbessert:** Lange Beschreibungen werden in der Stundenbuchung gekürzt.

### 2026.22.0 - Die erste Version

*29. Mai 2026*

- **Neu:** Projekte anlegen, Stunden buchen und im Dashboard auswerten.
- **Neu:** Quick Select zum schnellen Wechseln zwischen Projekten.
- **Verbessert:** Stunden werden als Stunden:Minuten angezeigt.

---

© Janick Kaltenmark 2026 · Kaltenmark-Engineering
