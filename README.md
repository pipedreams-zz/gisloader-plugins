# gisloader-Plugins

Plugins für **Blender**, **Cinema 4D 2025 bis 2027**, **Rhino 8 und 9** und **Archicad 30**, die fertige Exporte von
[gisloader](https://gisloader.ampsrvr.xyz) direkt ins 3D-Programm holen: mit
Georeferenz (CRS und Ursprung), Ebenen als Collections beziehungsweise
Null-Objekte und einer lokalen Brücke für den Knopf „An Blender senden“ /
„An Cinema 4D senden“ in der Web-App.

## Download

Fertige Zips liegen unter [Releases](../../releases). Die jeweils aktuelle
Fassung gibt es auch auf der [Plugin-Seite](https://gisloader.ampsrvr.xyz/plugins)
der Web-App.

| Plugin    | Ordner         | Voraussetzung                            | Brücke      |
| --------- | -------------- | ---------------------------------------- | ----------- |
| Blender   | `dcc/blender`  | Blender 3.6 bis 5.3 (Erweiterung ab 4.2) | 47800–47809 |
| Cinema 4D | `dcc/cinema4d` | Cinema 4D 2025 bis 2027                  | 47810–47819 |
| Rhino     | `dcc/rhino`    | Rhino 8 oder 9, Paket `.yak` je Version  | 47820–47829 |
| Archicad  | `dcc/archicad` | Archicad 30 (macOS ab 14.1, Windows)     | Palette     |

Die Zips heißen `gisloader_<plugin>-<zielprogramm>_v<version>_<datum>.zip`,
etwa `gisloader_archicad-30_v0.1.16_2026-12-08.zip` für Archicad 30.

Jedes Plugin zählt seine Version eigenständig; Releases tragen ein Datum und
nennen die enthaltenen Versionen. Jede Plugin-Version hat einen Tag
`<plugin>-v<version>` (etwa `blender-v0.1.16`) auf dem ersten Release, das sie
enthält. Änderungen stehen in [docs/CHANGELOG.md](docs/CHANGELOG.md).

## Anleitungen

- [Blender](docs/blender.md)
- [Cinema 4D](docs/cinema4d.md)
- [Rhino](docs/rhino.md)
- [Archicad](docs/archicad.md)
- [Versionshistorie](docs/CHANGELOG.md)

## Herkunft

Dieses Repository ist ein automatischer Spiegel des Plugin-Teils von
gisloader; Änderungen entstehen dort und werden mit jedem Release hierher
übertragen. Fehler und Wünsche bitte als Issue hier melden.

## Lizenz

MIT, siehe [LICENSE](LICENSE).
