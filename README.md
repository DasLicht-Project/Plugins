# DasLicht Plugins

Der Plugin-Marketplace von DasLicht (Einstellungen → Plugins → Marketplace).

- `index.json` – der Katalog. Vom DasLicht-Project signiert; DasLicht zeigt ihn nur an, wenn die Signatur stimmt.
- `pakete/<id>.dlp` – die Plugins. Jede Datei ist ein komplettes Plugin (wie ein `.jar`).

DasLicht lädt ein Paket nur auf Klick, prüft Größe und SHA-256 aus dem Katalog und danach beim Installieren Paket und Signatur (✔ Autor).

## Plugin aufnehmen

1. Autor signiert sein Plugin: `dl_sign signieren <plugin-ordner> autor.dlkey autor.dlcert`
2. Packen: `dl_sign packen <plugin-ordner> pakete/<id>.dlp`
3. Katalog neu bauen und signieren (nur DasLicht-Project):
   `dl_sign katalog index.json https://raw.githubusercontent.com/DasLicht-Project/Plugins/main/pakete daslicht-project.dlkey daslicht-project.dlcert pakete/*.dlp`
4. `index.json` und `pakete/` hochladen.

Die mitgelieferten Plugins baut `packaging/windows/cpp-bauen.ps1` automatisch nach `packaging/out/marketplace/`.
