# Ruhepol (im Play Store: RuheWerk): Arbeitsregeln für Claude

## Updates: nur noch über Google Play (seit 29.12.2026)

Ruhepol (im Play Store: RuheWerk) (`de.hitzler.ruhepol`) ist zu Google Play umgezogen. Neue Versionen gehen in den **internen Test** und nicht mehr über GitHub.
Stand beim Umzug: 2.67 (100088).

**Nicht mehr machen**
- Keine neue Version über `latest.json`, APK-Ordner oder GitHub-Releases verteilen. `latest.json`, `update.json` und `apk/` in diesem Repo sind bei 2.67 (88) eingefroren.
- Keinen eigenen Updater und keine Berechtigung `REQUEST_INSTALL_PACKAGES` in die Play-Fassung einbauen.
- Nie in einen anderen Track als „Interner Test“ veröffentlichen. Die App soll nie öffentlich werden.

**Neue Version herausbringen**
1. Version und Versionscode erhöhen (höher als der letzte im internen Test) und Neuigkeiten in der App ergänzen.
2. Signiertes AAB bauen. Der Quellcode liegt nicht in diesem Repo, sondern als `ruhewerk-2.67-quellcode.zip` im App-Ordner auf Z:. Bauen mit `scripts/build.sh` daraus. Der Play-Versionscode muss über 100088 liegen.
3. Chris fragen, ob die Version veröffentlicht werden soll.
4. Nach dem Ja im privaten Repo `catcar727/LeichtWerk`: AAB nach `play/aab/` legen (altes AAB dieser App löschen), `play/freigaben/ruhewerk.json` anpassen (`versionCode`, `name`, `notes`, `quelle`, `sha256`) und auf `main` bringen. Der Workflow `play-hochladen.yml` lädt dann in den internen Test hoch.
5. Ergebnis des Workflows prüfen, erst dann als veröffentlicht melden. Das AAB zusätzlich in den App-Ordner `Z:\Chris\Android Apps\Ruhepol` legen.

Kein Schreibzugriff auf LeichtWerk? Dann Chris das signierte AAB mit Versionshinweisen geben und bitten, es im Claude-Projekt „Umzug Apps in PlayStore“ abzugeben. Dort wird es hochgeladen. Nicht auf GitHub-Updates ausweichen.

Schlüssel und Passwörter nie in ein Repo legen und nie in Texte schreiben. Sie liegen im App-Ordner auf Z:.
