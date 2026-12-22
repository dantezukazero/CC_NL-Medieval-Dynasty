# Medieval Dynasty – Local Co-op & Split-Screen Mod

**[Download for Windows · Alpha 0.1.7](https://github.com/dantezukazero/CC_NL-Medieval-Dynasty/releases/download/alpha-v0.1.7/CC_NL-Medieval-Dynasty-Setup.exe)** · [English quick start](#english) · [Deutsche Anleitung](#deutsch) · [Release & SHA-256](https://github.com/dantezukazero/CC_NL-Medieval-Dynasty/releases/tag/alpha-v0.1.7)

**Couch co-op on one PC.** With CC_NL, two players share one Oxbow world in a single running instance of Medieval Dynasty. Connect two controllers and play in horizontal split-screen, each with your own character, camera and inventory.

**Lokaler Koop an einem PC.** Mit CC_NL spielt ihr zu zweit im horizontalen Splitscreen. Der Host spielt oben, der Gast unten. Beide haben einen eigenen Charakter, eine eigene Kamera und ein eigenes Inventar in derselben Oxbow-Welt.

**Windows x64 · Steam 2.7.0.5 · Build 26431490 · Oxbow**

> [!IMPORTANT]
> Dies ist eine inoffizielle Alpha. Beginnt mit einem **neuen Oxbow-Spielstand** und behaltet separate Sicherungen. Spielupdates können die Mod vorübergehend unbenutzbar machen.

![Startseite des Launchers mit Profil und zwei verbundenen Controllern](launcher.png)

<a id="deutsch"></a>
## Was ihr braucht

- Windows 10 oder 11 auf einem x64-PC und die installierte **Steam-Version 2.7.0.5** von Medieval Dynasty, Build **26431490**. Der Launcher prüft die Spiel-EXE vor dem Start.
- Die [.NET 10 Desktop Runtime für Windows x64](https://dotnet.microsoft.com/en-us/download/dotnet/10.0). Das Setup bietet bei Bedarf den Microsoft-Download an.
- Am einfachsten zwei XInput-Controller. Unter **Steuerung** seht ihr die Plätze und könnt Tasten testen.
- Internet für den ersten Download von UE4SS und für Updates. Die Mod bringt weder das Spiel noch UE4SS mit. Für die öffentlichen Downloads braucht ihr kein GitHub-Konto.

## Vom Download bis zur ersten gemeinsamen Partie

1. Beendet Medieval Dynasty. Öffnet **CC_NL-Medieval-Dynasty-Setup.exe** und installiert den Launcher für euer Windows-Konto. Die EXE hat keine Windows-Herausgebersignatur. Vergleicht den SHA-256-Wert mit der Release-Seite. Bei abweichendem Wert brecht die Installation ab.
2. Öffnet **CC_NL - Medieval Dynasty** im Startmenü. Kontrolliert unter **Einstellungen** den Steam-Spielordner und lasst die Grafik auf **Spielstandard**.
3. Klickt unter **Spielen** einmal auf **UE4SS laden**. Der Launcher lädt rund 40 MB direkt vom [UE4SS-Projekt](https://github.com/UE4SS-RE/RE-UE4SS/releases/tag/experimental) und prüft das Archiv. Alternativ könnt ihr das [passende ZIP](https://github.com/UE4SS-RE/RE-UE4SS/releases/download/experimental/zDEV-UE4SS_v3.0.1-1185-gdff435dd.zip) unverändert über **Einstellungen → ZIP wählen** einlesen.
4. Wählt **Koop starten** und lasst den Launcher offen. Startet im Spiel **Neues Spiel → Der Oxbow → Koop** als Host. Schließt die Charaktererstellung des Hosts ab und wartet, bis der Host in der Welt steht.
5. Öffnet als Host mit **Start** oder **Esc** die Pause und wählt **Lokaler Koop**. Erstellt den Gast unten. Mit der Standardbelegung öffnet **Y** die Namenseingabe.
6. Speichert einmal mit **beiden** Figuren in einem neuen Slot. Beim nächsten Mal ladet dieselbe Welt als **Koop-Host** und wählt wieder **Lokaler Koop**. Der gespeicherte Gast kehrt zurück.

## Bedienung

| Aktion | So geht es |
| --- | --- |
| Controller zuordnen | Standard ist Host auf Platz 0, Gast auf 1. Für ein Paar auf 1 und 2 die entsprechende Zuordnung unter **Steuerung** speichern. |
| Maus und Tastatur oben | Wählt 0 und 1. Der Gast braucht einen Controller auf Platz 1. Ein einzelnes Pad auf 0 steuert den Host. |
| Namen eingeben | Linker Stick wählt, **RB** schreibt, **LB** löscht, **A** bestätigt die ganze Eingabe und **B** bricht ab. Beim Speichern vor **A** den Namen prüfen. |
| Gemeinsam pausieren | **Start** auf einem der Controller hält die Welt an. Wer die Pause öffnet, bedient sie. **B** geht zurück. Karte und Inventar lassen die Zeit weiterlaufen. |
| Gast abmelden | Nach dem ersten gemeinsamen Speichern öffnet der Gast die Pause. **Gast abmelden** mit **A** wählen, loslassen und innerhalb von fünf Sekunden bestätigen. Anschließend kann der Host allein speichern. |
| Gegenseitigen Schaden ändern | Der Host kann **Friendly Fire** nach dem Beitritt in der Pause umschalten. Anfänglich ist es eingeschaltet. |
| Laden und beenden | Vorher speichern und das Menü des Hosts verwenden. Wartet nach dem Beenden, bis der Launcher den temporären Loader entfernt hat. |

## Spielstände sichern

Der Launcher legt die Spiele in einem eigenen Profil ab. Beim Start über CC_NL seht ihr deshalb eure normalen Steam-Spielstände nicht. Sichert nach Spielende den **ganzen Profilordner**, einschließlich `Saved\SaveGames\MDLocalCoop` mit den Spielerzuordnungen. Bei einer Wiederherstellung zuerst den aktuellen Stand separat sichern.

```text
%LOCALAPPDATA%\Programs\CC_NL\Medieval Dynasty\.local\steam-test-intro-CouchCoop
```

Bei anderen Profilnamen ändert sich der letzte Teil entsprechend. Bewahrt mehrere Speicherstände auf. Ein Gast-Ausstieg speichert die Welt nicht vollständig. Falls die Gastzuordnung unklar ist, den betroffenen Slot nicht überschreiben.

## Updates und Deinstallation

- **Updates → Nach Updates suchen → Update installieren → Launcher neu starten** aktualisiert Launcher und Mod gemeinsam. Der Launcher prüft dazu das signierte Manifest und den Datei-Hash. Nach einem Update könnt ihr hier auch zur vorherigen Version zurückkehren. Die automatische Suche ist in den Einstellungen abschaltbar.
- Der Launcher verwendet einen temporären Loader im Steam-Spielordner. Wartet nach Spielende, bis Steam wieder **Spielen** anzeigt. Falls der Launcher vorzeitig beendet wurde, öffnet ihn erneut und wählt nach Spielende **Loader entfernen**. Lasst unbekannte DLLs unverändert.
- Entfernt nach der Bereinigung **CC_NL · Medieval Dynasty** über die installierten Apps in Windows. Das Setup lässt `.local` mit Profilen, Sicherungen, Downloads, Versionskopien und Einstellungen bestehen. Sichert eure Spielstände, bevor ihr diese Daten selbst entfernt.

## Bekannte Grenzen der Alpha

- Getestet für zwei lokale Spieler im **Oxbow**, horizontal geteilt. Weitere Online-Mitspieler, das Tal, andere Spielversionen und Kombinationen mit anderen Mods sind nicht freigegeben.
- Für Sammelziele kann ein vollständiger Stapel bei einem Spieler nötig sein. Zwei Teilstapel werden nicht automatisch addiert. Der Gast muss seine Questmarkierung nach dem Beitritt eventuell erneut auswählen. Wer eine Belohnung erhält, hängt von der Aufgabe ab.
- Die Zuordnung von Nachtsicht, Gift und Alkohol wurde mit gezielten Effektproben geprüft. Vollständige Spielverläufe mit allen Tränken und Kombinationen stehen noch aus. Auch Fernschaden, weitere Jahreszeiten und einzelne Menüs brauchen mehr Spielzeit.
- Bei unsichtbarer Bildschirmtastatur mit **B** abbrechen und das Feld erneut öffnen. Die Suchfarben können im dichten Wald Leistung kosten. Beide Funktionen sind in den Einstellungen abschaltbar.
- Bei langen Questlisten können sich unten Aufgaben und Tastenhinweise überlagern. In einem früheren Test kam es beim erneuten Beitritt zum Absturz. Nach der Korrektur blieben die Wiederholungen stabil. Die genaue Ursache ist noch ungeklärt.
- Die Installation wurde in einem isolierten Ordner mit eigenem Windows-Registrierungseintrag auf dem Entwicklungs-PC geprüft. Ein Test auf einem frisch eingerichteten PC steht aus.
- Bei einer unbekannten Spiel-EXE stoppt der Launcher vor dem Start. Wartet auf ein kompatibles Update. Eine bereits vorhandene fremde `dwmapi.dll` wird nicht ersetzt.

[Fehler melden](https://github.com/dantezukazero/CC_NL-Medieval-Dynasty/issues) · Nennt die Versionsnummer, den betroffenen Bildschirm, die Controllerplätze und die Schritte bis zum Fehler. Bitte keine persönlichen Daten, vollständigen Logs, Spielstände oder Spieldateien öffentlich hochladen.

<a id="english"></a>
## English quick start

This unofficial alpha supports two local players in **Oxbow**. The launcher is in German. Use a fresh co-op save and keep separate backups. The Valley, additional online players and other game builds are unsupported.

1. Install the Steam game **2.7.0.5** (build **26431490**) on Windows x64, the [.NET 10 Desktop Runtime x64](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) and the [Windows installer](https://github.com/dantezukazero/CC_NL-Medieval-Dynasty/releases/download/alpha-v0.1.7/CC_NL-Medieval-Dynasty-Setup.exe). Check the release hashes. The setup and launcher do not have a Windows publisher signature.
2. Open **CC_NL - Medieval Dynasty** in the Start menu. Check both XInput controllers under **Steuerung**. The host uses slot 0 on top, the guest slot 1 below. Select **UE4SS laden** once, then **Koop starten**. Keep the launcher open.
3. Host an Oxbow co-op world. Finish the host character, enter the world and choose **Lokaler Koop** in the host pause menu. On the virtual keyboard, select with the left stick, type with **RB**, delete with **LB** and confirm with **A**.
4. Save once with both players present. On reload, host the same co-op save and choose **Lokaler Koop** again. Back up the entire profile shown above, including the `MDLocalCoop` directory.
5. Exit through the host menu and wait for cleanup. If interrupted, reopen the launcher after exiting and use **Loader entfernen**. Uninstall through Windows Apps. The `.local` folder with your profiles and cache stays in place.

CC_NL stands for Couch Co-op Native Launcher. This repository distributes the alpha builds and player guide. Medieval Dynasty and [UE4SS](https://github.com/UE4SS-RE/RE-UE4SS) are separate projects.
