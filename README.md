# Base Wallet Dashboard

Eine kleine deutschsprachige Web-App zum Abrufen des nativen ETH-Kontostands einer öffentlichen Adresse auf Base Mainnet oder Base Sepolia. Die App verwendet einen öffentlichen Base-RPC und verlinkt auf den passenden BaseScan-Eintrag.

## Ausprobieren

Öffne `index.html` in einem modernen Browser. Für einen lokalen Webserver im Projektordner funktioniert auch `python -m http.server 8000`. Öffne dann <http://localhost:8000>.

Wähle ein Netzwerk, trage eine öffentliche Adresse ein und klicke auf **Kontostand abrufen**. **Beispieladresse laden** fragt die öffentliche WETH-Vertragsadresse ab. Die App zeigt den nativen ETH-Kontostand der Adresse an.

Die Abfrage läuft über `eth_getBalance`. Der ausgewählte RPC erhält die eingetragene Adresse. Wallet-Verbindung, Installation und API-Schlüssel sind für die Abfrage nicht erforderlich.

## GitHub Pages

Lege `index.html` und `README.md` auf der obersten Ebene des Repositories ab. Für eine öffentliche Browser-Demo kannst du in den Repository-Einstellungen unter **Pages** den Branch `main` und den Ordner `/ (root)` als Quelle auswählen.
