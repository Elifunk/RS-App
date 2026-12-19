# Der Satz des Tages – Android-App (Offline & ohne Google Fonts)

Dieses Paket enthält **keine externen Zugriffe auf Google Fonts** mehr. Alle Eingaben werden doppelt lokal gespeichert (`localStorage` + `IndexedDB`).

## Schritt 1: Andika-Schriftdateien einfügen (einmalig)
Lade die kostenlose Grundschulschrift **Andika** herunter und lege diese zwei Dateien in den Ordner `www/fonts/`:
- `Andika-Regular.ttf`
- `Andika-Bold.ttf`

## Schritt 2: Bei GitHub hochladen
1. Erstelle auf [github.com](https://github.com) ein neues Repository (z. B. `satz-des-tages`).
2. Entpacke diese ZIP-Datei auf deinem Computer.
3. Lade **alle Dateien und Ordner** (auch den versteckten Ordner `.github`) in das neue GitHub-Repository hoch.

## Schritt 3: APK automatisch von GitHub bauen lassen
1. Öffne im GitHub-Repository den Tab **Actions**.
2. Klicke links auf **Build Android APK**.
3. Klicke rechts auf **Run workflow** und bestätige.
4. Sobald der grüne Haken erscheint, öffne den Durchlauf und lade ganz unten unter **Artifacts** die Datei `satz-des-tages-debug-apk` herunter.
5. Entpacke sie und installiere `app-debug.apk` auf deinem Android-Gerät.
