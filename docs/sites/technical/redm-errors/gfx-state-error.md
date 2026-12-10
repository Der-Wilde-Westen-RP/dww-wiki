# ERR_GFX_STATE_ERROR

Leider ist das ein Fehler seitens RDR2, an dem wir selbst nicht viel ändern können.

Du kannst dir gerne folgende Fehlerlösungen anschauen: [* klick *](https://letsmakeiteasy.tech/how-to-fix-err_gfx_state-game-error-please-reboot-and-restart-the-gameerror-in-red-dead-redemption-2-easily/)<br><br>
Solltest du weitere Hilfe benötigen, wende dich gerne an den [Support](https://discord.gg/dww-rp), allerdings können wir dir nicht in allen Fällen weiterhelfen.

**Eigene Troubleshooting-Seite von CFX:** https://forum.cfx.re/t/how-to-resolve-rage-error-err-gfx-state/4857235

**SGA-Shader-Dateien löschen**

Gehe zu Dokumente -> Rockstar Games -> Red Dead Redemption 2 -> Settings

Lösche dort alle Dateien, die mit `sga_` beginnen.

**Windows-Shader-Cache löschen**

Drücke die Tastenkombination Windows + R, gib `cleanmgr` ein und bestätige mit Enter.

Wähle im Fenster deine Windows-Festplatte (vermutlich C:/) aus.

Setze im anschließend geöffneten Fenster das Häkchen bei "DirectX Shadercache" und bestätige die Auswahl.

Du kannst natürlich auch weitere Dateien bereinigen. "Dateien für die Übermittlungsoptimierung" kannst du beispielsweise ebenfalls problemlos löschen.

Nach mehreren Windows-Updates kann es außerdem hilfreich sein, vorher unten auf "Systemdateien bereinigen" zu klicken. Dein PC benötigt dann einen Moment, bis die zusätzlichen Bereinigungsoptionen angezeigt werden. Dort findest du unter Umständen auch Windows-Update-Dateien, durch deren Löschung du einiges an Speicherplatz zurückgewinnen kannst.

**Startparameter bei RedM einfügen**

Rechtsklicke auf deine RedM-Verknüpfung auf dem Desktop und wähle "Eigenschaften".

Füge im Fenster in der Zeile "Ziel" hinter dem bereits vorhandenen Pfad folgenden Parameter ein:

`-ignorepipelinecache`

Es steht dann beispielsweise Folgendes dort:

`C:\Users\XXX\AppData\Local\RedM\RedM.exe -ignorepipelinecache`

**Wichtiger Hinweis:**

Aus GRÜNDEN wird mit diesem Parameter die Kameraansicht invertiert. Das bedeutet, dass du normalerweise die Maus nach oben bewegst, um nach oben zu schauen. Mit invertierter Kamera schaust du allerdings nach unten, wenn du die Maus nach oben bewegst.

Startest du also mit dem Parameter, drücke ESC, gehe auf Einstellungen -> Steuerung -> Maus & Tastatur und aktiviere die Option "Kamera invertieren", wenn du MIT dem Parameter startest.
