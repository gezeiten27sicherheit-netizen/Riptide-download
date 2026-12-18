# Riptide Modul-Markt

`index.json` ist die Liste, die der Modul-Markt im Spiel laedt (Radialmenue → "Module").
Neue Eintraege erscheinen ohne Update fuer alle.

## Eintrag hinzufuegen

```json
{ "id": "mein-modul", "author": "Name", "spec": { "type": "TEXT", "name": "Mein Modul",
  "description": "Was es macht", "text": "{fps} FPS", "icon": "star" } }
```

- `id`: klein, nur `a-z 0-9 -`, max. 40 Zeichen, eindeutig
- `type` = Kategorie im Markt: `TEXT` (Anzeigen), `WARN` (Warnungen), `KEY` (Tasten), `EFFECT` (Effekte, GLSL), `SCRIPT` (Skripte, Lua)
- `text`: Platzhalter wie `{x} {y} {z} {fps} {ping} {biom} {leben} {hunger}`
- `code`: GLSL (EFFECT) oder Lua (SCRIPT)
- `icon`: eingebautes Symbol (z.B. `star`, `heart`, `sword`) oder Pixel-Icon (`px:16:...`, im Spiel malen und per "Teilen" kopieren)
- `key`: GLFW-Tastencode (KEY/SCRIPT), `strength` 0-100 (EFFECT)

Am einfachsten: Modul im Spiel bauen, unter "Meine Module" auf **Teilen** druecken – der Code enthaelt alles.
