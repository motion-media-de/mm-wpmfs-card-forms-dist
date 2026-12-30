=== Card Forms - Mobile First Form ===
Contributors: wpmfs
Tags: forms, card, mobile-first, gutenberg, responsive
Requires at least: 6.5
Tested up to: 7.1
Requires PHP: 7.4
Stable tag: 2.6.0
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Modernes, card-basiertes Formularsystem mit Gutenberg-Integration. Mobile First Design für WordPress.

== Description ==

**Card Forms** ist ein innovatives Formularsystem für WordPress, das speziell für mobile Geräte entwickelt wurde. Mit einer modernen Card-basierten Benutzeroberfläche bietet es eine optimale User Experience auf allen Bildschirmgrößen.

= Features =

* 🎴 **Card-basiertes Design** - Eine Frage pro Ansicht für bessere Fokussierung
* 📱 **Mobile First** - Optimiert für Smartphones und Tablets
* 🎨 **Theme-Integration** - Übernimmt automatisch Farben und Schriften aus Ihrem Theme
* 📐 **Responsive Controls** - Separate Einstellungen für Desktop, Tablet und Mobile
* 🔀 **Conditional Logic** - Fragen basierend auf Antworten anzeigen/verstecken
* ⚡ **Performance** - Lädt CSS/JS nur wenn benötigt
* ♿ **Accessibility** - WCAG 2.1 AA konform
* 🌍 **Übersetzbar** - I18n ready

= Fragetypen =

* Single Choice (Radio Buttons als Cards)
* Such-Auswahl (Suchfeld über einer langen Optionsliste, z. B. Straßen)
* Multiple Choice (Checkboxen als Cards)
* Datenschutz-Zustimmung (Checkbox mit verlinktem Hinweistext)
* Textfeld (einzeilig)
* Textarea (mehrzeilig)
* Bewertungsskala (1-5 oder 1-10)

= Gutenberg Editor =

Vollständig in den Gutenberg-Editor integriert mit intuitiven Einstellungen:

* Live-Vorschau im Editor
* Drag & Drop für Fragenreihenfolge
* Responsive Einstellungen mit Device-Switcher
* Farbauswahl mit Theme-Integration

= Pro Version =

Erweitern Sie Card Forms mit zusätzlichen Features:

* Modal-Darstellung (Fullscreen)
* Zusätzliche Templates
* Erweiterte Conditional Logic
* Date Picker & File Upload
* CSV/JSON Export

[Mehr erfahren über Card Forms Pro](https://wpmfs.de/mm-wpmfs-card-forms-pro)

== Installation ==

= Automatische Installation =

1. Gehen Sie zu Plugins > Installieren in Ihrem WordPress-Dashboard
2. Suchen Sie nach "Card Forms"
3. Klicken Sie auf "Jetzt installieren"
4. Aktivieren Sie das Plugin

= Manuelle Installation =

1. Laden Sie die Plugin-Dateien in `/wp-content/plugins/mm-wpmfs-card-forms/` hoch
2. Aktivieren Sie das Plugin über das 'Plugins'-Menü in WordPress
3. Nutzen Sie den Card Forms Block in Ihrem Gutenberg-Editor

== Frequently Asked Questions ==

= Ist Card Forms DSGVO-konform? =

Ja, Card Forms speichert nur die eingegebenen Formulardaten. IP-Adressen und User-Agents können optional in den Einstellungen deaktiviert werden.

= Funktioniert Card Forms mit meinem Theme? =

Ja, Card Forms ist mit allen modernen WordPress-Themes kompatibel und übernimmt automatisch die Theme-Farben und Schriften.

= Kann ich die Farben anpassen? =

Ja, Sie können alle Farben über die Gutenberg-Einstellungen anpassen oder die Theme-Farben verwenden.

= Unterstützt Card Forms Conditional Logic? =

Ja, Sie können Fragen basierend auf vorherigen Antworten ein- oder ausblenden.

== Screenshots ==

1. Card-basiertes Formular auf Mobile
2. Gutenberg Editor mit Responsive Controls
3. Farbauswahl mit Theme-Integration
4. Conditional Logic Einstellungen
5. Formulare-Übersicht im Admin
6. Submissions-Ansicht

== Changelog ==

= 2.6.0 =
Antworten übergeben statt speichern: Formulare für geschützte Bereiche.

* Neu: Ein anderes Plugin auf derselben Website kann die Antworten eines
  Formulars als „Empfänger“ annehmen. Card Forms zeigt die Karten und prüft
  die Eingaben, speichert aber keine Antworten. Der Empfänger bestimmt die
  Meldung und die nächste Seite. Gedacht für Anmeldung, Verträge und
  Stammdaten.
* Neu: Solche Formulare kennen den angemeldeten Nutzer und füllen
  gespeicherte Werte vor. In der Seite selbst steht davon nichts, sie darf
  also im Cache liegen. Läuft die Sitzung ab oder ist inzwischen ein anderes
  Konto angemeldet, bleiben die Eingaben stehen, und nichts geht an das
  falsche Konto.
* Fehlt das Plugin des Empfängers, nimmt das Formular nichts an, statt die
  Antworten doch zu speichern.
* Bestehende Formulare ändern sich nicht.
* Für Entwickler: Vertrag 2.3 (Empfänger).

= 2.5.3 =
Sicherheitsupdate: Webhook-Adressen waren ohne Anmeldung lesbar.

* Behoben: Über die REST-Schnittstelle von WordPress ließ sich die
  Konfiguration veröffentlichter Formulare ohne Anmeldung abrufen, samt
  Webhook-Adresse und dem Geheimnis darin. Betroffen sind alle Versionen von
  1.2.0 bis 2.5.2. Einsendungen und E-Mail-Empfänger waren nicht betroffen.
* **Bitte Webhook-Adressen erneuern:** Wer in einem Formular eine
  Webhook-Adresse eingetragen hat, sollte sie beim Empfänger (Make, Zapier,
  n8n …) neu erzeugen und im Formular eintragen. Das Update schließt die Lücke,
  macht eine schon abgerufene Adresse aber nicht ungültig. Das gilt auch für
  Adressen aus Version 1.0 bis 1.2: Dort standen sie im Quelltext der Seite.
* Die vollständige Konfiguration bekommt nur noch, wer das Formular bearbeiten
  darf. Wer nur Beiträge schreibt, bekommt Fragen und Texte ohne Webhook.
* Behoben: Autoren sehen im Editor jetzt die Fragen eines verknüpften
  Formulars. Bisher stand dort nur „Noch keine Formulare“.
* Formulare, Darstellung und Webhook-Versand ändern sich nicht.

= 2.5.2 =
Formulartexte bleiben deutsch, auch mit Optimierungs-Plugins.

* Behoben: Mit einem Plugin, das Skripte zusammenfasst (etwa Hummingbird),
  erschienen die Texte aus dem Formular-Skript englisch, zum Beispiel
  „Question 1 of 5“ statt „Frage 1 von 5“, dazu Fehlermeldungen und die
  Trefferanzeige der Such-Auswahl. Solche Plugins nehmen die Übersetzungen
  von WordPress beim Zusammenfassen nicht mit.
* Formular, Uploads und Termin bringen ihre Übersetzungen jetzt selbst mit,
  als Teil, den solche Plugins übernehmen. Ohne Optimierungs-Plugin ändert
  sich nichts.

= 2.5.1 =
Such-Auswahl: zusammengeschrieben und getrennt finden dasselbe.

* Die Such-Auswahl findet jetzt auch zusammengeschriebene Eingaben:
  „händelstraße 5“ findet die „Georg-Friedrich-Händel-Straße 5“, wie bisher
  schon „händel 5“ und „händel-straße 5“.
* Umlaute dürfen auch als ae, oe, ue getippt werden: „haendelstrasse 5“
  findet dieselbe Adresse.
* Hausnummern: Bei „händelstraße 5“ stehen die Einträge mit der 5 vor der 15
  und der 50, die weiter mit angezeigt werden. Ziffern werden beim
  Zusammenschreiben nie verbunden, „händelstraße 15“ trifft also keinen
  Bereich „1-5“.
* Alles, was die Suche bisher gefunden hat, findet sie weiterhin.

= 2.5.0 =
Link auf die einzelne Einsendung, Vertrag 2.2 für Integrationen.

* Die Team-Mail verlinkt jetzt die Einsendung selbst statt der Liste: Die
  Detailansicht zeigt Antworten, Dateien und Status auf einen Blick. Das gilt
  auch für eigene Texte mit `{submission_link}` und für den Hinweis auf
  Dateien.
* Behoben: Der Link aus der Team-Mail und die Zahl in der Spalte
  „Einsendungen“ der Formularliste öffneten die Liste aller Einsendungen statt
  der des Formulars. Links mit `form_id=` filtern jetzt auch, also auch die aus
  älteren Mails und aus WP Immo Connect.
* Vertrag 2.2 für Integrationen (`docs/INTEGRATION.md`): `admin_url()` an der
  Einsendung, `mm_wpmfs_card_forms_get_mail_settings()` sagt je Formular, ob
  Team-Mail und Bestätigung hinausgehen und wenn nicht, warum. Die Werte von
  `status()['mail']` gehören jetzt zum Vertrag.

= 2.4.0 =
„Antworten an“ für die Bestätigung an den Absender.

* Neu in der Meta-Box „E-Mail-Benachrichtigungen“ jeder Instanz: Das Feld
  „Antworten an“ macht aus einer E-Mail-Adresse oder einem Platzhalter wie
  `{email}` den Header `Reply-To` der Bestätigung. Antworten des Absenders
  landen so etwa beim Service-Postfach statt bei der Absenderadresse der
  Website.
* Der Platzhalter wird wie im Text der Bestätigung eingesetzt, nur mit Werten
  aus geprüften Feldern, nie mit Freitext. Ist das Ergebnis leer oder keine
  gültige Adresse, geht die Bestätigung ohne `Reply-To` hinaus. Zeilenumbrüche
  und andere Versuche, Header einzuschleusen, machen die Adresse ungültig.
* Bestehende Formulare ohne den Wert senden wie bisher. Die Team-Mail antwortet
  unverändert an die E-Mail-Adresse aus dem Formular.

= 2.3.0 =
Formulare sicher ändern, wenn eine Integration sie nutzt (Vertrag 2.1).

* Neu für Integrationen wie WP Immo Connect: Die Action
  `mm_wpmfs_card_forms_form_saved` meldet jedes Speichern einer Instanz, das
  ihre Konfiguration wirklich ändert, genau einmal und mit altem und neuem
  Feldstand. Das gilt für Editor, REST, WP-CLI, `Form_Manager::save_form()`
  und das Wiederherstellen einer Revision. `mm_wpmfs_card_forms_form_deleted`
  meldet das endgültige Löschen.
* Über den Filter `mm_wpmfs_card_forms_field_usage` sagt eine Integration,
  welche Fragen und Antwortwerte sie nutzt. Der Editor der Instanz zeigt das
  oben als Hinweis mit Link zur Zuordnung und als Marke an der Frage. Vor dem
  Löschen einer genutzten Frage, einem Typwechsel, dem Löschen oder Ändern
  eines genutzten Antwortwerts und dem Entfernen eines genutzten
  Kontaktfelds fragt er nach. Gesperrt wird nichts. Auch der Papierkorb in der
  Formularliste fragt nach.
* Antwortwerte bleiben stabil: Die Listen-Eingabe ist mit „Beschriftung|wert“
  vorbefüllt, eine Umbenennung behält den Wert. Fiele ein bisheriger Wert weg,
  steht das vor dem Übernehmen da. Einzel- und Mehrfachauswahl haben ein
  eigenes Feld „Wert“; Bedingungen ziehen beim Ändern mit.
* Die Feldliste (`mm_wpmfs_card_forms_get_fields()`) nennt bei Fragen mit
  Bedingung zusätzlich `depends_on`.
* Die Konstante `MM_WPMFS_CARD_FORMS_INTEGRATION_VERSION` (`2.1`) sagt
  Integrationen, was es gibt.
* Behoben: Antworten löschen oder hinzufügen auf der Leinwand veränderte die
  gespeicherte Frage direkt statt einer Kopie.

= 2.2.0 =
Farben aus Astra, Darkmode nativ.

* Card Forms nimmt jede Farbe aus der passenden Rolle der Astra-Palette:
  Brand, Hover, Überschriften, Text, primärer Hintergrund. Ohne Astra kommen
  sie aus der Palette des Themes, sonst aus eigenen Werten.
* Astras Darkmode wird vollständig übernommen, auch der Farbumschalter von
  Astra Pro ohne Neuladen: Karte, Text, Rahmen, Fehlermeldungen,
  Button-Schrift und die nativen Auswahlfelder werden dunkel.
* Einstellungen → Farben: Je Farbe „Vom Theme“, eine Farbe der Theme-Palette
  oder eine eigene Farbe. Die Palette wird mit ihren echten Werten angezeigt,
  bei Astra auch die dunkle. Theme-Farben folgen dem Darkmode, eigene nicht;
  die Oberfläche sagt das.
* Im Block: Palette des Themes, Seitenvorgaben in der Vorschau, Warnung bei zu
  wenig Kontrast.
* Behoben: Eine Theme-Farbe als Block- oder Seitenfarbe ergab einen schwarzen
  Hover und immer weiße Button-Schrift. Mit einer eigenen Farbe wurde im
  Frontend auch „Zurück“ eingefärbt. Fehlermeldungen, Spinner und die gewählte
  Skala hatten feste Farben, die im Dunkeln nicht passten. Eigene Farben mit
  Deckkraft (#rrggbbaa) gingen verloren.

= 2.1.0 =
Härtung nach Review und erstem Einsatz bei der GEWO, dazu zwei kleine Neuerungen.

* Wichtig für Seiten, die von 1.x kommen: Formulare aus der Zeit vor 2.0
  schicken seit dem Update für jede Einsendung eine Mail an die
  Standard-Empfänger. Ein Hinweis im Backend nennt diese Formulare – mit
  eigenem Hinweis, wenn sie auch einen Webhook haben (doppelte Mails über n8n)
  – und schaltet die Team-Mail dort auf Wunsch mit einem Klick aus.
* Rate-Limits für Absenden, Uploads und freie Termine zählen bei IPv6 je
  /64-Netz statt je Adresse; wechselnde Adressen umgehen sie nicht mehr.
* Bestätigungsmails: höchstens drei je Empfängeradresse und Tag. Die
  Team-Mail geht weiter raus.
* Uploads: Office-Dateien (docx, xlsx, odt, ods) werden als Archiv geprüft;
  ein beliebiges ZIP oder ein Dokument mit Makros mit der Endung .docx wird
  abgewiesen.
* Uploads: Der Zeitstempel aus der Seite gilt für Uploads höchstens 12
  Stunden. Ist er älter – lange offene oder lange gecachte Seite –, holt sich
  das Formular unbemerkt einen neuen.
* Uploads: Nicht abgeschickte Dateien belegen das Speicherkontingent höchstens
  24 Stunden, auch wenn WP-Cron hängt; verwaiste Dateien ohne Datensatz
  verfallen ebenfalls.
* Behoben: Wurden auf einer frischen Seite die ersten Dateien gleichzeitig
  hochgeladen, konnte eine davon mit „konnte nicht gespeichert werden“
  scheitern.
* Kontextfelder bekommen eine eigene Bezeichnung (z. B. „Objekt (Post-ID)“)
  für Mails, Einsendungen und Mapping-Oberflächen wie WP Immo Connect.
* Einsendungen: Status von Integrationen (z. B. `immo_connect`) erscheinen
  lesbar; Zustände wie „sent“ oder „failed“ sind übersetzt.

= 2.0.0 =
Card Forms ist jetzt ein Kern mit Modulen: Benachrichtigungen, Webhook,
Uploads, Termine und Tracking sind eingebaut und lassen sich unter
Einstellungen → Module ein- und ausschalten. Die Add-ons „Webhook & AI“ und
„Pro“ werden nicht mehr gebraucht.

* E-Mail-Benachrichtigungen je Formular: an das Team (mehrere Empfänger,
  Empfänger nach Antwort, Platzhalter für Antworten), optional eine
  Bestätigung an den Absender. Versand über den Mailer der Website
  (SMTP-Plugin, WPO365 …); „Antworten“ geht an den Absender. Testmail und
  Versandstatus je Einsendung.
* Webhook im Kern: signierter Versand mit Wiederholungen wie bisher im Addon.
  Secret und Zustellprotokoll werden übernommen – auch dann, wenn jemand ein
  altes Webhook & AI ohne vorheriges Update löscht.
* Shortcode [mm_card_form id="…"] für Einbettungen außerhalb des Editors,
  z. B. im Anfrage-Overlay des Immo-Portals.
* Kontextfelder: unsichtbare Werte aus der Einbettung (etwa die Objekt-ID),
  per Shortcode-Attribut, Block-Einstellung oder URL-Parameter.
* Neues Frontend: kleiner und schneller, vollständig per Tastatur bedienbar,
  Fortschritt für Screenreader, Fokus wandert mit. Der Modal-Modus
  funktioniert (bisher öffnete er sich nicht). Bei einem Netzwerkfehler
  bleiben die Antworten erhalten; ein Doppelklick erzeugt nur eine
  Einsendung.
* Datei-Upload (Modul „Uploads“): Bilder, PDF und Office-Dokumente, bis zu
  10 Dateien je Feld, Vorgabe 10 MB je Datei. Hochgeladen wird gleich bei der
  Auswahl, mit Fortschritt; auf dem Telefon geht auch die Kamera. Die Dateien
  liegen gesperrt, nur Berechtigte laden sie herunter (Detailansicht der
  Einsendung). Geprüft werden Endung und Inhalt; der Webhook bekommt
  signierte, befristete Links. Nicht abgeschickte Uploads werden nach 24
  Stunden gelöscht, die übrigen mit der Einsendung.
* Terminbuchung (Modul „Termin“) mit Fluent Booking ab 2.4: Die Frage zeigt die
  freien Zeiten eines Ereignisses, erst Tage, dann Uhrzeiten, und bucht beim
  Absenden. Name, E-Mail und Telefon kommen aus der Kontaktkarte, die übrigen
  Antworten als Notiz. Ist der Termin inzwischen vergeben, springt das
  Formular zur Zeitauswahl zurück, alle anderen Eingaben bleiben.
* Ereignisse je Schritt, optional an Matomo oder den Google Tag Manager –
  ohne Antwortwerte.
* Einsendungen: Detailansicht, Status von Mail und Webhook, Filter für ältere
  Blöcke ohne zentrales Formular samt CSV-Export. Eigene Berechtigung zum
  Ansehen der Einsendungen, auch für Redakteure wählbar (Reiter DSGVO).
* Formularliste: wo ein Formular eingesetzt ist, letzte Einsendung, Shortcode
  zum Kopieren. Vorlagen für Kontakt, Mieterservice, Schadensmeldung,
  Bewerbung und Objektanfrage.
* Ältere Blöcke, die ihre Fragen selbst speichern, lassen sich auf ein
  zentrales Formular umstellen (Card Forms → Ältere Blöcke umstellen).
* Neue Installationen löschen Einsendungen nach 90 Tagen; bestehende Seiten
  behalten ihre Einstellung und bekommen einen Hinweis.
* Standard-Danketext, Button-Text und Farben aus den Einstellungen wirken
  jetzt wirklich; {privacy_link} im Einwilligungstext.
* Behoben: Nach einer Texteingabe ging der erste Klick auf „Weiter“ verloren.
  Mehrzeilige Antworten verlieren ihre Zeilenumbrüche nicht mehr. Die
  Löschmeldung bei Einsendungen erscheint wieder.
* Für Entwickler: Feldtypen und Module lassen sich erweitern
  (docs/MODULE-UND-FELDTYPEN.md), Haken nach dem Speichern für
  Integrationen wie WP Immo Connect (docs/INTEGRATION.md).
* Entfallen: die nie gebaute KI-Ergebnisseite (Route /result, loadingTexts).

= 1.3.1 =
* Webhook-Schalter ehrlich gemacht: Card Forms sendet selbst keine Webhooks,
  das übernimmt ein Addon. Solange keins aktiv ist, das Webhooks wirklich
  zustellt, zeigt der Formular-Editor einen Hinweis statt des Schalters.
  Bisher ließ sich der Webhook einschalten, und es passierte stillschweigend
  nichts. Ein bereits eingeschalteter Webhook bleibt gespeichert und lässt
  sich dort ausschalten.
* Für Addons: Neuer Filter `mm_wpmfs_card_forms_webhook_available`. Ein Addon,
  das Webhooks zustellt, gibt hier `true` zurück.

= 1.3.0 =
* Verzweigungen: Eine Frage kann von einer früheren Antwort abhängen. Im
  Formular erscheinen nur die Fragen des gewählten Wegs, „Frage X von Y“
  zählt nur diese, und wer zurückgeht und die Antwort ändert, landet sauber
  auf dem neuen Weg. Eingestellt wird das im Editor unter „Conditional Logic“.
  Für Mehrfachauswahl gibt es „enthält“ / „enthält nicht“.
* Neuer Fragetyp „Kontaktdaten“: mehrere Felder auf einer Karte (Text,
  E-Mail, Telefon, Datum, Auswahl), jedes einzeln geprüft und gespeichert.
  Standardfelder mit Vorschlägen für das automatische Ausfüllen; die
  Postleitzahl bekommt auf dem Handy das Ziffernfeld.
* Fehlermeldungen gehören zur jeweiligen Karte und stehen unter den
  Buttons; der Weiter-Button springt nicht mehr.
* Antwort „0“ wird bei Pflichtfragen angenommen; Bewertungsskalen werden
  auf ihren Bereich geprüft.
* Formulare auf Seiten aus dem Seiten-Cache funktionieren auch nach mehr
  als einem Tag (vorher schlug das Absenden mit einem Sicherheitsfehler fehl).
* Schutz vor Spam und Missbrauch: Begrenzung je Absender, unsichtbares
  Fangfeld, Mindestzeit zum Ausfüllen, Größengrenzen für Antworten.
* Sicherheit: Webhook-Adressen gelangen nicht mehr ins Seiten-HTML;
  Fragetexte werden auf erlaubtes HTML geprüft; der CSV-Export entschärft
  Zellen, die eine Tabellenkalkulation als Formel ausführen würde.
* IP-Adresse: gespeichert wird nur die echte Verbindungsadresse, wahlweise
  gar nicht, gekürzt oder vollständig. Neue Installationen speichern gekürzt.
* Datenschutz: Anschluss an „Personenbezogene Daten exportieren/löschen“
  von WordPress (Suche über die E-Mail-Adresse) und eine einstellbare
  Aufbewahrungsfrist mit automatischer Löschung.
* Einstellungen: Speichern eines Reiters setzt die anderen Reiter nicht
  mehr zurück.
* Der CSV-Export enthält alle Einsendungen (vorher höchstens 9999).

= 1.2.0 =
* Formulare werden jetzt zentral gepflegt: Unter „Card Forms“ legt man ein
  Formular einmal an und bindet es mit dem Card-Form-Block auf beliebig vielen
  Seiten ein. Eine Änderung am Formular gilt sofort überall. Fragen, Texte und
  Webhook gehören zum Formular, Farben und Layout bleiben am Block der
  jeweiligen Seite.
* Formulare haben Revisionen: Eine versehentlich gelöschte Frage lässt sich
  über „Revisionen“ wiederherstellen.
* Bestehende Blöcke funktionieren unverändert weiter. In ihrer Seitenleiste
  macht „Als Formular speichern“ aus einem Block ein zentrales Formular und
  übernimmt seine Einsendungen ab dieser Version. Einsendungen von davor
  bleiben ohne Formular-Zuordnung.
* Ein neu eingefügter Block zeigt die Formularauswahl. Fragen direkt im Block
  anzulegen geht nur noch in bestehenden Blöcken.
* Einsendungen lassen sich nach Formular filtern und pro Formular als CSV
  exportieren. Der Export lieferte vorher keine Datei.
* Antworten auf zentrale Formulare werden auf dem Server gegen deren Fragen
  geprüft.
* Für Mapping-Werkzeuge im Admin liefert `/wp-json/mm-wpmfs-card-forms/v1/forms/<id>`
  die Feldliste eines Formulars (nur für Administratoren).
* Die Datenbank wird beim ersten Seitenaufruf nach dem Update automatisch
  angepasst; eine nie genutzte, leere Tabelle wird dabei entfernt.

= 1.1.0 =
* Neuer Fragetyp „Such-Auswahl": über einer langen Optionsliste steht ein
  Suchfeld, das ab dem ersten Zeichen filtert. Vor der Eingabe sind nur die
  ersten Einträge sichtbar — gedacht für Listen wie Straße und Hausnummer, die
  als Radio-Liste unbrauchbar wären.
* Die Optionen dieses Typs lassen sich als Liste einfügen, getrennt durch
  Zeilenumbruch, Semikolon oder Komma. Bereits vergebene Werte bleiben beim
  Bearbeiten erhalten, damit gespeicherte Antworten weiter zugeordnet werden.
* Die Suche ignoriert Groß- und Kleinschreibung, Umlaute und die Schreibweise
  von „Straße": „hauptstr 12" findet die „Hauptstraße 12", und jede
  Zwischenstufe der Eingabe filtert mit.
* Neuer Fragetyp „Datenschutz": eine Pflicht-Checkbox mit formatiertem
  Hinweistext, in dem ein Link auf die Datenschutzerklärung stehen darf. Die
  Schriftgröße lässt sich getrennt einstellen. Erlaubt sind nur die Auszeichnungen
  a, strong, em, b, i, br und span; alles andere wird vor der Ausgabe entfernt.
* Nach dem Absenden lässt sich eine Weiterleitung einstellen, samt Verzögerung,
  damit die Dankesmeldung noch lesbar bleibt. Angenommen werden nur http und https.
* Die Zahl der sichtbaren Optionen der Such-Auswahl lässt sich getrennt für
  Desktop, Tablet und Mobil einstellen (Standard 8/6/4). Acht Karten plus
  Suchfeld schoben die Navigation auf dem Handy unter den Bildschirmrand.
  Eine bereits gespeicherte Einzelzahl gilt weiterhin, auf kleineren Geräten
  als Obergrenze.
* Fortschrittsleiste und „Frage x von y" stehen jetzt in einer Zeile statt
  übereinander und brauchen damit etwa halb so viel Höhe. Der Balken hat eine
  sichtbare Spur bekommen.
* Neue Einstellung „Eckenrundung" unter Layout: eine Zahl für das ganze
  Formular. Die inneren Ecken — Optionen, Felder, Buttons — folgen mit zwei
  Dritteln, die Fehlermeldung mit einem Drittel. Bisher hing nur die Karte an
  einem Wert, alles andere stand fest auf 8 bzw. 4 Pixeln. Fortschrittsbalken
  und das Häkchen der Danke-Seite bleiben rund, die sind formgebend.
* Das Suchfeld hatte 4 px Eckenrundung neben 8 px an den Optionen und war
  40 px hoch neben 56 px — Astra setzt für Eingabefelder eigene Höhe, Rahmen
  und Rundung. Es hat jetzt dieselben Maße wie die Optionsreihen.
* Rahmen setzen sich jetzt relativ zu der Fläche ab, die sie umschließen, statt
  die Rahmenfarbe des Themes zu übernehmen. Astra teilt sich dort einen
  Palettenplatz mit „Subtle Background"; in einer dunklen Palette steht darin
  oft ein Fast-Schwarz, und die Felder bekamen damit schwarze Kästen statt einer
  Kante. Auch die inaktive Spur des Fortschrittsbalkens ist jetzt eine Fläche
  und nicht mehr die Rahmenfarbe.
* Dunkelmodus: Karte, Optionen, Eingabefelder und gedämpfte Texte werden jetzt
  relativ zur Schriftfarbe abgesetzt statt fest auf Weiß bzw. `#666` zu stehen.
  Auf hellem Grund werden sie dunkler, auf dunklem heller — die Karte hebt sich
  in beiden Fällen vom Seitenhintergrund ab, und Felder und Optionen bleiben
  von der Karte unterscheidbar. Die Karte hat dafür zusätzlich eine Haarlinie
  bekommen: ihr Schatten ist reines Schwarz und auf dunklem Grund unsichtbar.
  Nachgemessen bleiben alle Texte über 4,5:1, hell wie dunkel.
* Der Absenden-Button trägt jetzt die Akzentfarbe statt eines fest verdrahteten
  Grüns. Das war als Erfolgsfarbe gemeint, stand neben einem andersfarbigen
  Theme aber wie ein Fremdkörper.
* Die Schriftfarbe der Buttons richtet sich nach dem Kontrast: Schwarz oder
  Weiß, je nachdem was auf der Buttonfläche besser lesbar ist. Gerechnet wird
  nach WCAG 2.1 (relative Leuchtdichte, Kontrastverhältnis) statt mit der alten
  YIQ-Faustformel — die wählte etwa auf `#7f7f7f` Weiß mit 4,00:1, wo Schwarz
  5,24:1 erreicht. Kommt die Akzentfarbe aus dem Theme, steht sie nur als
  CSS-Variable fest und lässt sich vorher nicht ausrechnen; dort entscheidet
  `contrast-color()` im Stylesheet, und wo der Browser das nicht kennt, springt
  eine Berechnung auf der gerenderten Fläche ein — im Frontend wie im Editor.
* Fragen ließen sich über die Oberfläche nicht löschen. Beide Papierkörbe
  hingen an `window.confirm()`, das in eingebetteten Ansichten unterdrückt wird
  und dann sofort „abgebrochen" meldet — der Klick tat schlicht nichts. Die
  Rückfrage ist entfernt; zurückgenommen wird wie bei Gutenberg-Blöcken mit ⌘Z.
* Schriftart und Textgröße kommen jetzt aus dem Theme. Die Größen für Text,
  Buttons und Beschreibung haben keinen eigenen Standard mehr; erst ein
  gesetzter Wert überschreibt das Theme, und der Regler lässt sich auf
  „Theme-Standard" zurücksetzen. Bisher erzwang der Block 18/16/14 px.
  **Hinweis:** Formulare, die diese Größen nie angefasst haben, übernehmen damit
  die Schriftgrößen des Themes.
* Die Optionen einer Auswahl sind `<label>`-Elemente, und Themes geben
  Formular-Labels gern eine eigene, kleinere Größe. Sie stehen jetzt wieder auf
  der normalen Textgröße, weil dort Inhalt steht und kein Feld-Titel.
* Das Suchfeld folgt derselben Textgrößen-Einstellung wie die übrigen Eingaben.
* Texte werden jetzt direkt auf der Leinwand bearbeitet statt über Felder in der
  Seitenleiste: der Platzhalter des Suchfeldes, die Beschriftungen von „Weiter",
  „Zurück" und „Absenden" sowie der Datenschutz-Hinweis samt Link. In der
  Seitenleiste bleiben nur die Texte, die auf der Leinwand nicht zu sehen sind
  (Danke-Nachricht, Text ohne Treffer, Fehlermeldung) — und alle Zahlen.
  Geblättert wird über die Pfeile in der Block-Werkzeugleiste; die Buttons auf
  der Leinwand sind jetzt Beschriftungen, keine Navigation.
* Editor und Frontend teilen sich ein Stylesheet. Das Aussehen der Komponenten
  stand bisher doppelt im Code — einmal in `assets/css/frontend.css`, die nur
  vorn eingereiht wurde, und in Teilen nachgebaut in `editor.scss`. Beide
  Fassungen liefen auseinander, die Vorschau zeigte etwas anderes als die Seite.
  Alles liegt jetzt in `src/style.scss`, die WordPress über `block.json` in der
  Leinwand **und** vorn lädt; in `editor.scss` bleibt nur noch Editor-Eigenes.
  Unterschiede laufen ausschließlich über die Tokens `--mmwpmfs-cf-*`.
* Die Fortschrittsleiste hält jetzt auch im Editor die eingestellte Kartenbreite
  und steht bündig über der Karte. Vorn tat sie das schon, in der Vorschau lief
  sie über die ganze Leinwand.
* Karte, Optionen und Buttons erklären ihr `box-sizing` selbst, statt sich auf
  den Reset des Themes zu verlassen. In der Editor-Leinwand fehlt der, wodurch
  die Karte ihre Max-Breite ohne das Padding rechnete und 64 px breiter wurde
  als eingestellt.
* Dabei behoben: die Fragen-Beschreibung war vorn ungestylt und übernahm die
  Absatzregeln des Themes, während der Editor sie formatierte. Sie sieht jetzt
  an beiden Stellen gleich aus.
* Die Editor-Vorschau folgt jetzt dem Geräteschalter. Bisher blieb sie für alle
  responsiven Einstellungen auf Desktop stehen, auch wenn oben Mobil gewählt war.
* „Card Max-Breite" ist mobil ein Prozentwert, sonst eine Pixelbreite. Der
  Editor rechnete überall mit Pixeln, wodurch die Karte in der Mobil-Vorschau
  auf 100 px zusammenfiel; der Schieberegler konnte den mobilen Standard von 100
  zudem gar nicht darstellen. Beide Stellen kennen die Einheit jetzt, und sie
  steht am Feld.
* Farben orientieren sich jetzt am Theme: Akzent, Text, Hintergrund und Rahmen
  kommen aus dessen Palette, und die Highlights — Auswahl, Fokus-Ring,
  Button-Hover — werden daraus abgeleitet statt fest verdrahtet zu sein. Im Block
  gesetzte Farben haben weiterhin Vorrang.

= 1.0.2 =
* Plugin-Symbol und -Banner werden jetzt an WordPress gemeldet und erscheinen in der Plugin-Liste und im „Details ansehen"-Dialog. Vorläufige Grafiken, bis endgültiges Material vorliegt.
* Der geteilte Update-Code trägt eine neue Versionsnummer. Ohne sie hätte die älteste installierte Kopie das Verhalten aller Plugins der Familie bestimmt.

= 1.0.1 =
* Beim Löschen des Plugins werden jetzt die eigenen Tabellen und Einstellungen entfernt. Bisher blieben Formulare, Einsendungen und Optionen dauerhaft in der Datenbank zurück.
* Im Netzwerkbetrieb wird pro Site aufgeräumt, nicht nur auf der aktuellen.

= 1.0.0 - 2025-11-21 =
* Umbenannt auf das Präfix der WPMFS-Familie: Plugin-Slug, Text Domain, Block
  (`mm-wpmfs/card-form`), REST-Namespace (`mm-wpmfs-card-forms/v1`), Optionen
  und Datenbanktabellen. Bestehende Entwicklungsdaten werden nicht migriert.
* Editor-Übersetzungen greifen wieder: sie hingen an einem Script-Handle, das
  nie eingereiht wurde.
* Blöcke ohne gesetzte Block-ID bekommen wieder eine gültige Wrapper-Klasse.
* Block-Kategorie „Mobile First" wird nicht mehr doppelt registriert.
* Initial Release
* Card-basiertes Formular-System
* 5 Basis-Fragetypen
* Responsive Controls
* Theme-Integration
* Conditional Logic
* Gutenberg Block

== Upgrade Notice ==

= 2.6.0 =
Bestehende Formulare ändern sich nicht. Neu für Entwickler: Ein anderes Plugin kann Antworten annehmen, ohne dass Card Forms sie speichert. Wer von 2.5.2 oder älter kommt: Webhook-Adressen erneuern, siehe 2.5.3.

= 2.5.3 =
Sicherheitsupdate, bitte zeitnah einspielen. Webhook-Adressen in Formularen waren ohne Anmeldung lesbar (1.2.0 bis 2.5.2). Danach die Adressen beim Empfänger (Make, Zapier, n8n …) neu erzeugen und im Formular eintragen.

= 2.5.2 =
Für Websites mit Hummingbird oder einem anderen Plugin, das Skripte zusammenfasst: Die Texte im Formular erscheinen wieder deutsch.

= 2.5.0 =
Die Team-Mail verlinkt die einzelne Einsendung statt der Liste. Für WP Immo Connect: Vertrag 2.2 sagt je Formular, ob Team-Mail und Bestätigung hinausgehen.

= 2.3.0 =
Für Seiten mit WP Immo Connect: Der Editor zeigt, welche Fragen und Antworten Connect nutzt, und fragt vor riskanten Änderungen nach. Die Listen-Eingabe zeigt die Werte der Antworten jetzt mit an („Beschriftung|wert“).

= 2.2.0 =
Farben kommen aus Astra bzw. der Theme-Palette und folgen dem Darkmode. „Zurück“ ist nicht mehr akzentfarben. Wer eigenes CSS auf --mmwpmfs-cf-* an :root gesetzt hat, setzt es künftig am Formular (.mm-wpmfs-card-forms__wrapper).

= 2.1.0 =
Kam die Seite von 1.x: Formulare von vor 2.0 senden Benachrichtigungen an die Admin-Adresse. Der neue Hinweis im Backend zeigt, welche, und schaltet sie auf Wunsch aus. Dazu Härtung von Rate-Limits, Bestätigungsmails und Uploads.

= 2.0.0 =
Großes Update. Webhook ist jetzt eingebaut: Nach dem Update auch „Card Forms Webhook & AI“ auf 1.2.0 aktualisieren, danach kann es gelöscht werden; Secret und Protokoll bleiben. „Card Forms Pro“ kann gelöscht werden.

= 1.0.2 =
Bringt Symbole und Banner mit. Damit sie überall greifen, sollten alle Plugins der Familie aktualisiert werden.

= 1.0.1 =
Beim **Löschen** des Plugins werden Formulare und Einsendungen jetzt mit entfernt. Wer die Daten behalten will, deaktiviert das Plugin, statt es zu löschen.

= 1.0.0 =
Initial release of Card Forms.


