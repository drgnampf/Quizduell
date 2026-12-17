# Quiz-Duell zu zweit – Einrichtung mit GitHub Pages und Firebase

Die App läuft als Webseite auf GitHub Pages. Den gemeinsamen Spielstand speichert Firebase (kostenloser Spark-Tarif, keine Kreditkarte nötig). Einmalige Einrichtung: ca. 15 Minuten, am besten am Computer.

## Dateien in diesem Ordner

| Datei | Zweck |
|---|---|
| `index.html` | Die App |
| `questions.json` | 3.314 Fragen in 19 Kategorien |
| `config.js` | Deine Firebase-Zugangsdaten (musst du ausfüllen) |
| `firestore.rules` | Sicherheitsregeln zum Einfügen in Firebase |
| `manifest.json`, `icon-*.png` | App-Symbol für den Home-Bildschirm |

## 1. Firebase-Projekt anlegen

1. Öffne <https://console.firebase.google.com> und melde dich mit einem Google-Konto an.
2. **Projekt erstellen** → Name z. B. `quizduell` → Google Analytics kannst du ausschalten.

## 2. Anonyme Anmeldung einschalten

1. Links **Build → Authentication** → **Jetzt starten**.
2. Reiter **Anmeldemethode** → **Anonym** → aktivieren → Speichern.

Damit bekommt jedes Handy automatisch eine eigene Spieler-ID, ohne Passwort.

## 3. Datenbank anlegen und Regeln setzen

1. Links **Build → Firestore Database** → **Datenbank erstellen**.
2. Standort z. B. `europe-west3 (Frankfurt)` wählen, Modus **Produktion**.
3. Reiter **Regeln** öffnen, den gesamten Inhalt von `firestore.rules` hineinkopieren → **Veröffentlichen**.

## 4. Web-App registrieren und `config.js` ausfüllen

1. Auf der Projektübersicht auf das Web-Symbol **`</>`** tippen, Spitzname z. B. `quizduell`, **App registrieren** (Firebase Hosting nicht nötig).
2. Firebase zeigt einen Block `const firebaseConfig = { … }`.
3. Übertrage die Werte (`apiKey`, `authDomain`, `projectId`, `storageBucket`, `messagingSenderId`, `appId`) in die Datei `config.js`.

Diese Werte sind nicht geheim. Geschützt wird die Datenbank durch die Regeln aus Schritt 3.

## 5. Auf GitHub hochladen

1. Auf <https://github.com> ein neues Repository anlegen, z. B. `quizduell`, Sichtbarkeit **Public**.
2. **Add file → Upload files** → alle Dateien aus diesem Ordner hochladen → **Commit changes**.
   (Tipp: `config.js` kannst du auch nach dem Hochladen direkt auf GitHub bearbeiten – Datei antippen, Stift-Symbol.)
3. **Settings → Pages** → bei *Source* „Deploy from a branch“ → Branch `main`, Ordner `/ (root)` → **Save**.
4. Nach 1–2 Minuten ist die App erreichbar unter `https://DEIN-GITHUB-NAME.github.io/quizduell/`.

## 6. GitHub-Adresse in Firebase freigeben

Firebase → **Authentication → Einstellungen → Autorisierte Domains** → **Domain hinzufügen** → `DEIN-GITHUB-NAME.github.io`.

## 7. Auf beiden iPhones installieren

1. Die Adresse in **Safari** öffnen.
2. **Teilen-Symbol → Zum Home-Bildschirm**.
3. Ab jetzt immer über das Symbol auf dem Home-Bildschirm starten. Beim ersten Start legst du deinen Benutzernamen und deinen Avatar an (Frisur, Haarfarbe, Hautton, Augen, Mund, Extra, Shirt, Hintergrund). Ändern kannst du beides später unter „Profil & Avatar bearbeiten“.

Wichtig: Safari und das Home-Bildschirm-Symbol speichern getrennt. Wer mal über Safari und mal über das Symbol spielt, gilt als zwei verschiedene Spieler. Also immer dasselbe benutzen.

## Spielen

- Einer tippt **Neues Duell starten**, die andere sieht es unter **Einladungen** und nimmt an.
- 6 Runden mit je 3 Fragen, 20 Sekunden pro Frage. Ihr wählt abwechselnd aus 3 Kategorien.
- Wer dran ist, sieht es beim Öffnen der App. Push-Benachrichtigungen gibt es nicht.
- Fehlerhafte Fragen könnt ihr nach dem Antworten melden. Die Meldungen stehen in Firebase unter **Firestore Database → reports**.

## Update: Avatare (falls du schon eingerichtet hattest)

1. `index.html` auf GitHub durch die neue Version ersetzen (Add file → Upload files, gleiche Datei überschreiben).
2. In Firebase unter **Firestore Database → Regeln** den Inhalt der neuen `firestore.rules` einfügen und **Veröffentlichen**. Ohne diesen Schritt können Avatare nicht gespeichert werden.

## Wenn etwas nicht klappt

| Meldung in der App | Lösung |
|---|---|
| „Firebase ist noch nicht eingerichtet“ | `config.js` ausfüllen (Schritt 4) |
| „Start fehlgeschlagen …“ | Anonyme Anmeldung aktivieren (Schritt 2) und Domain freigeben (Schritt 6) |
| „Spiele konnten nicht geladen werden“ | Firestore anlegen und Regeln veröffentlichen (Schritt 3) |
| „Avatar konnte nicht gespeichert werden“ | Neue `firestore.rules` veröffentlichen |
| Änderungen kommen nicht an | Seite neu laden; GitHub braucht nach dem Hochladen 1–2 Minuten |
