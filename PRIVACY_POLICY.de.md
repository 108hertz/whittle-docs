# Datenschutzerklärung

**Gültig ab:** 30. Juli 2026

*Diese Übersetzung wird ausschließlich zur Erleichterung bereitgestellt. Bei Abweichungen von der [englischen Fassung](PRIVACY_POLICY.html) ist die englische Fassung maßgeblich.*

Whittle („die App“, „wir“) beruht auf einem einfachen Grundsatz: **Ihre Arbeit bleibt auf Ihrem Gerät.** Es gibt keine Konten, keine Cloud-Synchronisierung und keine eigenen Server, die jemals die von Ihnen erstellten Apps zu sehen bekommen.

Damit die App funktioniert, erheben wir eine geringe Menge **anonymer Nutzungs- und Absturzdaten**. Diese Erklärung legt genau dar, worum es sich dabei handelt, worum nicht und wer diese Daten erhält.

## Das Wichtigste in Kürze

| | |
|---|---|
| **Ihre Apps, deren Code und deren Daten** | Bleiben auf Ihrem Gerät. Wir erhalten sie nie. |
| **Anonyme Nutzungs- und Absturzdaten** | Werden über Google Firebase erhoben, damit wir sehen können, welche Bildschirme genutzt werden, und Abstürze beheben können. |
| **Konten, Namen, E-Mail-Adressen, Kontakte, Standort, Werbung** | Werden nicht erhoben. Keine Werbung, kein Verkauf von Daten, keine Profilbildung. |

## Was auf Ihrem Gerät bleibt

Alles, was Sie in Whittle erstellen – die Apps, die Sie erstellen oder importieren, deren Code (HTML, CSS, JavaScript), alle Daten, die diese Apps speichern, Ihre Bibliothek und Ihre Einstellungen –, wird **lokal im privaten Speicher der App** abgelegt. Wir sehen diese Inhalte nie, und sie werden nie hochgeladen.

Da Ihre Arbeit ausschließlich auf Ihrem Gerät gespeichert ist, gilt:

- Wenn Sie die App löschen, werden Ihre Apps und deren Daten gelöscht.
- Wir können Ihre Daten nicht für Sie wiederherstellen, da wir sie nie besessen haben.
- Um Ihre Arbeit auf ein anderes Gerät zu übertragen, exportieren oder teilen Sie sie selbst.

Die von Ihnen installierten Apps werden dem integrierten Viewer von Whittle durch einen **ausschließlich lokalen Vorschauserver innerhalb der App** (`127.0.0.1`) bereitgestellt. Dieser ist aus dem Internet nicht erreichbar und sendet keinerlei Daten nach außen.

## Was wir erheben

### Nutzungsanalyse (Google Analytics for Firebase)

Whittle verwendet Google Analytics for Firebase, um in aggregierter Form zu verstehen, wie die App genutzt wird – welche Bildschirme aufgerufen werden und ob eine neue Version etwas beeinträchtigt hat. Die Daten sind an eine zufällig generierte **App-Instanz-ID** gebunden, nicht an Ihre Person.

Erfasst werden:

- **Bildschirmaufrufe** – der Name des Bildschirms, den Sie aufrufen (zum Beispiel „Bibliothek“, „Erstellen“, „Einstellungen“). Ausschließlich Bildschirmnamen, niemals die Inhalte Ihrer Apps.
- **Benachrichtigungsereignisse** – wenn eine Kampagnenbenachrichtigung von uns empfangen oder geöffnet wird, zusammen mit dem Ziel innerhalb der App, auf das sie verweist.
- **Standard-Firebase-Ereignisse** – erstes Öffnen, App-Aktualisierungen, Sitzungsbeginn und Sitzungsdauer.
- **Geräte- und App-Kontext**, der vom Firebase SDK automatisch erhoben wird – Gerätemodell, Betriebssystemversion, App-Version, Sprache sowie ein ungefähres Land bzw. eine ungefähre Region, abgeleitet aus Ihrer IP-Adresse.

Wir setzen **keine** benutzerdefinierten Nutzereigenschaften und erheben keine Werbe-ID. Whittle fragt unter iOS nicht nach der Berechtigung für App Tracking Transparency, verfolgt Sie nicht über andere Apps oder Websites hinweg und zeigt keine Werbung an.

### Absturzberichte (Firebase Crashlytics)

Wenn Whittle abstürzt oder auf einen internen Fehler stößt, erstellt Crashlytics einen Bericht, damit wir das Problem beheben können. Ein solcher Bericht enthält den Stacktrace, die App- und Betriebssystemversion, den Gerätezustand zum Zeitpunkt des Absturzes, eine zufällig generierte Crashlytics-Installations-ID sowie die letzten von Whittle selbst geschriebenen Warn- und Fehlerprotokollzeilen als sogenannte Breadcrumbs.

Diese Breadcrumbs sind von Whittle verfasste Diagnosemeldungen, nicht Ihre Inhalte. Sie können jedoch die interne Kennung oder den Speicherpfad einer von Ihnen installierten App nennen oder eine Fehlermeldung wiedergeben, die vom JavaScript dieser App selbst erzeugt wurde. Wir laden niemals den Code der von Ihnen erstellten Apps, die von ihnen gespeicherten Daten oder die von Ihnen verfassten Prompts hoch.

### Push-Benachrichtigungen (Firebase Cloud Messaging)

Wenn Sie Benachrichtigungen zulassen, registriert sich Ihr Gerät bei Firebase Cloud Messaging und erhält von Google ein **Registrierungstoken**, damit wir gelegentlich Mitteilungen zur App versenden können. Das Token kennzeichnet eine Geräteinstallation, nicht eine Person; wir laden es auf keinen unserer Server hoch und bilden daraus keine Zielgruppen. Kampagnenbenachrichtigungen werden an alle (oder an ein breites Segment) gesendet, niemals an einzelne Personen.

Benachrichtigungen, die **von Ihnen erstellte Apps** planen, sind davon getrennt: Es handelt sich um lokale Erinnerungen, die vom Betriebssystem Ihres Geräts zugestellt werden. Dabei sind keine Server beteiligt, und nichts verlässt Ihr Gerät. Sie können die Benachrichtigungsberechtigung jederzeit in den Systemeinstellungen widerrufen.

### Deaktivierung

Derzeit gibt es in der App keinen Schalter, um die Analyse oder die Absturzberichte zu deaktivieren. Durch die Deinstallation von Whittle wird sämtliche Erhebung beendet. Wenn Sie möchten, dass mit Ihrer Installation verknüpfte Daten gelöscht werden, [kontaktieren Sie uns](#contact) – unter [Ihre Rechte](#your-rights) erfahren Sie, was wir mit pseudonymen Daten tun können und was nicht.

## Was wir niemals erheben

- Keinen Namen, keine E-Mail-Adresse, keine Telefonnummer und keinerlei Konto – es gibt keine Registrierung.
- Keine genauen Standortdaten, Kontakte, Fotos, Kalender- oder Mikrofondaten.
- Keine Inhalte der von Ihnen erstellten Apps, der von Ihnen verfassten Prompts oder der von Ihren Apps gespeicherten Daten.
- Keine Werbe-ID, kein App- oder websiteübergreifendes Tracking, keine Werbenetzwerke.
- Wir verkaufen oder teilen keine personenbezogenen Daten und verwenden Ihre Daten nicht zum Training von KI-Modellen.

## Andere Dienste und wann sie genutzt werden

### KI-Assistenten Ihrer Wahl

Whittle kann einen Prompt zur App-Erstellung an einen KI-Chat-Assistenten eines Drittanbieters übergeben, den Sie bereits nutzen (zum Beispiel ChatGPT, Claude, Gemini, Perplexity, Copilot oder Poe), und Sie das Ergebnis anschließend wieder einfügen lassen. Wenn Sie diesen Ablauf nutzen, werden der Prompt und jeglicher Code, den Sie teilen, **von Ihnen selbst über die App des jeweiligen Anbieters** an diesen Dienst gesendet, und zwar unter **dessen** Nutzungsbedingungen und Datenschutzerklärung. Wir betreiben oder kontrollieren diese Dienste nicht und erhalten nichts von ihnen.

### Feedback-Formular

„Feedback senden“ öffnet ein Google-Formular in Ihrem Browser. Alles, was Sie dort eingeben – einschließlich etwaiger Kontaktdaten, die Sie freiwillig angeben –, wird über Google Forms an uns übermittelt und unterliegt der Datenschutzerklärung von Google. Bitte geben Sie keine Passwörter oder API-Schlüssel an.

### Von Ihnen installierte Apps

Eine App, die Sie erstellen oder importieren, läuft in einer abgeschotteten Web-Ansicht (Sandbox) und kann eigene Netzwerkanfragen stellen, wenn ihr Code dies vorsieht. Whittle überwacht, vermittelt oder protokolliert diesen Datenverkehr nicht – kann aber auch nicht für ihn einstehen. Prüfen Sie Code von einer KI oder einem Dritten, bevor Sie ihn installieren.

### Übersicht

| Dienst | Wann er genutzt wird | Was er erhält |
|---|---|---|
| Google Analytics for Firebase | Immer, während die App läuft | Anonyme Nutzungsereignisse, Geräte-/App-Kontext, ungefähre Region aus der IP-Adresse |
| Firebase Crashlytics | Bei einem Absturz oder internen Fehler | Stacktrace, Gerätezustand, Breadcrumbs aus dem App-Protokoll, Installations-ID |
| Firebase Cloud Messaging | Wenn Sie Benachrichtigungen zulassen | Ein Registrierungstoken des Geräts |
| Google Forms | Nur wenn Sie Feedback senden | Alles, was Sie in das Formular schreiben |
| Externe KI-Assistenten | Nur wenn Sie den KI-Ablauf nutzen | Alles, was Sie selbst mit ihnen teilen |
| Google Play / Apple App Store | Installation und Aktualisierung der App | Unterliegt den eigenen Richtlinien von Google bzw. Apple |

## Wohin die Daten gehen und wie lange sie gespeichert werden

Analyse- und Absturzdaten werden von **Google LLC** als unserem Dienstleister auf der Infrastruktur von Google verarbeitet, die auch Server außerhalb Ihres Landes umfassen kann. Wie Google mit den Daten umgeht, ist in der [Firebase-Datenschutzdokumentation](https://firebase.google.com/support/privacy) und in der [Datenschutzerklärung von Google](https://policies.google.com/privacy) beschrieben.

- Analysedaten werden für den in unserem Firebase-Projekt festgelegten Zeitraum gespeichert, entsprechend der Standardaufbewahrungsdauer von Google für App-Instanz-Daten.
- Absturzberichte werden von Crashlytics etwa 90 Tage lang gespeichert.
- Aggregierte, nicht identifizierende Statistiken können länger aufbewahrt werden.

Wenn Sie sich im EWR oder im Vereinigten Königreich befinden, ist die Rechtsgrundlage für die Erhebung anonymer Nutzungs- und Absturzdaten unser **berechtigtes Interesse** daran, Whittle stabil zu halten und zu verbessern (Art. 6 Abs. 1 lit. f DSGVO).

## Ihre Rechte {#your-rights}

Je nach Ihrem Wohnort haben Sie möglicherweise das Recht auf Auskunft, Berichtigung und Löschung Ihrer personenbezogenen Daten sowie das Recht, der Verarbeitung zu widersprechen und Beschwerde bei Ihrer Datenschutzaufsichtsbehörde einzulegen.

Bitte beachten Sie, dass alle oben beschriebenen Daten **pseudonym** sind: Sie sind an eine zufällige Installationskennung gebunden, und wir haben keine Möglichkeit, sie mit Ihnen als Person in Verbindung zu bringen. Daher können wir „Ihre“ Datensätze in der Regel nicht allein anhand einer E-Mail-Adresse auffinden. Wenn Sie uns die Angaben zu Ihrer Installation mitteilen, tun wir, was wir können, und Sie können jegliche Erhebung jederzeit durch Deinstallation der App beenden.

## Datenschutz von Kindern

Whittle richtet sich nicht an Kinder unter 13 Jahren (bzw. unter dem entsprechenden Mindestalter an Ihrem Wohnort), und wir erheben wissentlich keine personenbezogenen Daten von ihnen. Wenn Sie der Ansicht sind, dass ein Kind uns personenbezogene Daten übermittelt hat, kontaktieren Sie uns, und wir löschen, was wir können.

## Änderungen dieser Erklärung

Wenn sich der Umgang von Whittle mit Daten ändert, aktualisieren wir diese Erklärung und ihr Gültigkeitsdatum, bevor die Änderung veröffentlicht wird. Wesentliche Änderungen werden zudem in den Versionshinweisen der App vermerkt.

## Kontakt {#contact}

Fragen zu dieser Erklärung oder ein Datenschutzanliegen: **1008hertz@gmail.com** oder über unsere [Support-Seite](SUPPORT.de.html).
