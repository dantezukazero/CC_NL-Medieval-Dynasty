# Medieval Dynasty – Local Co-op & Split-Screen Mod

**[Download for Windows · Alpha 0.1.13](https://github.com/dantezukazero/CC_NL-Medieval-Dynasty/releases/download/alpha-v0.1.13/CC_NL-Medieval-Dynasty-Setup.exe)** · [English quick start](#english) · [Deutsche Anleitung](#deutsch) · [Release & SHA-256](https://github.com/dantezukazero/CC_NL-Medieval-Dynasty/releases/tag/alpha-v0.1.13)

**Couch co-op on one PC.** With CC_NL, two players share one Oxbow world in a single running instance of Medieval Dynasty. Connect two controllers and play in horizontal split-screen, each with your own character, camera and inventory.

**Lokaler Koop an einem PC.** Mit CC_NL spielt ihr zu zweit im horizontalen Splitscreen. Der Host spielt oben, der Gast unten. Beide haben einen eigenen Charakter, eine eigene Kamera und ein eigenes Inventar in derselben Oxbow-Welt.

**Windows x64 · Steam 2.7.0.5 · Build 26431490 · Oxbow · English / Deutsch**

> [!IMPORTANT]
> This unofficial alpha uses separate profiles. Start a **new Oxbow save** and keep backups. Game updates may temporarily prevent the mod from running.
>
> Dies ist eine inoffizielle Alpha. Beginnt mit einem **neuen Oxbow-Spielstand** und behaltet separate Sicherungen. Spielupdates können die Mod vorübergehend unbenutzbar machen.

![CC_NL 0.1.13 with the language menu in the top right and two connected controllers](launcher.png)

<a id="deutsch"></a>
## Deutsche Anleitung

**Ihr nutzt schon eine öffentliche Alpha?** Öffnet **Updates → Nach Updates suchen → Update installieren → Launcher neu starten**. Eure vorhandene Installation bleibt erhalten.

**Sprache wählen.** Launcher, Installation und Deinstallation starten bei deutscher Windows-Anzeigesprache auf Deutsch, sonst auf Englisch. Über die Weltkugel oben rechts im Launcher könnt ihr zwischen **Systemsprache**, **Deutsch** und **English** wechseln. Eure Wahl wirkt sofort und bleibt für diese Installation gespeichert. Die Spielsprache bleibt erhalten.

**Neu in 0.1.13**

Öffnet **Updates → Patchlog** oder klickt unten links auf die Versionsnummer. Wählt links eine Version aus, um die Änderungen zu lesen. Das Häkchen zeigt eure installierte Version. Der Patchlog enthält alle öffentlichen Alphas ab 0.1.7 und funktioniert offline. Beim Sprachwechsel bleibt eure Auswahl erhalten. Mit **Esc** geht es zurück zu den Updates.

### Was ihr braucht

- Windows 10 oder 11 auf einem x64-PC und die installierte **Steam-Version 2.7.0.5** von Medieval Dynasty, Build **26431490**. Der Launcher prüft die Spiel-EXE vor dem Start.
- Die [.NET 10 Desktop Runtime für Windows x64](https://dotnet.microsoft.com/en-us/download/dotnet/10.0). Das Setup bietet bei Bedarf den Microsoft-Download an.
- Am einfachsten zwei XInput-Controller. Unter **Steuerung** seht ihr die Plätze und könnt Tasten testen.
- Internet für den ersten Download von UE4SS und für Updates. Die Mod bringt weder das Spiel noch UE4SS mit. Für die öffentlichen Downloads braucht ihr kein GitHub-Konto.

### Vom Download bis zur ersten gemeinsamen Partie

1. Beendet Medieval Dynasty. Vergleicht den SHA-256-Wert der **CC_NL-Medieval-Dynasty-Setup.exe** vor dem Öffnen mit der [Release-Seite](https://github.com/dantezukazero/CC_NL-Medieval-Dynasty/releases/tag/alpha-v0.1.13). Die EXE hat keine Windows-Herausgebersignatur. Nur bei übereinstimmenden Werten das Setup starten und den Launcher für euer Windows-Konto installieren.
2. Öffnet **CC_NL - Medieval Dynasty** im Startmenü. Kontrolliert unter **Einstellungen** den Steam-Spielordner und lasst die Grafik auf **Spielstandard**.
3. Klickt unter **Spielen** einmal auf **UE4SS laden**. Der Launcher lädt rund 40 MB direkt vom [UE4SS-Projekt](https://github.com/UE4SS-RE/RE-UE4SS/releases/tag/experimental) und prüft das Archiv. Alternativ könnt ihr das [passende ZIP](https://github.com/UE4SS-RE/RE-UE4SS/releases/download/experimental/zDEV-UE4SS_v3.0.1-1185-gdff435dd.zip) unverändert über **Einstellungen → ZIP wählen** einlesen.
4. Wählt **Koop starten** und lasst den Launcher offen. Startet im Spiel **Neues Spiel → Der Oxbow → Koop** als Host. Schließt die Charaktererstellung des Hosts ab und wartet, bis der Host in der Welt steht.
5. Öffnet als Host mit **Start** oder **Esc** die Pause und wählt **Lokaler Koop**. Erstellt den Gast unten. Mit der Standardbelegung öffnet **Y** die Namenseingabe.
6. Speichert einmal mit **beiden** Figuren in einem neuen Slot. Beim nächsten Mal ladet dieselbe Welt als **Koop-Host** und wählt wieder **Lokaler Koop**. Der gespeicherte Gast kehrt zurück.

### Bedienung

| Aktion | So geht es |
| --- | --- |
| Controller zuordnen | Standard ist Host auf Platz 0, Gast auf 1. Für ein Paar auf 1 und 2 die entsprechende Zuordnung unter **Steuerung** speichern. |
| Maus und Tastatur oben | Wählt 0 und 1. Der Gast braucht einen Controller auf Platz 1. Ein einzelnes Pad auf 0 steuert den Host. |
| Namen eingeben | Linker Stick wählt, **RB** schreibt, **LB** löscht, **A** bestätigt die ganze Eingabe und **B** bricht ab. Beim Speichern vor **A** den Namen prüfen. |
| Gemeinsam pausieren | **Start** auf einem der Controller hält die Welt an. Wer die Pause öffnet, bedient sie. **B** geht zurück. Karte und Inventar lassen die Zeit weiterlaufen. |
| Gast abmelden | Nach dem ersten gemeinsamen Speichern öffnet der Gast die Pause. **Gast abmelden** mit **A** wählen, loslassen und innerhalb von fünf Sekunden bestätigen. Anschließend kann der Host allein speichern. |
| Friendly Fire | Standardmäßig an. Wählt unter **Spielen** euer Profil. Vor dem Spielstart unter **Einstellungen → Koop-Optionen → Friendly Fire** umschalten und **Speichern** wählen. |
| Namen und Lebensbalken bei Treffern | Im Spiel unter **Einstellungen → Benutzeroberfläche → Gesundheitsbalken (Spieler)** ein- oder ausschalten. Auch bei deaktiviertem Schaden kann der Balken erscheinen. |
| Dorfverwaltung | Die Liste folgt neu angelegten und entfernten Feldern, Plantagen und Baustellen. Schließt das Buch oder wechselt den Hauptreiter, um die Verwaltung freizugeben. |
| Laden und beenden | Vorher speichern und das Menü des Hosts verwenden. Wartet nach dem Beenden, bis der Launcher den temporären Loader entfernt hat. |

### Spielstände sichern

Der Launcher legt die Spiele in einem eigenen Profil ab. Beim Start über CC_NL seht ihr deshalb eure normalen Steam-Spielstände nicht. Sichert nach Spielende den **ganzen Profilordner**, einschließlich `Saved\SaveGames\MDLocalCoop` mit den Spielerzuordnungen. Bei einer Wiederherstellung zuerst den aktuellen Stand separat sichern.

```text
%LOCALAPPDATA%\Programs\CC_NL\Medieval Dynasty\.local\steam-test-intro-CouchCoop
```

Bei anderen Profilnamen ändert sich der letzte Teil entsprechend. Bewahrt mehrere Speicherstände auf. Ein Gast-Ausstieg speichert die Welt nicht vollständig. Falls die Gastzuordnung unklar ist, den betroffenen Slot nicht überschreiben.

### Updates und Deinstallation

- **Updates → Nach Updates suchen → Update installieren → Launcher neu starten** aktualisiert Launcher und Mod gemeinsam. Der Launcher prüft dazu das signierte Manifest und den Datei-Hash. Nach einem Update könnt ihr hier auch zur vorherigen Version zurückkehren. Die automatische Suche ist in den Einstellungen abschaltbar.
- Der Launcher verwendet einen temporären Loader im Steam-Spielordner. Wartet nach Spielende, bis Steam wieder **Spielen** anzeigt. Falls der Launcher vorzeitig beendet wurde, öffnet ihn erneut und wählt nach Spielende **Loader entfernen**. Lasst unbekannte DLLs unverändert.
- Entfernt nach der Bereinigung **CC_NL · Medieval Dynasty** über die installierten Apps in Windows. Das Setup lässt `.local` mit Profilen, Sicherungen, Downloads, Versionskopien und Einstellungen bestehen. Sichert eure Spielstände, bevor ihr diese Daten selbst entfernt.

### Bekannte Grenzen der Alpha

- Getestet für zwei lokale Spieler im **Oxbow**, horizontal geteilt. Weitere Online-Mitspieler, das Tal, andere Spielversionen und Kombinationen mit anderen Mods sind nicht freigegeben.
- Den Abriss haben wir mit leeren Hausbaustellen, unbestellten Feldern und einer leeren Plantage geprüft. Bei bewohnten Häusern, beim Versetzen oder bei Tierverkäufen könnt ihr die Liste durch einen Reiterwechsel neu laden.
- Für Sammelziele kann ein vollständiger Stapel bei einem Spieler nötig sein. Zwei Teilstapel werden nicht automatisch addiert. Der Gast muss seine Questmarkierung nach dem Beitritt eventuell erneut auswählen. Wer eine Belohnung erhält, hängt von der Aufgabe ab.
- Die Zuordnung von Nachtsicht, Gift und Alkohol wurde mit gezielten Effektproben geprüft. Vollständige Spielverläufe mit allen Tränken und Kombinationen stehen noch aus. Friendly Fire wurde mit Faustschlägen in beiden Richtungen geprüft. Fernkampf und indirekter Schaden sind noch offen.
- Bei unsichtbarer Bildschirmtastatur mit **B** abbrechen und das Feld erneut öffnen. Die Suchfarben können im dichten Wald Leistung kosten. Beide Funktionen sind in den Einstellungen abschaltbar.
- Die Questanzeige wurde bei 1280 × 720 und 1920 × 1080 geprüft. Andere Seitenverhältnisse und längere Übersetzungen können abweichen. In einem früheren Test kam es beim erneuten Beitritt zum Absturz. Nach der Korrektur blieben die Wiederholungen stabil. Die genaue Ursache ist noch ungeklärt.
- Die Installation wurde in einem isolierten Ordner mit eigenem Windows-Registrierungseintrag auf dem Entwicklungs-PC geprüft. Ein Test auf einem frisch eingerichteten PC steht aus.
- Bei einer unbekannten Spiel-EXE stoppt der Launcher vor dem Start. Wartet auf ein kompatibles Update. Eine bereits vorhandene fremde `dwmapi.dll` wird nicht ersetzt.

[Fehler melden](https://github.com/dantezukazero/CC_NL-Medieval-Dynasty/issues) · Nennt die Versionsnummer, den betroffenen Bildschirm, die Controllerplätze und die Schritte bis zum Fehler. Bitte keine persönlichen Daten, vollständigen Logs, Spielstände oder Spieldateien öffentlich hochladen.

<a id="english"></a>
## English quick start

**Already using a public alpha?** Keep your existing installation. Choose **Updates → Check for updates → Install update → Restart launcher**. If the launcher is in German, use **Updates → Nach Updates suchen → Update installieren → Launcher neu starten**.

**New in 0.1.13**

Open **Updates → Patch notes** or click the version number in the lower left. Select a release on the left to read what changed. A check mark identifies your installed version. All public releases since 0.1.7 are available offline. Switching languages keeps your selection. Press **Esc** to return to Updates.

**First installation**

1. You need Windows 10 or 11 x64, the Steam version of Medieval Dynasty **2.7.0.5** (build **26431490**) and the [.NET 10 Desktop Runtime x64](https://dotnet.microsoft.com/en-us/download/dotnet/10.0). Setup can open the Microsoft download for you. Close the game.
2. Download just the [Windows installer](https://github.com/dantezukazero/CC_NL-Medieval-Dynasty/releases/download/alpha-v0.1.13/CC_NL-Medieval-Dynasty-Setup.exe). Compare its SHA-256 with the [release page](https://github.com/dantezukazero/CC_NL-Medieval-Dynasty/releases/tag/alpha-v0.1.13) before running it. Stop if the values differ. Setup and the launcher have no Windows publisher signature. The separate update manifest is signed.
3. Open **CC_NL - Medieval Dynasty** from the Start menu. Check the Steam game folder under **Settings** and keep **Game default** for graphics. Under **Controls**, hold a button on each XInput controller to check its slot.
4. Go to **Play → Download UE4SS**. The launcher fetches the required archive (about 40 MB) from [UE4SS](https://github.com/UE4SS-RE/RE-UE4SS/releases/tag/experimental) and verifies it. You can also import the [matching ZIP](https://github.com/UE4SS-RE/RE-UE4SS/releases/download/experimental/zDEV-UE4SS_v3.0.1-1185-gdff435dd.zip) via **Settings → Choose ZIP**. Public downloads work without a GitHub account.
5. Click **Start co-op**. Leave the launcher open. Host a new **Oxbow** co-op world, finish character creation and enter the world. Open the host’s pause menu with **Start** or **Esc**, then choose **Lokaler Koop** to create the guest on the bottom screen. This in-game button still has its German label.
6. Save to a new slot with both players present. To resume, host the same co-op save and choose **Lokaler Koop** again.

### Language and controls

The launcher, setup and uninstaller use German on German-language Windows systems and English elsewhere. The globe menu on every launcher page offers **System language**, **Deutsch** and **English**. Your choice takes effect immediately and is remembered for this installation. It only changes the launcher.

| Action | How it works |
| --- | --- |
| Assign controllers | By default the host plays on top in slot 0 and the guest below in slot 1. If your controllers occupy slots 1 and 2, save that pair under **Controls**. |
| Mouse and keyboard | Select slots 0 and 1. The host can use the keyboard and mouse. The guest needs a controller in slot 1. A lone controller in slot 0 controls the host. |
| Enter a name | With the default layout, **Y** opens name entry. Use the left stick to select a character, **RB** to type, **LB** to delete, **A** to confirm and **B** to cancel. |
| Pause | **Start** pauses the world for both players. Whoever opened the menu controls it. **B** goes back. Opening the map or inventory lets time pass. |
| Leave as guest | After saving together, the guest can pause and choose **Gast abmelden**. Press **A**, release it and confirm within five seconds. The host can then save alone. |
| Friendly Fire | On by default. Select your profile on **Play**. Before launching the game, go to **Settings → Co-op options → Friendly Fire**, change the switch and select **Save**. |
| Names and health bars | In the game’s interface settings, toggle the health bars for players. A hit can show a bar even when damage is disabled. |
| Village management | The list updates as fields, orchards and building sites are added or removed. Close the book or switch to another main tab to pass control. |
| Load or exit | Save first and use the host’s menu. Wait for the launcher to remove the temporary loader and for Steam to show **Play**. |

### Backups, updates and removal

CC_NL uses a separate game profile. Back up the entire profile after exiting, including the `Saved\SaveGames\MDLocalCoop` folder containing character assignments. Keep multiple saves. Leaving as the guest does not save the whole world. If character assignments look wrong, keep the affected slot intact.

The default profile for a setup installation is below. Other profile names change the last part of the path.

```text
%LOCALAPPDATA%\Programs\CC_NL\Medieval Dynasty\.local\steam-test-intro-CouchCoop
```

- **Updates → Check for updates → Install update → Restart launcher** updates the launcher and mod together. You can also restore the previous version here.
- If the launcher closed unexpectedly, exit the game, reopen the launcher and use **Remove loader**. Leave unfamiliar DLLs alone.
- After cleanup, uninstall **CC_NL · Medieval Dynasty** through Windows Apps. The `.local` directory stays in place with profiles, settings, backups, downloads and version copies.

### Known limitations

- This alpha supports two local players in horizontal split screen in **Oxbow**. The Valley, additional online players, other builds and combinations with other mods are unsupported. If the game updates, wait for a compatible build.
- We tested demolition with empty house foundations, unworked fields and an empty orchard. For occupied homes, relocation and animal sales, switch tabs and return to check the list again.
- Some collection quests may require a full stack on one character. Separate stacks are not automatically combined. The guest may need to select a quest marker again after joining. Rewards depend on the quest.
- The quest layout was tested at 1280 × 720 and 1920 × 1080. Other aspect ratios and longer translations may look different. If the on-screen keyboard stays hidden, cancel with **B** and reopen the field. Separate inspector highlights can affect performance in dense forests. You can turn off both features in **Settings**.
- Night vision, poison and alcohol were checked in targeted tests. Friendly Fire was tested with punches in both directions. Ranged and indirect damage still need testing. A past crash on rejoining did not recur in follow-up tests. Its exact cause remains unclear.
- Installer tests ran in isolated folders on the development PC. A fresh Windows installation is still untested.

[Report a bug](https://github.com/dantezukazero/CC_NL-Medieval-Dynasty/issues) with your version, affected screen, controller slots and steps to reproduce it. Please keep personal data, full logs, game files and saves private.

CC_NL stands for Couch Co-op Native Launcher. This repository distributes the alpha builds and player guide. Medieval Dynasty and [UE4SS](https://github.com/UE4SS-RE/RE-UE4SS) are separate projects.
