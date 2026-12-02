# Port auf Minecraft 26.2

Dieser Branch portiert den Mod von 1.21.11 auf 26.2. Ich konnte das hier **nicht
kompilieren oder testen** (diese Sandbox hat keinen Zugriff auf die Fabric-/Mojang-
Metadaten-Server), daher bitte vor dem Mergen lokal `./gradlew build` laufen lassen.

## Was geändert wurde

- **`HudRenderCallback` → `HudElementRegistry`**: Fabric API hat `HudRenderCallback`
  in 26.1+ entfernt. `VanillaHudClient.java` registriert die Modul-HUD jetzt über
  `HudElementRegistry.attachElementBefore(VanillaHudElements.CHAT, ...)`, an der
  gleichen Stelle in der Render-Reihenfolge wie vorher.
- **`GuiGraphics` → `GuiGraphicsExtractor`**: Laut den offiziellen Fabric-Docs
  (https://docs.fabricmc.net/26.2/develop/rendering/hud und
  .../rendering/gui-graphics) heißt die Klasse, die überall zum Zeichnen benutzt
  wird, in 26.2 `GuiGraphicsExtractor` statt `GuiGraphics`. Das wurde projektweit
  per Suchen&Ersetzen umgestellt (Typ in allen Screens, Mixins-Callbacks und
  Modul-`drawContent`-Methoden).
- **`VanillaHudElements.STATUS_EFFECTS` → `MOB_EFFECTS`**: laut Fabric-API-
  Portierungs-Guide umbenannt (in `Features.java`, `HudCleaner`).
- Java-Ziel von 21 auf 25 angehoben (26.2 braucht eine neuere JDK), ebenso
  `compatibilityLevel` in `vanillahud.mixins.json`.
- Versionsnummern in `gradle.properties` / `fabric.mod.json` aktualisiert
  (Loader/Fabric-API-Versionen sind **Schätzungen** — bitte gegen
  https://modrinth.com/mod/fabric-api/versions (Filter 26.2) prüfen).
- Einen bereits vorher kaputten, hartkodierten Dateinamen im CI-Workflow
  (`vanillahud-1.1.0.jar`) auf ein Glob-Pattern umgestellt, damit der Upload-
  Schritt nach einem Versionswechsel nicht mehr bricht.
- CI-Workflow (`setup-java`) von JDK 21 auf JDK 25 umgestellt: der erste
  CI-Lauf ist noch gegen JDK 21 gescheitert, bevor überhaupt Java-Code
  kompiliert wurde (`Minecraft 26.2 requires Java 25 but Gradle is using 21`,
  aus Loom selbst). Das war ein reiner Gradle-/CI-Konfigurationsfehler, kein
  Problem am portierten Code.
- **Loom-Plugin-ID gewechselt**: `net.fabricmc.fabric-loom-remap` (für obfuskierte
  Versionen wie 1.21.11) → `net.fabricmc.fabric-loom` (für unobfuskierte Versionen,
  Minecraft 26.1+), plus die `mappings loom.officialMojangMappings()`-Zeile
  entfernt. Zweiter CI-Lauf ist daran gescheitert: `Failed to find official
  mojang mappings for 26.2` — Mojang liefert ab 26.1 keine Obfuskierungs-Mappings
  mehr, weil der Code schon unobfuskiert ausgeliefert wird, und die
  `-remap`-Plugin-Variante versucht trotzdem welche aufzulösen. Bestätigt über
  https://docs.fabricmc.net/1.21.11/develop/loom (Abschnitt zu den Plugin-IDs)
  und https://docs.fabricmc.net/26.2/develop/porting/mappings/.
- `fabric_version` in `gradle.properties` auf `0.154.0+26.2` korrigiert (gegen
  Modrinth geprüft: existiert, einziges unterstütztes Spiel ist 26.2).
  `loader_version` (`0.19.3`) bleibt eine ungeprüfte Schätzung.
- `modImplementation` → `implementation` für `fabric-loader`/`fabric-api`:
  dritter CI-Lauf ist daran gescheitert (`Could not find method
  modImplementation()`) — das unobfuskierte Loom-Plugin registriert diese
  "mod-aware" Konfigurationen gar nicht mehr, weil es nichts mehr zu
  remappen gibt.
- Mojang- (`libraries.minecraft.net`) und Fabric-Maven (`maven.fabricmc.net`)
  explizit zum `repositories`-Block hinzugefügt: vierter CI-Lauf kam bis
  `compileJava`, scheiterte dann an `Could not find
  org.lwjgl:lwjgl-freetype:3.4.1-mojang-2.15.0.3` — laut Fabric-Doku fügt
  Loom diese Repos selbst hinzu, im CI-Log wurde aber nur Maven Central
  durchsucht, daher jetzt zur Sicherheit explizit gesetzt.
- Dem Mojang-Repo-Eintrag `metadataSources { artifact() }` gegeben: direkte
  Abfrage von Mojangs eigenem Versions-Manifest (`piston-meta.mojang.com`)
  via CI-Diagnose-Schritt zeigte, dass `lwjgl-freetype-3.4.1-mojang-2.15.0.3`
  wirklich unter genau der erwarteten `libraries.minecraft.net`-URL liegt
  (bestätigt über das `downloads.artifact.url`-Feld im Manifest), aber ohne
  `.pom`/`maven-metadata.xml` (die 404en dort mit `BlobNotFound`). Ein
  normaler `maven {}`-Eintrag verlangt zuerst Metadaten und scheitert daher;
  `metadataSources { artifact() }` sagt Gradle, den Pfad direkt zu
  konstruieren und die Jar-Datei ohne Metadaten zu holen.
- **Das half aber auch nicht**: jeder weitere CI-Lauf hat für
  `org.lwjgl:lwjgl-freetype` weiterhin ausschließlich Maven Central durchsucht,
  egal welches zusätzliche Repo im Skript stand. Das passt zu einem von Loom
  selbst gesetzten `exclusiveContent`-Filter, der die Gruppe `org.lwjgl`
  generell exklusiv auf Maven Central festnagelt (die meisten echten
  LWJGL-Releases liegen dort normal) — und so ein Filter lässt sich von
  einem Build-Skript aus nicht einfach durch Hinzufügen weiterer Repos
  umgehen. Stattdessen jetzt in `build.gradle`: die Jar-Datei direkt beim
  Konfigurieren (nicht über einen Task, damit sie schon da ist, bevor Loom
  selbst früh auflöst) von `libraries.minecraft.net` herunterladen und per
  `resolutionStrategy.dependencySubstitution` gegen genau diese eine
  Koordinate austauschen — umgeht die Repository-Auflösung für dieses eine
  Artefakt komplett. `using(files(...))` direkt hat nicht funktioniert
  (laut CI akzeptiert `using()` nur einen `ComponentSelector`, keine nackte
  `FileCollection`); korrekt ist `using(variant(files(...)) {})`.

## Größte Unsicherheit

Die Methodennamen auf `GuiGraphicsExtractor` selbst habe ich **nicht** angefasst
(`fill`, `drawString`, `drawCenteredString`, `renderOutline`, `renderItem`,
`renderItemDecorations`, `blitSprite`, `fillGradient`, `pose()` mit
`pushMatrix/translate/scale/popMatrix`). Die Fabric-Doku zeigt für das neue
Zeichnen-Tutorial Namen wie `fill`, `outline`, `horizontalLine`, `verticalLine`,
`text`, `blit` — es ist nicht zu 100% klar, ob das echte neue Methodennamen sind
oder nur eine vereinfachte Beschreibung im Tutorial. Falls der Build mit
"cannot find symbol" bei `drawString`/`renderOutline`/etc. fehlschlägt, sind das
wahrscheinlich reine Umbenennungen:

| vermutet alt | vermutet neu |
|---|---|
| `drawString(...)` | `text(...)` |
| `renderOutline(...)` | `outline(...)` |

Alles andere (Module-Logik, Settings/Gson, Farb-Utilities, Mixins, Screens
abseits des Typ-Renames) ist 1:1 aus dem 1.21.11-Code übernommen, der auf `main`
bereits mit offiziellen Mojang-Mappings kompiliert.

Quellen zu den API-Änderungen:
- https://docs.fabricmc.net/26.2/develop/rendering/hud
- https://docs.fabricmc.net/26.2/develop/rendering/gui-graphics
- https://docs.fabricmc.net/ru_ru/26.2/develop/porting/fabric-api (Breaking-Changes-Liste)
