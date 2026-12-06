VClient 1.1.0 - Fabric, Minecraft 1.21.11 (nur Client, keine Cheats)

Bedienung: Rechts-Shift = Menue | C halten = Zoom | Menue -> "HUD bearbeiten" = Elemente verschieben.
Config: .minecraft/config/vclient.json

JAR bauen ohne lokale Installation:
1. Neues GitHub-Repo, kompletten Ordnerinhalt hochladen (inkl. .github).
2. Tab "Actions" -> Workflow "build" (oder "Run workflow").
3. Unter "Artifacts" -> vclient-jar laden. vclient-1.1.0.jar (NICHT -sources) + Fabric API in mods.
Bei Versionsfehlern: gradle.properties mit https://fabricmc.net/develop abgleichen.
