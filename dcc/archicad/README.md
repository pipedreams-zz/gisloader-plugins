# gisloader-Add-on für Archicad 30 (Entwicklerhinweise)

Natives Add-on (C++20, Archicad API DevKit 30.3000). Die Benutzeranleitung steht in
`docs/dcc/archicad.md`; hier stehen Aufbau, Build und Schnittstellen.

## Aufbau

- CMake-Projekt nach dem DevKit-Beispiel `Browser_Control`: Ressourcen unter
  `RINT/` (Menü, Palette), `RFIX/` (MDID), `RFIX.mac/` (Info.plist) und
  `RFIX.win/` (Windows-Ressource); Quellen unter `Src/`.
- `GisloaderPalette`: DG-Palette mit eingebettetem Browser, lädt die Web-App
  mit `?embed=archicad` und stellt der Seite `window.gisloaderHost` bereit
  (`getInfo`, `log`, `beginImport`, `setGeoref`, `addGlb`, `finishImport`;
  jede Funktion nimmt einen String). Die Web-App zeigt im Embed-Modus den
  Knopf „In Archicad importieren“, lädt die GLB mit ihrer Sitzung und
  übergibt sie als Base64 samt Georeferenz (`epsg;ox;oy;oz;lon;lat`).
- `GlbReader`: Knoten mit Pfad der Gruppenknoten, Transformationen,
  Dreiecksnetze, Linien (LINES, LINE_STRIP), Punkte (POINTS) mit den Extras
  des Knotens, Materialnamen, Farbfaktor und Texturkennzeichen.
- `Importer`: Morph je Netz (`ACAPI_Body_*`, in `ACAPI_CallUndoableCommand`),
  Ebenen und Oberflächen (`API_MaterialID`) nach Materialname mit den
  Farben des Exports (Anzeigefarben, keine Linear-Umrechnung; texturierte
  Netze Grün-Grau), Polylinien (`API_PolyLineID`) aus Linien, Georeferenz
  über `ACAPI_GeoLocation_SetGeoLocation`. Achsen: X = x, Y = −z, Z = y.
  „ALKIS Detail“ (Pfad `ALKIS_Detail/<Abschnitt>/…`) bekommt je Abschnitt eine
  Ebene, Punkte werden Hotspots (`API_HotspotID`), Grenzpunkte zusätzlich ein
  Text (`API_TextID`) mit der kurzen Punktnummer (`ShortPointNumber`: die
  letzten fünf der 15 Stellen ohne führende Nullen). Die volle Punktkennung
  bleibt nur im Export: `ACAPI_Element_ChangeElementInfoString` lehnt Hotspots
  mit `APIERR_BADELEMENTTYPE` ab. Unter `Plan_2D` landet alles auf
  Ebenen „gisloader 2D …“; Dreiecksnetze werden dort zu Schraffuren
  (`API_HatchID`): Randkanten zu Ringen verkettet, Ringe nach Fläche sortiert,
  gerade Verschachtelungstiefe = Außenring, ungerade = Loch. Darstellung je
  Material (`HatchStyleFor`): Vollfläche (`APIFill_Solid`) mit RGB-Vordergrund
  (`APIHatch_HasFgRGBColor`, Exportfarbe zu Weiß aufgehellt), Kontur und
  Linien im nächstliegenden Stift der aktiven Palette (`ACAPI_Attribute_GetPen`),
  Rechte mit `APIFill_Empty`; Anlegen nach Rang, weil später Angelegtes oben
  liegt. Danach `ACAPI_View_Zoom` auf den Ausschnitt, wenn ein Grundriss vorne
  liegt.
- Serveradresse: `GisloaderServerUrl()` liest `~/.gisloader/archicad.json`
  (`{"server": …}`), sonst `GISLOADER_DEFAULT_SERVER`.
- Protokoll: `~/Library/Logs/gisloader-archicad.log` bzw. `%TEMP%`.

## Bauen

macOS (Xcode, CMake, DevKit über `AC_API_DEVKIT_DIR`):

```bash
cd dcc/archicad
cmake -B build -G Xcode -DAC_API_DEVKIT_DIR=/Pfad/API.Development.Kit.MAC.30.3000
cmake --build build --config Release
```

Ergebnis `build/Release/gisloader.bundle` (universell). Ein Testbuild mit
`-DGISLOADER_DEBUG=ON` hat zusätzlich den JSON-Befehl `gisloader.DebugExecuteJS`
(JavaScript in der Palette ausführen); er fehlt im ausgelieferten Bundle.

Windows: der Workflow `.github/workflows/archicad-windows.yml` lädt das
Windows-DevKit 30.3000 aus dem öffentlichen Graphisoft-Release
(`GRAPHISOFT/archicad-api-devkit`), baut mit Visual Studio 2022 und Toolset
v143 und legt `gisloader.apx` als Artefakt ab. Lokal:

```bat
cmake -S dcc\archicad -B dcc\archicad\build -G "Visual Studio 17 2022" -A x64 -T v143 -DAC_API_DEVKIT_DIR=C:\Pfad\API.Development.Kit.WIN.30.3000
cmake --build dcc\archicad\build --config Release
```

Auslieferung: Bundle nach `dist/gisloader.bundle`, `.apx` nach
`dist/win/gisloader.apx` kopieren und einchecken; die Web-App packt `dist/`
als `gisloader-archicad.zip`. Beim Austausch des Bundles muss Archicad
beendet sein, ein laufendes Archicad hält die alte Fassung im Speicher.

Stolpersteine: Archicad meldet „weder Add-On noch Veraltetes“, wenn die
Info.plist andere Werte als `CFBundleVersion` 1.0 und eine Kurzversion als
Text trägt oder die `.grc` ohne BOM/ASCII vorliegen. Die Versionsnummer steht
in `Src/Version.hpp` und `CFBundleGetInfoString`.

## JSON-Befehle

An der Archicad-JSON-Schnittstelle (Port 19723, nur mit offenem Projekt):

- `gisloader.ShowPalette` (`action`: show, hide, reload)
- `gisloader.SetServer` (`url`): schreibt die Konfigurationsdatei und lädt
  die Palette neu
- `gisloader.ImportFile` (`path`, `name`, `georef`): Import einer GLB vom
  Dateisystem

```bash
curl -s -X POST http://127.0.0.1:19723 -H 'content-type: application/json' -d '{
  "command": "API.ExecuteAddOnCommand",
  "parameters": {
    "addOnCommandId": { "commandNamespace": "gisloader", "commandName": "ImportFile" },
    "addOnCommandParameters": {
      "path": "/pfad/zum/export_model.glb",
      "name": "Kiel, Rathausplatz",
      "georef": "25832;573400;6019615;7;10.1284;54.3191"
    }
  }
}'
```

Antwort: `{"ok": true, "message": "254 Morph(s), 78 Polylinie(n) angelegt, 0 übersprungen, Ebenen: 5, Oberflächen: 6"}`.

## Stand

- 8. Dezember 2026, 0.1.16 (noch nicht veröffentlicht): Umstellung auf Archicad 30
     (DevKit 30.3000); Archicad 29 wird ausgelassen, 28 nicht mehr gebaut. Quellen
     unverändert übersetzbar, Änderungen nur am Build: C++20, GSNew.hpp/GSMalloc.hpp
     per `-include` (GSRoot-Allokatoren wie im DevKit-Beispiel), Ressourcen-Compiler
     aus `Examples/Browser_Control/Tools` (neue Argumente, Buildnummer
     `AC_API_DEVKIT_BUILDNUM`), nur `*.framework`/`*.dylib` linken, Symbol
     `ArchiCADPlugin.icns` selbst kopieren, Zielversion macOS 14.1 (Archicad 30),
     Windows Toolset v143. `RFIX.win/gisloader.rc2` bindet die erzeugten `.rc2` nicht
     mehr ein, das macht `CompileResources.py` jetzt selbst. Mac-Build mit Xcode 27.2
     (universell). Archicad 30 (GER) lädt das Bundle (Protokoll: `CheckEnvironment`,
     `RegisterInterface: Menü 0`). Test über `gisloader.ImportFile` mit dem Export
     „Aachen Süd“ in ein leeres Projekt aus der INT-Vorlage: 502 Morphs, 6 Polylinien,
     143 Schraffuren, 460 Hotspots, 460 Nummern, 0 übersprungen, 13 Ebenen,
     9 Oberflächen (21 s); Grundriss per Bildschirmfoto geprüft, Palette lädt die
     Web-App. Windows-Build nur über den Workflow.

- 7. November 2026, 0.1.15 (noch nicht veröffentlicht): Schraffuren im Lageplan
     mit Kontur und Farbe je Abschnitt, Zeichenreihenfolge nach Rang, Linien im
     Stift ihrer Farbe, Zoom auf den Ausschnitt. Sichtprüfung per Bildschirmfoto
     mit dem Dom-Export (nur `Plan_2D`): 189 Schraffuren, 64 Polylinien, 522
     Hotspots, 501 Nummern. 8. November: Grenzpunkte nur mit der kurzen
     Punktnummer; geprüft mit 47 Grenzpunkten am Dom (14249 statt
     322945628214249). Element-ID an Hotspots geht nicht (`APIERR_BADELEMENTTYPE`),
     die volle Kennung bleibt im Export.

- 6. November 2026, 0.1.15: ALKIS Detail und `Plan_2D` (siehe Aufbau). Mac-Build
     mit Xcode 27.2; Zielversion macOS 12 statt 11, weil Xcode 27 11.0 nicht mehr
     annimmt (das damalige Ziel Archicad 28 brauchte ohnehin macOS 12). Test über `gisloader.ImportFile`
     mit einem Export vom Münsterplatz Aachen in ein leeres Projekt aus der
     INT-Vorlage: 625 Morphs, 16 Polylinien, 150 Schraffuren, 972 Hotspots,
     952 Nummern, 0 übersprungen, 9 Ebenen. Die JSON-Schnittstelle von Archicad
     zählt nur Modellelemente; Sichtprüfung im Grundriss steht in Schritt 5 aus.

- 11. September 2026, 0.1.14: Windows-`.apx` war kein gültiges Add-on („weder ein
      Add-On noch Veraltetes“): `RFIX.win/gisloader.rc2` band die aus den `.grc`
      erzeugten `gisloader.grc.rc2`/`gisloaderFix.grc.rc2` nicht ein, die `.apx`
      enthielt nur Icon und Manifest, kein `MDID`. Jetzt wie im DevKit-Beispiel per
      `#include`; Prüfung: die `.rsrc`-Sektion der `.apx` muss benannte
      Ressourcentypen (`MDID`, `GDLG`, `STR#` …) enthalten, nicht nur Typ 3/14/24.
      Mac-Bundle nur mit neuer Versionsnummer. Unter Windows geprüft (Nutzer, 11. September
      2026): Add-on lädt, Palette und Fenster funktionieren.
- 8. September 2026, 0.1.13: Mac-Build mit Xcode 26.6 und CMake 4.4;
     Kiel-Test 254 Morphs, 78 Polylinien, 5 Ebenen, 6 Oberflächen; Palette und
     Import aus der Web-App geprüft (Aachen, Dom: 60 Morphs, Standort
     50,774° N / 6,083° O). Windows-`.apx` aus dem CI-Build, Test in Archicad
     unter Windows offen.
- Offen: Element-ID mit gml:id, lokale Brücke aus dem normalen Browser,
  Signierung/Notarisierung (macOS), Code-Signatur (Windows).
