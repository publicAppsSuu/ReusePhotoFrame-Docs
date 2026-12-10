---
title: Bedienungsanleitung
lang: de
---

[日本語](../../manual/) · [English](../../en/manual/) · **Deutsch** · [Français](../../fr/manual/) · [Español](../../es/manual/) · [Italiano](../../it/manual/) · [Português](../../pt/manual/)

# ReusePhotoFrame Bedienungsanleitung
{: id="reusephotoframe-bedienungsanleitung"}

- Gilt für: App 0.3.0 (in Entwicklung)
- Last Update: 2026-12-10
- Bildschirmfotos: auf einem Tablet mit Android 9 aufgenommen (eines auf einem Tablet mit Android 4.3), Gerätesprache Deutsch. Farben und Formen unterscheiden sich je nach Android-Version und Modell leicht. Die gezeigten Fotos und Ordner („Samples“, „Mountains“, „Sea“, „Flowers“, `nas/photos`, `frame`) wurden für diese Anleitung erfunden. Bei Zeilen mit leerem Ordnernamen wurden die Ordnernamen des Gerätebesitzers entfernt
- Dies ist eine Übersetzung der japanischen Anleitung. Bei Abweichungen gilt die japanische Fassung

So verwenden Sie die App, die **ein nicht mehr genutztes Android-Tablet als digitalen Bilderrahmen weiterverwendet**.
Sie richtet sich an den Besitzer des Geräts (die Person, die festlegt, wo die Fotos liegen und wo das Gerät steht).

> **Die App ist noch in Entwicklung und kann erst einen Teil des Geplanten.** Derzeit wählen Sie die Fotospeicherorte (die Ordner für die Diashow; beliebig viele), die Reihenfolge, die Anzeigedauer und den Fotoübergang, und die App zeigt diese Fotos und Videos als Diashow.
> Auch Fotos und Videos in freigegebenen Ordnern eines NAS können in der Diashow erscheinen (§4, §5).
> Der Timer hält die Diashow zu festgelegten Zeiten an und schaltet zur Startzeit den Bildschirm ein, um sie wieder zu zeigen. Wird das Gerät in einem Startzeitfenster eingeschaltet, erscheint die Diashow ebenfalls (§5).
> Die heutigen Termine (Termine und Jahrestage in Google Kalender) können oben rechts auf den Fotos angezeigt werden („Heutige Termine“ in §5).

## Inhalt
{: id="inhalt"}

1. [Geeignete Geräte](#1-geeignete-geräte)
2. [Die App installieren](#2-die-app-installieren)
3. [Die App öffnen und der Einstellungsbildschirm](#3-die-app-öffnen-und-der-einstellungsbildschirm)
4. [Fotospeicherorte auswählen](#4-fotospeicherorte-auswählen)
5. [Diashow](#5-diashow)
6. [Fehlerbehebung](#6-fehlerbehebung)
7. [Fotos und persönliche Daten](#7-fotos-und-persönliche-daten)

## 1. Geeignete Geräte
{: id="1-geeignete-geräte"}

- Tablets und Smartphones mit **Android 4.3 oder höher**. Neuere Geräte funktionieren ebenfalls
- Die Version des Geräts finden Sie unter „Einstellungen“ → „Über das Telefon“ (der Name hängt vom Modell ab, z. B. „Über das Tablet“ oder „Geräteinformationen“) → „Android-Version“
- **Wie Ordner ausgewählt werden, unterscheidet sich je nach Android-Version etwas** (§4). Bis Android 10 werden alle Ordner des Geräts von Anfang an aufgelistet. Ab Android 11 fügen Sie zuerst mit „Ordner hinzufügen“ einen obersten Ordner hinzu
- **Die Bildschirme folgen der Sprache des Geräts** (Japanisch, Englisch, Deutsch, Französisch, Spanisch, Italienisch, Portugiesisch; bei jeder anderen Sprache Englisch). Die Sprache ändern Sie in den „Einstellungen“ des Geräts

### Fotos und Videos, die die Diashow zeigen kann
{: id="fotos-und-videos-die-die-diashow-zeigen-kann"}

| Art | Dateiformate |
|---|---|
| Fotos | jpg, jpeg, png, webp, bmp, gif (bei gif nur das erste Bild) |
| Videos | mp4, m4v, 3gp, webm |

- HEIC (das Fotoformat des iPhone) kann derzeit nicht angezeigt werden. Wandeln Sie es zuerst in jpg um
- Auch bei mp4 lassen sich Videos neuerer Smartphones (H.265 usw.) auf älteren Geräten eventuell nicht abspielen. Sie werden übersprungen und das nächste Element wird gezeigt
- Beschädigte oder unlesbare Fotos werden übersprungen und das nächste Element wird gezeigt

## 2. Die App installieren
{: id="2-die-app-installieren"}

Die App ist noch nicht im Store. Kopieren Sie die APK-Datei, die Sie vom Entwickler erhalten haben (`ReusePhotoFrame-<Version>.apk`), auf das Gerät und öffnen Sie sie zum Installieren (per USB vom Computer kopieren, per E-Mail erhalten usw.).

1. Erlauben Sie in den „Einstellungen“ des Geräts das Installieren von Apps außerhalb des Stores
   - Bis Android 7: „Einstellungen“ → „Sicherheit“ → „Unbekannte Herkunft“ einschalten
   - Ab Android 8: für die App, die die APK öffnet (z. B. eine Dateiverwaltung), „Dieser Quelle vertrauen“ einschalten
2. Öffnen Sie die APK-Datei und tippen Sie auf „Installieren“
3. „**ReusePhotoFrame**“ erscheint auf dem Startbildschirm oder in der App-Liste

Nach der Installation können Sie die Einstellung aus Schritt 1 wieder ausschalten.

**Wenn eine neue Version erscheint**, öffnen Sie die neue APK auf dieselbe Weise und tippen Sie auf „Installieren“. Sie wird über die vorherige Version installiert, und Ihre Einstellungen (gewählte Ordner, NAS, Timer usw.) bleiben erhalten.

- Wenn „App nicht installiert“ o. Ä. erscheint: Es ist eine Testversion vom Entwickler installiert. Deinstallieren Sie die App zuerst und installieren Sie dann (die Einstellungen gehen verloren; wählen Sie sie neu)
- **Eine aus dem Google Play Store installierte App und eine aus einer APK-Datei installierte App können einander nicht ersetzen** (sie sind mit unterschiedlichen Schlüsseln signiert). Um zur Store-Version oder zurück zur APK-Version zu wechseln, deinstallieren Sie die App zuerst und installieren Sie dann (die Einstellungen gehen verloren; wählen Sie sie neu)

## 3. Die App öffnen und der Einstellungsbildschirm
{: id="3-die-app-öffnen-und-der-einstellungsbildschirm"}

- **Beim ersten Öffnen der App** (solange noch kein Fotospeicherort gewählt ist) öffnet sich der **Einstellungsbildschirm**. Wählen Sie die Speicherorte und tippen Sie auf „Diashow starten“
- **Ab dem zweiten Mal startet die Diashow, sobald Sie die App öffnen** (§5). Zum Einstellungsbildschirm gelangen Sie, indem Sie auf den Diashow-Bildschirm tippen und im erscheinenden Menü „**Einstellungen**“ wählen

Der Einstellungsbildschirm sieht so aus (nachdem die Fotospeicherorte gewählt wurden).

<img src="images/settings.png" width="300" alt="Der Einstellungsbildschirm. Anzahl und Namen der Ordner in der Diashow, Anzahl der Fotos und Videos und 8 Schaltflächen">

- Wie Ordnernamen angezeigt werden, hängt von der Android-Version ab. **Bis Android 10 werden sie ab dem Anfang des Speichers angezeigt, z. B. `/storage/emulated/0/Pictures/Samples`.** Ab Android 11 werden sie ab dem hinzugefügten Ordner angezeigt, z. B. `Pictures/Samples`. Ein NAS wird als `\\nas\photos` angezeigt
- Auf Geräten mit Android 4.3 sehen die Schaltflächen und die Hintergrundfarbe etwas anders aus (Bild unten, beim ersten Öffnen)

<img src="images/settings-android43.png" width="400" alt="Der Einstellungsbildschirm auf einem Gerät mit Android 4.3 beim ersten Öffnen der App">

| Anzeige | Bedeutung |
|---|---|
| Es wurde noch kein Fotospeicherort ausgewählt | Die App wurde zum ersten Mal geöffnet. Tippen Sie auf „Fotospeicherorte auswählen“ (§4) |
| Ordner in der Diashow: N | Die Anzahl der Ordner, die Sie in §4 markiert haben. Darunter stehen die Namen der ersten 3 (die übrigen als „N weitere“). Ordner unter einem markierten Ordner werden hier nicht mitgezählt |
| Fotos und Videos werden gezählt… | Die App liest die Ordner. Auf älteren Geräten mit vielen Fotos dauert das etwas |
| Fotos: N · Videos: N | Die Anzahl der Fotos und Videos für die Diashow (einschließlich der Ordner unter den markierten Ordnern) |
| Es wurden keine Fotos oder Videos gefunden. Bitte wählen Sie die Speicherorte neu aus | Die markierten Ordner enthalten keine anzeigbaren Fotos oder Videos. Siehe §6 |
| „Reihenfolge: Zufällig“ | Die Reihenfolge, in der Fotos und Videos gezeigt werden. Tippen Sie darauf, um die Liste „Reihenfolge“ zu öffnen, und wählen Sie einen Eintrag (Tabelle unten) |
| „Anzeigedauer: 10 Sek.“ | Wie lange jedes Foto zu sehen ist. Tippen Sie darauf, um die Liste „Anzeigedauer“ zu öffnen, und wählen Sie 5 Sek., 10 Sek., 30 Sek., 1 Min., 5 Min. oder 10 Min. Standard ist 10 Sek. Videos werden unabhängig von der Anzeigedauer immer bis zum Ende abgespielt (§5) |
| „Übergang: Überblenden“ | Wie ein Foto zum nächsten wechselt. Tippen Sie darauf, um die Liste „Fotoübergang“ zu öffnen, und wählen Sie einen Eintrag (Tabelle unten). Standard ist Überblenden |
| „Timer: Aus“ | Tippen Sie darauf, um den **Timer-Bildschirm** zu öffnen. Wählen Sie für jeden Wochentag die Zeitfenster für die Diashow (eine Start- und eine Stoppzeit; bis zu 4 pro Tag) („Timer“ in §5). Ist der Timer in Gebrauch, steht hier „Timer: An“ |
| „Termine: Aus“ | Tippen Sie darauf; es erscheint „Heutige Termine auf den Fotos anzeigen?“. Wählen Sie „Nicht anzeigen“ oder „Heutige Termine anzeigen“. Beim Anzeigen wählen Sie auch, von welchem Google-Konto die Termine stammen („Heutige Termine“ in §5). Werden Termine angezeigt, steht hier „Termine: An (Kontoname)“ |
| „Diashow starten“ | Tippen Sie darauf, um die Diashow zu starten (§5). Erst möglich, wenn das Zählen fertig ist und mindestens ein Foto oder Video vorhanden ist |
| „Über diese App“ | Tippen Sie darauf, um App-Name und Version (z. B. „ReusePhotoFrame 0.3.0“) und eine Liste mit „Bedienungsanleitung“ und „Datenschutzerklärung“ zu sehen. Ein Eintrag öffnet die Seite des Dokuments (im Internet) im Browser des Geräts, in derselben Sprache wie die Bildschirme der App. Auf Geräten ohne App, die die Seite öffnen kann, erscheint „Es gibt keine App, die die Seite öffnen kann. Bitte öffnen Sie Folgendes im Browser eines anderen Geräts“ mit der Adresse der Seite. **Auf Geräten älter als Android 7.1 erscheint vor dem Öffnen „Der Browser dieses Geräts kann die Seite möglicherweise nicht öffnen (es erscheint etwa „Dies ist keine sichere Verbindung“). Ältere Android-Versionen können das Zertifikat der Seite nicht prüfen; es ist kein Fehler dieser App. Falls sie sich nicht öffnet, öffnen Sie bitte Folgendes im Browser eines Smartphones oder Computers“ mit der Adresse. „Öffnen“ öffnet den Browser** (§6) |

<img src="images/about.png" width="300" alt="Nach dem Tippen auf Über diese App. Der Titel zeigt ReusePhotoFrame 0.3.0, die Liste zeigt Bedienungsanleitung und Datenschutzerklärung">

Wählen Sie die Reihenfolge aus diesen 3. Standard ist Zufällig.

| Reihenfolge | Anordnung |
|---|---|
| Zufällig | Eine zufällige Reihenfolge. Nichts wiederholt sich, bis jedes Element einmal gezeigt wurde (eine Runde). Nach jeder Runde wird neu gemischt |
| Nach Aufnahmedatum | Das älteste Aufnahmedatum zuerst. Hat ein Foto kein Aufnahmedatum, wird das Dateidatum verwendet. Videos verwenden das Dateidatum |
| Nach Name | Nach Ordnern gruppiert, in der Reihenfolge der Ordnernamen. Innerhalb eines Ordners in der Reihenfolge der Dateinamen. Zahlen werden als Zahlen sortiert (IMG_2 vor IMG_10). Ordner in einem Ordner kommen nach den Fotos dieses Ordners. NAS-Fotos kommen nach den Fotos auf dem Gerät. Die Reihenfolge zwischen Speichern (intern und SD-Karte) und zwischen Ordnern, die ab Android 11 mit „Ordner hinzufügen“ hinzugefügt wurden, folgt eventuell nicht den Namen (jeweils bleibt die Gruppierung nach Ordnern erhalten) |

Wählen Sie den Fotoübergang aus diesen 6. Standard ist Überblenden.

| Übergang | Wie das Foto wechselt |
|---|---|
| Keiner | Das nächste Foto erscheint sofort |
| Überblenden | Das nächste Foto wird sanft über dem vorherigen eingeblendet |
| Schieben | Das nächste Foto kommt von rechts herein und schiebt das vorherige nach links hinaus |
| Zoom | Wechselt mit Überblenden und wird dann während der Anzeige langsam größer (die Ränder des Fotos werden etwas abgeschnitten) |
| Drehen | Das vorherige Foto dreht sich um und verschwindet, das nächste dreht sich von der Rückseite herein |
| Zufällig | Wählt bei jedem Wechsel eines von Überblenden, Schieben, Zoom und Drehen |

- Die Bewegung dauert weniger als eine Sekunde. **Beim Wechsel zu oder von einem Video gibt es keine Bewegung** (das Foto nach einem Video kommt aus einem schwarzen Bildschirm). Auch wenn nur ein Foto gezeigt wird, gibt es keine Bewegung
- Wenn Sie Nach Aufnahmedatum wählen, erscheint „Für die Sortierung nach Aufnahmedatum werden zuerst die Daten aus den Fotos gelesen, daher kann der Start der Diashow etwas dauern“. Da jedes Foto geöffnet wird, um das Aufnahmedatum zu lesen, kann auf älteren Geräten mit vielen Fotos lange „Fotos werden gelesen…“ zu sehen sein
- Reihenfolge, Anzeigedauer und Übergang gelten sofort (es gibt keine OK-Schaltfläche). Sie wirken in der Diashow, sobald Sie zu ihr zurückkehren
- Solange dieser Bildschirm geöffnet ist, schaltet sich der Bildschirm nicht aus (damit das Gerät als Bilderrahmen stehen bleiben kann)
- Die gewählten Speicherorte, Reihenfolge, Anzeigedauer, Übergang, Timer und Termine bleiben nach dem Schließen der App erhalten

## 4. Fotospeicherorte auswählen
{: id="4-fotospeicherorte-auswählen"}

Tippen Sie im Einstellungsbildschirm auf „**Fotospeicherorte auswählen**“ (ab dem zweiten Mal „**Fotospeicherorte ändern**“), um den **Ordnerbaum-Bildschirm** zu öffnen.
Ähnlich wie beim Auswählen der zu installierenden Funktionen bei einer Software auf dem Computer **markieren Sie die Ordner für die Diashow. Sie können beliebig viele wählen.**

Oben auf dem Bildschirm steht „Markieren Sie die Ordner für die Diashow. Die Ordner unter einem markierten Ordner werden ebenfalls angezeigt (auch später erstellte). Tippen Sie auf einen Namen, um ihn zu öffnen“.

```
  Fotospeicherorte auswählen
  ──────────────────────────
  − [▪] Gerätespeicher
      ＋ [ ] Alarms
      − [▪] DCIM
          ＋ [✓] Camera
          ＋ [ ] Screenshots
      ＋ [✓] Pictures
      ＋ [✓] \\nas\photos
  [ Ordner hinzufügen ] [ NAS hinzufügen ] [ Übernehmen ]
```

(„Ordner hinzufügen“ erscheint nur ab Android 11. „NAS hinzufügen“ erscheint in jeder Version)

Auf einem Gerät mit Android 9 wurde „Samples“ unter „Pictures“ markiert. „Mountains“, „Sea“ und „Flowers“ unter „Samples“ sind ebenfalls markiert, und „Pictures“ darüber ist teilweise markiert (ein kleines Quadrat innen).

<img src="images/tree.png" width="300" alt="Der Ordnerbaum-Bildschirm mit markiertem Ordner Samples">

### So markieren Sie Ordner
{: id="so-markieren-sie-ordner"}

| Aktion | Was passiert |
|---|---|
| Auf das Quadrat (Kontrollkästchen) tippen | Dieser Ordner und alle Ordner darunter werden markiert. Erneut tippen hebt alle Markierungen auf |
| Auf einen Ordnernamen tippen | Öffnet oder schließt die Ordner darunter („＋“ = lässt sich öffnen, „−“ = ist geöffnet) |
| Auf „**Übernehmen**“ tippen | Behält die gewählten Ordner und kehrt zum Einstellungsbildschirm zurück |
| Zurück-Taste | Kehrt ohne Änderung zum Einstellungsbildschirm zurück |

Es gibt 3 Arten von Markierungen.

| Aussehen | Bedeutung |
|---|---|
| [✓] Häkchen | Dieser Ordner und alle Ordner darunter werden in der Diashow gezeigt |
| [ ] Leer | Weder dieser Ordner noch die Ordner darunter werden gezeigt |
| [▪] Kleines Quadrat innen | Nur einige der Ordner darunter werden gezeigt |

- **Ordner, die Sie später unter einem markierten Ordner erstellen, werden ebenfalls gezeigt.** Ist zum Beispiel „Reisen“ markiert und Sie erstellen später darin „2027“ mit Fotos, werden auch diese gezeigt. Heben Sie die Markierung der Ordner darunter auf, die Sie nicht zeigen möchten (später erstellte Ordner werden gezeigt, bis Sie die Markierung aufheben)
- Ordner, deren Name mit „.“ beginnt (z. B. `.thumbnails`, wo Vorschaubilder liegen), erscheinen nicht im Baum und nicht in der Diashow
- Ordner lassen sich bis zu 8 Ebenen unterhalb der obersten Ebene öffnen

### Unter Android 4.3 bis 10
{: id="unter-android-43-bis-10"}

1. Unter Android 6.0 bis 10 werden Sie vor dem Öffnen des Baums gefragt: „**Zugriff auf Fotos und Medien erlauben?**“ (der Wortlaut hängt vom Modell ab). **Tippen Sie auf „Zulassen“**

   <img src="images/permission.png" width="400" alt="Die Abfrage, ob der Zugriff auf Fotos erlaubt wird (Android 9)">

   - Wenn Sie es nicht erlauben, erscheint „Ohne Berechtigung zum Lesen von Fotos können die Ordner auf diesem Gerät nicht gelesen werden. Freigegebene Ordner auf einem NAS können Sie trotzdem hinzufügen“, und der Baum öffnet sich ohne Gerätordner. Wenn Sie nur ein NAS verwenden, müssen Sie es nicht erlauben. Um die Ordner des Geräts zu verwenden, siehe §6
   - Unter Android 4.3 bis 5.1 werden Sie nicht gefragt (es wurde bei der Installation festgelegt)
2. Oben im Baum erscheint „**Gerätespeicher**“. Ist eine SD-Karte vorhanden, erscheint auch „**SD-Karte usw. (/storage/…)**“
3. Markieren Sie die Ordner für die Diashow und tippen Sie auf „**Übernehmen**“

### Ab Android 11
{: id="ab-android-11"}

Ab Android 11 dürfen Apps nicht frei in das Gerät schauen. Deshalb **fügen Sie zuerst einen obersten Ordner hinzu und wählen dann die Ordner darunter im Baum.**

1. Zunächst steht dort „Fügen Sie mit „Ordner hinzufügen“ oder „NAS hinzufügen“ einen Ordner mit Fotos hinzu“. Tippen Sie auf „**Ordner hinzufügen**“ (für ein NAS siehe „Einen freigegebenen Ordner auf einem NAS hinzufügen“ unten)
2. Der Dateibildschirm von Android öffnet sich (er sieht je nach Modell und Version anders aus). Wählen Sie im Menü oben links (≡) den internen Speicher oder die SD-Karte
3. Öffnen Sie den Ordner, der der oberste Ordner werden soll (z. B. `DCIM` oder `Pictures`), und tippen Sie unten auf „**Diesen Ordner verwenden**“
4. Bei der Frage „ReusePhotoFrame Zugriff auf Dateien in ○○ erlauben?“ tippen Sie auf „**Zulassen**“
5. Zurück im Baum erscheint der hinzugefügte Ordner **bereits markiert**. Öffnen Sie die Ordner darunter und heben Sie die Markierung der Ordner auf, die Sie nicht zeigen möchten
6. Weitere oberste Ordner fügen Sie ebenso mit „Ordner hinzufügen“ hinzu (z. B. sowohl `DCIM` als auch `Pictures`)
7. Tippen Sie auf „**Übernehmen**“

- **Ordner oberhalb oder unterhalb eines bereits hinzugefügten Ordners können nicht hinzugefügt werden** (damit dieselben Fotos nicht doppelt erscheinen oder trotz aufgehobener Markierung gezeigt werden). Wenn Sie es versuchen, erscheint eine der folgenden Meldungen
  - Derselbe Ordner: „„Pictures“ wurde bereits hinzugefügt“
  - Ein Ordner in einem hinzugefügten Ordner: „„Pictures/Trip“ liegt im bereits hinzugefügten Ordner „Pictures“. Markieren Sie ihn stattdessen unter „Pictures““ → öffnen Sie „Pictures“ im Baum und markieren Sie „Trip“
  - Ein Ordner, der einen hinzugefügten Ordner enthält: „„Pictures“ enthält den bereits hinzugefügten Ordner „Pictures/Trip“. Entfernen Sie zuerst „Pictures/Trip“ durch langes Drücken und fügen Sie dann diesen hinzu“
- **Um einen obersten Ordner zu entfernen**, drücken Sie lange auf seinen Namen. Bei der Frage „„○○“ aus der Liste entfernen?“ tippen Sie auf „**Entfernen**“
- Ab Android 11 **können die oberste Ebene des internen Speichers und der Ordner „Download“ nicht als oberste Ordner verwendet werden** (eine Regel von Android). Fügen Sie stattdessen einen Ordner darunter hinzu
- Diese App kann **nur die hinzugefügten obersten Ordner (und die Ordner darunter)** lesen. Fotos in anderen Ordnern liest sie nicht

### Einen freigegebenen Ordner auf einem NAS hinzufügen
{: id="einen-freigegebenen-ordner-auf-einem-nas-hinzufügen"}

Auch Fotos in einem **freigegebenen Ordner** auf einem NAS (oder Computer) zu Hause lassen sich als Fotospeicherort hinzufügen. Das funktioniert in jeder Android-Version gleich. Gerät und NAS müssen mit **demselben WLAN (Heimnetz)** verbunden sein.

1. Tippen Sie im Baum-Bildschirm auf „**NAS hinzufügen**“
2. Geben Sie im Bildschirm „**Freigegebener Ordner auf dem NAS**“ 3 Dinge ein (wenn Sie den NAS-Namen nicht kennen, siehe „NAS im LAN suchen“ unten)

   <img src="images/nas.png" width="300" alt="Der Bildschirm Freigegebener Ordner auf dem NAS, mit eingegebenem freigegebenen Ordner nach smb:// und eingegebenem Benutzernamen. Darunter NAS im LAN suchen">

   - Das Feld nach „smb://“ (mit „z. B. nas/photos“): der NAS-Name (oder die IP-Adresse) und der Name des freigegebenen Ordners. **Vor dem Feld steht bereits `smb://`, Sie müssen `smb://` also nicht eingeben** (auch mit `smb://` wird die Angabe gelesen. Die Windows-Schreibweise `\\nas\photos` funktioniert ebenfalls). Um bei einem Ordner im freigegebenen Ordner zu beginnen, schreiben Sie weiter, z. B. `nas/photos/2024`
   - „Benutzername (für Gast leer lassen)“: der Benutzername für das NAS. Für einen Gast (einen freigegebenen Ordner, den jeder lesen kann) leer lassen. Gibt es eine Windows-Domäne, `Domäne\Benutzername`
   - „Passwort“: das Passwort dieses Benutzers
   - Japanische Tastaturen: Wird versehentlich ein „／“, „＼“, „￥“ oder „・“ in voller Breite als Trennzeichen eingegeben, erscheint unter dem Feld „Enthält ein „／“, „＼“, „￥“ oder „・“ in voller Breite. Falls Sie ein Trennzeichen meinten, verwenden Sie bitte ein normales „/“ (gehört es zum Ordnernamen, lassen Sie es so)“. Die App ändert es nicht (diese Zeichen dürfen in Ordnernamen vorkommen). Falls Sie ein Trennzeichen meinten, ersetzen Sie es durch das normale „/“

   **Wenn Sie den NAS-Namen nicht kennen**, geben Sie zuerst Benutzername und Passwort ein und tippen Sie auf „**NAS im LAN suchen**“.

   1. Es erscheint „NAS im LAN werden gesucht…“, und die App sucht NAS im selben WLAN (etwa 5 Sekunden)
   2. Wählen Sie das NAS aus der Liste „**Gefundene NAS**“ (ein NAS, das seinen Namen bekannt gibt, wird mit Namen angezeigt, andere mit IP-Adresse, z. B. `192.168.1.20`)
   3. Es erscheint „Freigegebene Ordner werden gelesen…“ und dann die Liste „**Freigegebene Ordner auf „nas“**“. Wählen Sie den freigegebenen Ordner mit den Fotos; er wird oben im Feld als `nas/photos` eingetragen
   4. Weiter mit „**Verbinden**“

   - Erscheint „Es wurde kein NAS gefunden. Bitte prüfen Sie, ob das NAS eingeschaltet ist und dieses Gerät im selben WLAN ist. Ein nicht gefundenes NAS können Sie trotzdem über seinen Namen oder seine Adresse verbinden“, prüfen Sie Stromversorgung des NAS und WLAN und tippen Sie erneut. Erscheint das NAS weiterhin nicht, geben Sie seinen Namen oder seine IP-Adresse von Hand ein
   - Erscheint „Die Liste der freigegebenen Ordner auf „nas“ konnte nicht gelesen werden. Geben Sie Benutzername und Passwort ein und suchen Sie erneut, oder geben Sie den Namen des freigegebenen Ordners im Feld nach dem Namen ein“, steht im Feld bereits `nas/`. Viele NAS verlangen Benutzername und Passwort, um ihre freigegebenen Ordner aufzulisten; geben Sie sie ein und suchen Sie erneut, oder schreiben Sie den Namen des freigegebenen Ordners nach `nas/` ins Feld
   - Erscheint „„nas“ hat keine freigegebenen Ordner zur Auswahl. Wenn Sie den Namen des freigegebenen Ordners kennen, geben Sie ihn im Feld nach dem Namen ein“, hat dieses Gerät keine freigegebenen Ordner zum Anzeigen (es ist vielleicht kein NAS, sondern z. B. ein Drucker oder Computer). Wählen Sie ein anderes NAS oder schreiben Sie den Namen des freigegebenen Ordners nach `nas/` ins Feld
3. Tippen Sie auf „**Verbinden**“. Es erscheint „Verbindung zum NAS wird hergestellt…“, und das NAS wird einmal zur Prüfung gelesen (das kann etwa 15 Sekunden dauern)
4. Lässt es sich lesen, erscheint es im Baum als `\\nas\photos`, **bereits markiert**. Öffnen Sie die Ordner darunter und heben Sie die Markierung der Ordner auf, die Sie nicht zeigen möchten (wie bei Gerätordnern)
5. Tippen Sie auf „**Übernehmen**“

- Das Öffnen von Ordnern auf dem NAS dauert einen Moment, da vom NAS gelesen wird (während des Lesens steht „…“ statt „＋“)
- Ist das NAS nicht erreichbar, steht nach seinem Namen „(nicht erreichbar)“. Schalten Sie das NAS ein und tippen Sie auf den Namen, um es erneut zu lesen
- **Wenn Sie Benutzername oder Passwort ändern**, drücken Sie lange auf den NAS-Namen und wählen Sie „**Benutzername und Passwort ändern**“. Der Ort des freigegebenen Ordners lässt sich nicht ändern; dazu „**Entfernen**“ und neu hinzufügen
- Ein freigegebener Ordner oberhalb oder unterhalb eines hinzugefügten NAS (z. B. `nas/photos/2024` nach `nas/photos`) kann nicht hinzugefügt werden. Sie erhalten dieselben Meldungen wie bei Gerätordnern (z. B. „„`\\nas\photos`“ wurde bereits hinzugefügt“)
- Lesbar ist ein NAS, das SMB1, SMB 2.0.2 oder 2.1 spricht (übliche Heim-NAS, freigegebene Windows-Ordner, Samba). Ein NAS, das nur SMB3 annimmt, kann nicht gelesen werden

Meldungen, wenn etwas nicht klappt.

| Anzeige | Was tun |
|---|---|
| Die Angabe des freigegebenen Ordners ist nicht lesbar. Bitte geben Sie sie als Gerätename/freigegebener Ordner ein (z. B. nas/photos) | Es wurde nur der NAS-Name ohne Namen des freigegebenen Ordners eingegeben (z. B. `nas`). Geben Sie auch den Namen des freigegebenen Ordners ein. „**Bearbeiten**“ kehrt mit Ihrer Eingabe zurück |
| Keine Verbindung zu „`\\nas\photos`“. Bitte prüfen Sie den Namen des freigegebenen Ordners, Benutzername und Passwort sowie die Stromversorgung des NAS und das WLAN | Ein Tippfehler im Namen, ein falsches Passwort, das NAS ist aus oder das Gerät ist in einem anderen WLAN. Prüfen Sie, ob ein Computer denselben Namen öffnen kann, und tippen Sie auf „Bearbeiten“ |

**Zum Passwort**: Das eingegebene Passwort wird in dieser App gespeichert (an einem Ort, den andere Apps nicht lesen können). Es ist jedoch nicht verschlüsselt (ältere Android-Versionen haben keinen sicheren Ort für Schlüssel). **Wir empfehlen, auf dem NAS einen Benutzer anzulegen, der den Foto-Ordner nur lesen darf, und sich mit diesem anzumelden** (§7).

## 5. Diashow
{: id="5-diashow"}

Wenn Sie die App öffnen (beim ersten Mal, wenn Sie im Einstellungsbildschirm auf „**Diashow starten**“ tippen), füllen Fotos den Bildschirm und wechseln nach jeder Anzeigedauer zum nächsten (Standard 10 Sek.; zur Bewegung beim Wechsel siehe „Übergang“ in §3. Standard ist Überblenden). Ist ein Video an der Reihe, wird es direkt abgespielt.

- Um das Foto herum ist es schwarz. Das Seitenverhältnis bleibt erhalten (so groß, wie es auf den Bildschirm passt). Hochkant aufgenommene Fotos werden hochkant gezeigt
- Die Reihenfolge ist die im Einstellungsbildschirm gewählte (Standard Zufällig; §3). Nach einer Runde (jedes Foto einmal gezeigt) beginnt sie von vorn (bei Zufällig neu gemischt)
- **Später zu den Fotospeicherorten hinzugefügte Fotos erscheinen ab der nächsten Runde** (die Speicherorte werden nach jeder Runde neu gelesen)
- Während der Diashow schaltet sich der Bildschirm nicht aus. Die Leisten oben und unten (Uhr und „Zurück“-Taste) sind ausgeblendet. Wischen Sie vom Rand nach innen, um sie kurz anzuzeigen
  - Unter Android 4.3 erscheinen die Leisten beim Berühren des Bildschirms. Nach etwa 3 Sekunden verschwinden sie wieder
- **Tippen Sie auf den Bildschirm, um unten das Menü anzuzeigen** (es verschwindet nach etwa 5 Sekunden oder beim erneuten Tippen). Unter Android 4.3 zeigt das erste Tippen nur die Leisten; tippen Sie erneut

<img src="images/slideshow-menu.png" width="480" alt="Das Menü nach dem Tippen auf den Bildschirm während der Diashow (Gerät quer aufgestellt)">

| Menü | Was passiert |
|---|---|
| „**Einstellungen**“ | Öffnet den Einstellungsbildschirm. Nachdem Sie Speicherorte, Reihenfolge, Anzeigedauer oder Übergang geändert haben, kehren Sie mit „Diashow starten“ (oder „Zurück“) zur Diashow zurück |
| „**Diashow beenden**“ | Beendet die Diashow und schließt die App |

- Auch „Zurück“ schließt die App (sind die Leisten ausgeblendet, wischen Sie zuerst vom Rand, um sie anzuzeigen)
- Schalten Sie den Bildschirm mit der Ein-/Aus-Taste aus und wieder ein, **läuft die Diashow an derselben Stelle weiter**. Schließen und öffnen Sie die App erneut, beginnt sie von vorn (bei Zufällig neu gemischt). Auch wenn Sie im Einstellungsbildschirm Speicherorte oder Reihenfolge ändern, beginnt sie von vorn. Ändern Sie nur die Anzeigedauer, läuft sie an derselben Stelle weiter

### Videos
{: id="videos"}

- Videos **werden bis zum Ende abgespielt**, bevor es weitergeht (die Anzeigedauer schneidet sie nicht ab). Nach dem Ende bleibt das letzte Bild bis zum nächsten Foto stehen
- **Es gibt keinen Ton**
  - Ab Android 8.0 läuft Musik aus einer anderen App weiter. Bis Android 7.1 stoppt die Musik, wenn ein Video beginnt
- **Videos, die sich nicht abspielen lassen, werden übersprungen** (z. B. H.265-Videos neuer Smartphones auf älteren Geräten; §1). Videos, die nicht starten oder 20 Sekunden hängen, werden ebenfalls übersprungen
- Das Seitenverhältnis bleibt erhalten (so groß, wie es auf den Bildschirm passt, mit Schwarz drumherum)
- Gibt es in den Speicherorten nur ein Video, wird es wiederholt

### Fotos und Videos auf dem NAS
{: id="fotos-und-videos-auf-dem-nas"}

- Fotos auf einem in §4 hinzugefügten NAS werden wie Fotos in Gerätordnern gezeigt (gleiche Reihenfolge und Anzeigedauer). Da sie vom NAS gelesen werden, dauert das Lesen länger als bei Fotos auf dem Gerät. Das nächste Foto wird vorab gelesen, daher müssen Sie meist nicht warten
- **Videos auf dem NAS werden wie Videos auf dem Gerät abgespielt** (ohne Ton; danach das nächste Element). Sie werden während des Lesens vom NAS abgespielt und nicht auf das Gerät kopiert (kein Gerätespeicher wird belegt). Bei langsamem WLAN kann der Start einen Moment dauern. Kommt die Wiedergabe 20 Sekunden nicht voran, wird das Video übersprungen
- **Ist das NAS nicht mehr erreichbar** (NAS ausgeschaltet oder im Ruhezustand, WLAN getrennt), **werden die Fotos und Videos dieses NAS übersprungen, und die Diashow läuft nur mit den Fotos in Gerätordnern weiter**. Nach jeder Runde verbindet sich die App erneut mit dem NAS; sobald es erreichbar ist, werden seine Fotos und Videos wieder gezeigt
- Liegen die Fotos nur auf einem NAS und ist es nicht erreichbar, erscheint „Das NAS ist nicht erreichbar. Bitte prüfen Sie die Stromversorgung des NAS und das WLAN. Die Fotos erscheinen, sobald es erreichbar ist“. Die App verbindet sich jede Minute neu; sobald Sie das NAS einschalten, startet die Diashow von selbst

Angezeigte Meldungen.

| Anzeige | Bedeutung |
|---|---|
| Fotos werden gelesen… | Die Diashow hat gerade begonnen, die Speicherorte werden gelesen. Auf älteren Geräten mit vielen Fotos dauert das etwas |
| Es gibt keine Fotos oder Videos zum Anzeigen. Tippen Sie auf den Bildschirm und wählen Sie die Speicherorte unter „Einstellungen“ neu aus | In den Speicherorten gibt es keine Fotos oder Videos, oder keines lässt sich lesen (abspielen). Die App liest sie jede Minute neu; kommen die Fotos zurück (z. B. nach erneutem Einsetzen der SD-Karte), startet die Diashow von selbst. Siehe §6 |
| Das NAS ist nicht erreichbar. Bitte prüfen Sie die Stromversorgung des NAS und das WLAN. Die Fotos erscheinen, sobald es erreichbar ist | In Gerätordnern gibt es keine anzeigbaren Fotos oder Videos, und auch die NAS-Speicherorte lassen sich nicht lesen (NAS nicht erreichbar, ein Ordner auf dem NAS wurde umbenannt oder gelöscht, oder das NAS-Passwort wurde geändert). Die App verbindet sich jede Minute neu. Siehe §6 |
| Ordner können nicht geöffnet werden, da die Berechtigung zum Lesen von Fotos fehlt | Unter Android 6.0 bis 10 wurde die Berechtigung in den „Einstellungen“ des Geräts entzogen. Siehe §6 |
| Vom Timer angehalten. Zur Startzeit erscheinen die Fotos wieder | Es ist Stoppzeit des Timers, und der Bildschirm ist schwarz. Wird nur beim Tippen auf den Bildschirm zusammen mit dem Menü angezeigt („Timer“ unten) |

### Timer (zu festgelegten Zeiten anhalten und starten)
{: id="timer-zu-festgelegten-zeiten-anhalten-und-starten"}

Sie können die Diashow nachts oder während Ihrer Abwesenheit anhalten. Tippen Sie im Einstellungsbildschirm auf „**Timer: Aus**“, um den **Timer-Bildschirm** zu öffnen.

<img src="images/timer.png" width="300" alt="Der Timer-Bildschirm mit markiertem Timer verwenden und Werktagen mit zwei Zeitfenstern, 6:30–8:00 und 18:00–22:00. Da es ein HUAWEI-Gerät ist, wird die Schaltfläche zum Öffnen der Autostart-Einstellungen angezeigt">

Oben auf dem Bildschirm steht „Wählen Sie für jeden Wochentag die Zeitfenster, in denen die Diashow läuft. Tippen Sie auf ein Zeitfenster, um Start- und Stoppzeit zu wählen (bis zu 4 pro Tag). Zur Stoppzeit wird der Bildschirm schwarz und schaltet sich nach dem Bildschirm-Timeout des Geräts aus. Zur Startzeit schaltet sich der Bildschirm ein und die Fotos erscheinen wieder. Liegt die Stoppzeit vor der Startzeit, läuft die Diashow bis zu dieser Uhrzeit am nächsten Tag“.

| Aktion | Was passiert |
|---|---|
| „**Timer verwenden**“ markieren | Der Timer wirkt. Ohne Markierung wird die Diashow jederzeit gezeigt (standardmäßig nicht markiert) |
| Einen Wochentag markieren (Sonntag, Montag, Dienstag, Mittwoch, Donnerstag, Freitag, Samstag) | Nur an markierten Tagen startet die Diashow zur Startzeit. An nicht markierten Tagen bleibt sie den ganzen Tag angehalten |
| Die Zeitfenster rechts neben dem Tag („**7:00–22:00**“, bei zwei Zeitfenstern „**6:30–8:00, 18:00–22:00**“) | Tippen öffnet den **Zeitfenster-Bildschirm** dieses Tages (z. B. „Zeitfenster für Montag“) (unten). Standardmäßig startet jeder Tag um 7:00 und stoppt um 22:00 |

Im **Zeitfenster-Bildschirm** wählen Sie die Zeitfenster für die Diashow an diesem Tag und übernehmen dieselben Zeitfenster für andere Tage.

<img src="images/timer-day.png" width="300" alt="Der Zeitfenster-Bildschirm. Zwei Zeitfenster, 6:30–8:00 und 18:00–22:00, für Montag gewählt, und Werktage getippt, sodass Dienstag bis Freitag markiert sind">

Oben auf dem Bildschirm steht „Tippen Sie auf Start- und Stoppzeit, um sie zu wählen. Mit „Zeitfenster hinzufügen“ sind bis zu 4 pro Tag möglich“.

| Aktion | Was passiert |
|---|---|
| „**Start 6:30**“, „**Stopp 8:00**“ | Tippen öffnet die Zeitauswahl. Stellen Sie die Zeit ein (24-Stunden-Format) und tippen Sie auf „Fertig“ (bei neueren Versionen „OK“), um die Zeit auf diesem Bildschirm zu ändern. Schließen mit „Zurück“ oder durch Tippen außerhalb lässt die Zeit unverändert |
| „**Löschen**“ | Löscht dieses Zeitfenster. Nicht möglich, wenn es nur ein Zeitfenster gibt (um die Diashow an diesem Tag nicht zu zeigen, heben Sie im Timer-Bildschirm die Markierung des Tages auf) |
| „**Zeitfenster hinzufügen**“ | Fügt ein Zeitfenster hinzu (eine Stunde ab der Stoppzeit des am spätesten endenden Zeitfensters). Wählen Sie danach die Zeiten neu. **Bis zu 4 pro Tag**; bei 4 nicht mehr möglich |
| Tage unter „**Gleiche Zeitfenster verwenden am**“ markieren | Dieselben Zeitfenster gelten auch für die markierten Tage (deren bisherige Zeitfenster werden ersetzt. Nicht markierte Tage werden zu genutzten Tagen) |
| „**Werktage**“, „**Wochenende**“ | Markiert Werktage (Montag bis Freitag) oder das Wochenende (Samstag und Sonntag) gemeinsam. Sind alle markiert, hebt erneutes Tippen die Markierung gemeinsam auf |
| „**Speichern**“ | Übernimmt die Zeitfenster für diesen Tag und die markierten Tage und kehrt zum Timer-Bildschirm zurück |
| „**Abbrechen**“, „Zurück“ | Kehrt ohne Änderung zum Timer-Bildschirm zurück |

Zeitfenster werden nach Startzeit sortiert. Wird dasselbe Zeitfenster zweimal gewählt, werden sie zu einem zusammengefasst. Zeitfenster dürfen sich überschneiden (die Diashow läuft, solange eines davon gilt).

Solange der Zeitfenster-Bildschirm geöffnet ist, wechselt die App auch zur Startzeit nicht zur Diashow (damit die gerade gewählten Zeitfenster nicht verloren gehen). Kehren Sie mit „Speichern“ oder „Abbrechen“ zurück, wird die Diashow gezeigt, wenn gerade ein Startzeitfenster gilt. Lassen Sie den Bildschirm offen, startet die Diashow so lange nicht; kehren Sie also zurück, wenn Sie fertig sind.

Die Zeitauswahl (Android 9. Unter Android 4.3 werden die Zahlen nach oben und unten gedreht).

<img src="images/timer-picker.png" width="300" alt="Die Zeitauswahl">

- **Zum Beispiel nur morgens und abends anzeigen** (Bild oben): Stellen Sie im Zeitfenster-Bildschirm für Montag „Start 6:30“ und „Stopp 8:00“ ein, tippen Sie auf „Zeitfenster hinzufügen“ und stellen Sie das neue Zeitfenster auf „Start 18:00“ und „Stopp 22:00“. Tippen Sie auf „Werktage“ und dann auf „Speichern“, um dasselbe für Montag bis Freitag zu übernehmen. Von 8:00 bis 18:00 und von 22:00 bis 6:30 am nächsten Morgen bleibt sie angehalten
- **Liegt die Stoppzeit vor der Startzeit, reicht das Zeitfenster über Mitternacht.** Stellen Sie zum Beispiel Freitag auf „Start 18:00“ und „Stopp 1:00“, wird die Diashow bis Samstag 1:00 gezeigt. Sind Start- und Stoppzeit gleich, wird sie ab dieser Zeit 24 Stunden gezeigt
- Die gewählten Zeitfenster gelten, sobald Sie zur Diashow zurückkehren
- **Zur Stoppzeit hält die Diashow an, und der Bildschirm wird schwarz.** Danach schaltet sich der Bildschirm aus, wenn der **Bildschirm-Timeout (Ruhemodus)** unter „Einstellungen“ → „Display“ des Geräts (der Name hängt vom Modell ab) abgelaufen ist. Steht der Timeout auf „Nie“, bleibt der schwarze Bildschirm an. Stellen Sie 1 bis 30 Minuten ein
- Tippen Sie während des Anhaltens auf den Bildschirm, erscheinen das Menü und „Vom Timer angehalten. Zur Startzeit erscheinen die Fotos wieder“
- **Zur Startzeit (bei zwei oder mehr Zeitfenstern zu jeder Startzeit) schaltet sich der Bildschirm ein, auch wenn er aus war, und die Diashow wird gezeigt.** Auch wenn Sie die App mit „Diashow beenden“ geschlossen haben oder eine andere App verwenden, erscheint zur Startzeit der Diashow-Bildschirm. Ist der Bildschirm an, geht es an derselben Stelle weiter
- **Sie wird über dem Sperrbildschirm gezeigt.** Die Fotos sind ohne Entsperren zu sehen (auch mit PIN). Tippen Sie auf den Bildschirm und wählen Sie im Menü „Einstellungen“, werden Sie zum Entsperren aufgefordert
- **Wird das Gerät eingeschaltet (auch nach einem Stromausfall), wird die Diashow gezeigt, wenn gerade ein Startzeitfenster gilt** (über dem Sperrbildschirm). Gilt ein Stoppzeitfenster, wird sie nicht gezeigt; der Bildschirm schaltet sich zur nächsten Startzeit ein. Ist der Timer nicht in Gebrauch, wird sie beim Einschalten nicht gezeigt (öffnen Sie sie aus der App-Liste)
  - Ab Android 7.0 wird sie auf Geräten mit PIN auf dem Sperrbildschirm nach dem Einschalten erst gezeigt, wenn das Gerät einmal entsperrt wurde
  - Ab Android 10 wird sie nicht gezeigt, solange „Über anderen Apps einblenden“ (unten) nicht erlaubt ist (wenn erlaubt, schaltet sich der Bildschirm zur nächsten Startzeit ein)
  - **Bei manchen Modellen wie HUAWEI lässt die Energiesparfunktion des Geräts Apps beim Einschalten nicht starten.** Dann erscheint die Diashow beim Einschalten nicht, und **auch zur nächsten Startzeit schaltet sich der Bildschirm nicht ein** (bis die App einmal geöffnet wurde). Bei HUAWEI (Android 9) unter „Einstellungen“ → „Akku“ → „App-Start“ den Schalter für „ReusePhotoFrame“ ausschalten (es wird „Manuell verwalten“), im erscheinenden Dialog „Automatischer Start“ eingeschaltet lassen und „OK“ tippen. Gibt es auch bei anderen Modellen eine Einstellung wie „Autostart“ oder „Hintergrundstart“, erlauben Sie diese App
  - Je nach Modell kann es nach dem Einschalten etwa 2 Minuten dauern, bis die Diashow erscheint (etwa 1 Minute 40 Sekunden bei einem HUAWEI mit Android 9)
- **Damit sich der Bildschirm zur Startzeit einschaltet, muss in den Geräteeinstellungen einiges erlaubt werden** (ab Android 10). Fehlt etwas, zeigt der Timer-Bildschirm „Damit sich der Bildschirm zur Startzeit einschaltet, erlauben Sie bitte Folgendes in den Geräteeinstellungen (Tippen öffnet die Einstellungen)“ mit den Schaltflächen unten. Tippen Sie auf eine Schaltfläche, erlauben Sie diese App im sich öffnenden Bildschirm und kehren Sie mit „Zurück“ zum Timer-Bildschirm zurück; die Meldung verschwindet

  | Schaltfläche | Was erlaubt wird |
  |---|---|
  | „Über anderen Apps einblenden“ | Ab Android 10. Ohne dies öffnet sich der Bildschirm zur Startzeit nicht (auch wenn die App offen blieb und der Bildschirm ausging). Auch beim Einschalten des Geräts öffnet er sich nicht |
  | „Wecker und Erinnerungen“ | Ab Android 12. Die Diashow startet auch ohne, kann aber einige Minuten zu spät kommen |

- **Auf Geräten von HUAWEI, HONOR, Xiaomi, OPPO, realme, OnePlus und vivo zeigt der Timer-Bildschirm bei Gebrauch des Timers „Auf diesem Modell können Energiespareinstellungen verhindern, dass die Diashow nach einem Neustart erscheint und sich der Bildschirm zur Startzeit einschaltet. Erlauben Sie dieser App auf dem sich öffnenden Bildschirm den automatischen Start (bei HUAWEI unter „App-Start“ den Schalter dieser App ausschalten, „Automatischer Start“ eingeschaltet lassen und „OK“ tippen). Wenn Sie es bereits erlaubt haben, können Sie es so lassen“ mit der Schaltfläche „Autostart-Einstellungen öffnen“** (siehe „App-Start“ bei HUAWEI oben). Die Schaltfläche öffnet den Autostart-Bildschirm des Geräts (bei HUAWEI „App-Start“). Erlauben Sie diese App und kehren Sie mit „Zurück“ zum Timer-Bildschirm zurück. Lässt sich der Bildschirm auf Ihrem Modell nicht öffnen, öffnet sich stattdessen der Bildschirm „App-Info“ dieser App; suchen Sie dort einen Eintrag wie „Akku“
  - Die App kann nicht erkennen, ob Sie es erlaubt haben, daher **bleibt die Meldung auch nach dem Erlauben stehen**. Wenn Sie es erlaubt haben, können Sie es so lassen
  - Bei HUAWEI (Android 9) in der sich öffnenden Liste „App-Start“ den Schalter für „ReusePhotoFrame“ ausschalten (es wird „Manuell verwalten“), im erscheinenden Dialog „Automatischer Start“ eingeschaltet lassen und „OK“ tippen

- Ab Android 5.0 wird bei Gebrauch des Timers in der Statusleiste ein Weckersymbol angezeigt (die nächste Startzeit)
- Der Timer richtet sich nach der Uhr des Geräts. Prüfen Sie, ob Datum, Uhrzeit und Zeitzone des Geräts stimmen
- **Die App schaltet das Gerät selbst nicht aus oder ein** (Apps können das nicht). Das Gerät kann während des Anhaltens am Strom bleiben

### Heutige Termine (Google Kalender)
{: id="heutige-termine-google-kalender"}

**Die heutigen Termine, Jahrestage und Geburtstage aus Google Kalender können in einem halbtransparenten Feld oben rechts auf den Fotos angezeigt werden.** Standardmäßig werden sie nicht angezeigt.

1. Tippen Sie im Einstellungsbildschirm auf „**Termine: Aus**“ und wählen Sie „**Heutige Termine anzeigen**“
2. Ab Android 6.0 werden Sie um die Berechtigung zum Lesen des Kalenders gebeten. Tippen Sie auf „Zulassen“
3. „**Von welchem Google-Konto sollen Termine angezeigt werden?**“ erscheint mit einer Liste der Google-Konten auf diesem Gerät. **Tippen Sie einfach auf das Konto mit den Terminen, die Sie anzeigen möchten**
4. Um Termine eines Kontos anzuzeigen, das nicht in der Liste steht, tippen Sie am Ende der Liste auf „**Google-Konto hinzufügen (anmelden)**“. Der Android-Bildschirm „Konto hinzufügen“ öffnet sich; melden Sie sich dort bei Google an. Kehren Sie mit „Zurück“ zu diesem Bildschirm zurück, erscheint die Liste erneut

- Gibt es auf dem Gerät kein Google-Konto, erscheint „Auf diesem Gerät gibt es kein Google-Konto, das einen Kalender synchronisiert. Bitte melden Sie sich mit einem Google-Konto an. Warten Sie direkt nach der Anmeldung kurz, bis der Kalender synchronisiert ist, und wählen Sie dann erneut“. Tippen Sie auf „Google-Konto hinzufügen (anmelden)“ und melden Sie sich an
- **Direkt nach der Anmeldung kann es einige Minuten dauern, bis die Termine auf dem Gerät ankommen (synchronisiert sind).** Erscheint das Konto nicht in der Liste, warten Sie kurz, tippen Sie dann auf „Termine: Aus“ und wählen Sie erneut
- Gelesen werden die Termine, die über **die Synchronisierung des Google-Kontos auf dem Gerät** angekommen sind. Diese App liest sie nicht selbst aus dem Internet. Prüfen Sie unter „Einstellungen“ → „Konten“ des Geräts, ob die Synchronisierung von „Kalender“ für dieses Konto eingeschaltet ist
- **In Google Kalender hinzugefügte Termine kommen eventuell nicht von selbst auf dem Gerät an.** Bei älteren Tablets kann die automatische Synchronisierung aus sein oder lange stillstehen (auf den getesteten Geräten mit Android 4.3 und 9 kamen Termine erst nach manueller Synchronisierung an). Öffnen Sie „Einstellungen“ → „Konten“ → „Google“ → das Konto und tippen Sie auf „Jetzt synchronisieren“. Wenn Sie das Gerät als Bilderrahmen aufstellen, **schalten Sie die automatische Synchronisierung** unter „Einstellungen“ → „Konten“ **ein**
- Gezeigt werden nur die Kalender des gewählten Kontos, die in der App Google Kalender auf „anzeigen“ stehen. Um einen Kalender auszublenden, schalten Sie seine Anzeige in der Kalender-App aus

Das Feld oben rechts zeigt Einträge wie diese.

| Anzeige | Bedeutung |
|---|---|
| Ganztägig Geburtstag | Ein ganztägiger Termin (Jahrestage, Geburtstage usw.; jährliche Wiederholungen werden auch gezeigt). Steht ganz oben |
| 10:00 Zahnarzt | Ein Termin, der heute um 10:00 beginnt. Nach Beginn sortiert. **Beendete Termine verschwinden** |
| Bis 6:00 Nachtschicht | Ein Termin, der seit gestern läuft und heute um 6:00 endet |
| (Ohne Titel) | Ein Termin ohne Titel |
| 2 weitere | Bei vielen Terminen werden bis zu 5 gezeigt und der Rest nur als Anzahl |
| Termine können nicht angezeigt werden, da die Berechtigung zum Lesen des Kalenders fehlt | Ab Android 6.0 wurde die Berechtigung abgelehnt oder in den „Einstellungen“ des Geräts entzogen. Siehe §6 |

- Gezeigt werden **nur die heutigen Termine**. Wenn der Tag wechselt (nach Mitternacht), werden sie durch die des nächsten Tages ersetzt. Die App liest sie jede Minute neu; im Kalender hinzugefügte Termine erscheinen, sobald sie per Synchronisierung auf dem Gerät sind
- Gibt es heute keine Termine, wird das Feld nicht gezeigt
- Während der Timer die Diashow angehalten hat (schwarzer Bildschirm), werden sie nicht gezeigt
- **Wird die Diashow zur Startzeit des Timers über dem Sperrbildschirm gezeigt („Timer“ in §5), erscheinen auch die heutigen Termine über dem Sperrbildschirm.** Auch mit PIN auf dem Sperrbildschirm kann jeder vor dem Gerät die heutigen Termine sehen. Gibt es Termine, die niemand sehen soll, blenden Sie diesen Kalender in der App Google Kalender aus oder lassen Sie Termine nicht anzeigen
- Auf Modellen ohne Kalendersystem (Google-Apps), die den Bildschirm „Konto hinzufügen“ nicht öffnen können, erscheint „Dieses Gerät kann den Bildschirm zum Hinzufügen eines Google-Kontos nicht öffnen“

## 6. Fehlerbehebung
{: id="6-fehlerbehebung"}

| Was passiert ist | Was tun |
|---|---|
| „Es wurden keine Fotos oder Videos gefunden. Bitte wählen Sie die Speicherorte neu aus“ erscheint | Prüfen Sie, ob die markierten Ordner Fotos und Videos in einem anzeigbaren Format (§1) enthalten. Markieren Sie die Ordner, die welche enthalten |
| Nach dem Update des Geräts auf Android 11 heißt es „nicht gefunden“ | Die Ordnerauswahl bis Android 10 funktioniert ab 11 nicht mehr. Tippen Sie auf „Fotospeicherorte ändern“, fügen Sie die Ordner mit „Ordner hinzufügen“ neu hinzu und tippen Sie auf „Übernehmen“. Die bis Android 10 gewählten Ordner verschwinden dabei aus der Liste |
| Im Einstellungsbildschirm oder in der Diashow erscheint „Ordner können nicht geöffnet werden, da die Berechtigung zum Lesen von Fotos fehlt“ (Android 6.0 bis 10) | Die Berechtigung „Speicher“ dieser App wurde in den „Einstellungen“ des Geräts entzogen. Erlauben Sie sie wie in der nächsten Zeile erneut |
| „Ordner können nicht geöffnet werden, da die Berechtigung zum Lesen von Fotos fehlt“ oder „Ohne Berechtigung zum Lesen von Fotos können die Ordner auf diesem Gerät nicht gelesen werden. Freigegebene Ordner auf einem NAS können Sie trotzdem hinzufügen“ erscheint (Android 6.0 bis 10) | Tippen Sie erneut auf „Fotospeicherorte auswählen“ und dann auf „Zulassen“. Hatten Sie „Nicht mehr fragen“ gewählt, erlauben Sie „Speicher“ unter „Einstellungen“ → „Apps“ → „ReusePhotoFrame“ → „Berechtigungen“ |
| Der Baum zeigt „Der Gerätespeicher wurde nicht gefunden“ (Android 4.3 bis 10) | Der Gerätespeicher lässt sich nicht lesen. Ist das Gerät als „USB-Speicher“ mit einem Computer verbunden, trennen Sie es. Starten Sie das Gerät neu |
| Die SD-Karte erscheint nicht (Android 4.3 bis 10) | Bei manchen Modellen lässt sich der Ort der SD-Karte nicht ermitteln. Sie kann derzeit nicht gewählt werden; teilen Sie dem Entwickler bitte den Modellnamen mit |
| Tippen auf einen Ordnernamen lässt nur „＋“ verschwinden, und es erscheint nichts | In diesem Ordner gibt es keine weiteren Ordner (oder die Regeln des Geräts erlauben keinen Einblick). Enthält er Fotos, markieren Sie einfach diesen Ordner |
| Nach der Wahl von Nach Aufnahmedatum steht lange „Fotos werden gelesen…“ | Jedes Foto wird geöffnet, um das Aufnahmedatum zu lesen. Bei vielen Fotos dauert das auf älteren Geräten. Warten Sie, oder wählen Sie im Einstellungsbildschirm die Reihenfolge Zufällig oder Nach Name |
| Das Zählen dauert lange | Bei vielen Fotos dauert es auf älteren Geräten. Heben Sie die Markierung nicht gezeigter Ordner auf, dann geht es schneller (nicht markierte Ordner werden nicht gelesen) |
| „Diashow starten“ lässt sich nicht antippen | Warten Sie, bis die Fotos gezählt sind. Geht es danach immer noch nicht, gibt es in den Speicherorten keine Fotos oder Videos |
| Die Diashow zeigt „Es gibt keine Fotos oder Videos zum Anzeigen. Tippen Sie auf den Bildschirm und wählen Sie die Speicherorte unter „Einstellungen“ neu aus“ | Die Fotos und Videos wurden gelöscht, die SD-Karte entnommen, oder keines lässt sich lesen oder abspielen. Tippen Sie auf den Bildschirm, wählen Sie im Menü „Einstellungen“ und prüfen Sie die Anzahl der Fotos |
| Der Einstellungsbildschirm zeigt „Zählen nicht möglich, da das NAS nicht erreichbar ist. Bitte prüfen Sie die Stromversorgung des NAS und das WLAN“ | Die Fotos und Videos liegen nur auf einem NAS, und das NAS ist nicht erreichbar. Prüfen Sie Stromversorgung des NAS und WLAN und öffnen Sie den Einstellungsbildschirm erneut, um zu zählen (die Speicherorte müssen nicht neu gewählt werden) |
| Nach dem NAS-Namen steht „(nicht erreichbar)“ | Das NAS ist aus, das Gerät ist nicht im WLAN zu Hause, oder das NAS-Passwort wurde geändert. Prüfen Sie Strom und WLAN und tippen Sie auf den Namen (um neu zu lesen). Haben Sie das Passwort geändert, drücken Sie lange auf den Namen und wählen Sie „Benutzername und Passwort ändern“ |
| Die Diashow zeigt „Das NAS ist nicht erreichbar. Bitte prüfen Sie die Stromversorgung des NAS und das WLAN. Die Fotos erscheinen, sobald es erreichbar ist“ | Das NAS ist aus oder im Ruhezustand, oder das Gerät ist nicht im WLAN zu Hause. Sind Strom und WLAN in Ordnung, startet sie innerhalb einer Minute. **Erscheint die Meldung, obwohl Strom und WLAN in Ordnung sind**, wurde ein Speicherort-Ordner auf dem NAS umbenannt oder gelöscht, oder das NAS-Passwort wurde geändert. Tippen Sie auf den Bildschirm, wählen Sie „Einstellungen“ und wählen Sie die Speicherorte im Baum-Bildschirm neu (beim Passwort lange auf den NAS-Namen drücken und „Benutzername und Passwort ändern“ wählen; bei einem Ordner das NAS mit „Entfernen“ entfernen und neu hinzufügen) |
| NAS-Fotos erscheinen nicht mehr in der Diashow (nur die Fotos des Geräts) | Das NAS ist nicht erreichbar (wie in der Zeile darüber). Sobald es erreichbar ist, werden seine Fotos ab der nächsten Runde gezeigt |
| Bei einem NAS-Video wird der Bildschirm etwa 20 Sekunden schwarz, dann geht es weiter | Das Lesen vom NAS ist zu langsam, und die Wiedergabe startet nicht. Auf älteren Geräten im WLAN lassen sich große Videos (4K usw.) eventuell nicht rechtzeitig lesen. Verkleinern Sie sie (H.264-mp4 in Full HD oder kleiner) oder entfernen Sie sie aus den Speicherorten. Spielen Gerätvideos, NAS-Videos aber nicht, prüfen Sie auch, ob das NAS erreichbar ist (Zeilen darüber) |
| Manche Fotos werden nicht gezeigt | Beschädigte Fotos und Fotos in anderen Formaten (§1) werden übersprungen. Prüfen Sie, ob sie sich auf einem Computer öffnen lassen |
| Bei einem Video wird der Bildschirm etwa 20 Sekunden schwarz, dann geht es weiter | Es gibt ein Video, das nicht startet (oder hängt). Die App wartet 20 Sekunden und überspringt es. Sie versucht es jede Runde erneut, daher wird der Bildschirm jedes Mal schwarz. Wandeln Sie es in H.264-mp4 um oder entfernen Sie es aus den Speicherorten (§1) |
| Der Bildschirm geht nachts (nach der Stoppzeit des Timers) nicht aus | Prüfen Sie, ob der Bildschirm schwarz ist. Wenn ja, steht der Bildschirm-Timeout des Geräts auf „Nie“. Stellen Sie unter „Einstellungen“ → „Display“ 1 bis 30 Minuten ein („Timer“ in §5). Wenn nicht, prüfen Sie im Timer-Bildschirm, ob „Timer verwenden“ und der Tag markiert sind und die Uhrzeit des Geräts stimmt |
| Nach dem Einschalten erscheint die Diashow nicht, obwohl ein Startzeitfenster gilt | Warten Sie etwa 2 Minuten. Erscheint sie dann immer noch nicht, hält die Energiesparfunktion des Geräts sie auf (HUAWEI usw.). Tippen Sie im Timer-Bildschirm auf „Autostart-Einstellungen öffnen“ oder erlauben Sie unter „Einstellungen“ → „Akku“ → „App-Start“ o. Ä. den automatischen Start dieser App („Timer“ in §5). Bis dahin öffnen Sie die App nach dem Einschalten einmal; ab der nächsten Startzeit schaltet sich der Bildschirm dann ein |
| Morgens (zur Startzeit) erscheint die Diashow nicht | Ab Android 10 prüfen Sie, ob der Timer-Bildschirm „Damit sich der Bildschirm zur Startzeit einschaltet…“ zeigt, und tippen Sie gegebenenfalls auf die Schaltfläche, um es zu erlauben. Prüfen Sie im Timer-Bildschirm auch, ob „Timer verwenden“ und der Tag markiert sind und die Uhrzeit des Geräts stimmt |
| Nach der Wahl von „Heutige Termine anzeigen“ erscheinen die Kontoliste oder die Termine nicht | Prüfen Sie unter „Einstellungen“ → „Konten“ → „Google“, ob die Synchronisierung von „Kalender“ für dieses Konto eingeschaltet ist. Direkt nach der Anmeldung warten Sie einige Minuten und wählen erneut. Zeigt auch die Kalender-App die heutigen Termine nicht, steht die Synchronisierung des Geräts; öffnen Sie das Konto und tippen Sie auf „Jetzt synchronisieren“ („Heutige Termine“ in §5). Erscheinen die Termine in der Kalender-App, aber nicht hier, prüfen Sie, ob der Kalender in der Kalender-App auf „anzeigen“ steht |
| „Termine können nicht angezeigt werden, da die Berechtigung zum Lesen des Kalenders fehlt“ erscheint (ab Android 6.0) | Tippen Sie erneut auf „Termine: Aus“, wählen Sie „Heutige Termine anzeigen“ und tippen Sie auf „Zulassen“. Hatten Sie „Nicht mehr fragen“ gewählt, erlauben Sie „Kalender“ unter „Einstellungen“ → „Apps“ → „ReusePhotoFrame“ → „Berechtigungen“ |
| Auf einem älteren Gerät (Android 4.x) erscheinen keine Termine | Die Kalendersynchronisierung des Google-Kontos funktionierte auch auf einem Gerät mit Android 4.3 (2026-12-08). Ist die automatische Synchronisierung aber aus, kommen keine Termine an. Schalten Sie sie unter „Einstellungen“ → „Konten“ ein oder tippen Sie im Menü der Kalender-App auf „Aktualisieren“. Prüfen Sie, ob die heutigen Termine in der Kalender-App zu sehen sind |
| Bedienungsanleitung oder Datenschutzerklärung unter „Über diese App“ öffnen sich nicht und es erscheint z. B. „Dies ist keine sichere Verbindung“ (Geräte älter als Android 7.1) | Ältere Geräte können das Zertifikat der Website mit den Seiten (GitHub Pages) nicht prüfen (bestätigt mit Chrome auf einem Gerät mit Android 4.3 am 2026-12-09. Kein Fehler der App; siehe den Hinweis vor dem Öffnen). Öffnen Sie dieselben Seiten ([Bedienungsanleitung](https://publicappssuu.github.io/ReusePhotoFrame-Docs/de/manual/), [Datenschutzerklärung](https://publicappssuu.github.io/ReusePhotoFrame-Docs/de/privacy-policy/)) im Browser eines Smartphones oder Computers |
| Manche Videos werden nicht gezeigt | Videos, die das Gerät nicht abspielen kann, werden übersprungen (§1, §5). Ältere Geräte können Videos neuerer Smartphones (H.265 usw.) eventuell nicht abspielen. Wandeln Sie sie z. B. am Computer in H.264-mp4 um |

## 7. Fotos und persönliche Daten
{: id="7-fotos-und-persönliche-daten"}

Einzelheiten finden Sie in der [Datenschutzerklärung](https://publicappssuu.github.io/ReusePhotoFrame-Docs/de/privacy-policy/) (auch über „Über diese App“ im Einstellungsbildschirm erreichbar).

- Diese App **liest** Fotos und Videos **nur**. Sie ändert oder löscht sie nie
- Fotos und Videos werden nicht aus dem Gerät hinaus (ins Internet) gesendet
- Einstellungen wie die gewählten Speicherorte werden nicht in Android-Sicherungen aufgenommen (Cloud oder Übertragung auf ein neues Gerät). Wählen Sie sie auf einem neuen Gerät neu
- Benutzername und Passwort für das NAS werden in dieser App gespeichert (unverschlüsselt; §4). Melden Sie sich mit **einem NAS-Benutzer an, der die Fotos nur lesen darf**, können die Fotos auf dem NAS, selbst wenn die Zugangsdaten vom Gerät nach außen gelangen, nicht gelöscht oder geändert werden
- Die App spricht nur innerhalb des Heimnetzes mit dem NAS. Nichts wird ins Internet gesendet
- Die heutigen Termine werden aus dem Kalender des Geräts **nur gelesen** (Termine werden nie hinzugefügt oder gelöscht). Termine und Kontonamen werden nicht aus dem Gerät hinaus gesendet. Die Anmeldung bei Google erfolgt in den Bildschirmen von Android; diese App sieht das Passwort nie
- NAS-Videos werden über ein Relais in der App abgespielt. Das Relais **ist nur innerhalb dieses Geräts erreichbar**, sodass andere Apps nicht lesen können, was auf dem NAS liegt
