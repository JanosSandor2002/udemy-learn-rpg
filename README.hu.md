[🇬🇧 English](README.md) | 🇭🇺 Magyar

# Learn RPG (Udemy kurzus)

Ez a repó egy **Udemy kurzus** (RPG készítés Godot-ban) alapján készült kódot és haladást tartalmazza. A cél az RPG játékfejlesztés alapvető koncepcióinak és mechanikáinak elsajátítása, a kurzus felépítését leckéről leckére követve.

## A projektről

Ez egy **tanulási/gyakorló projekt** — a kód szorosan követi a kurzus tananyagát, nem egy önálló játéktervezés eredménye. A cél egy szilárd alap felépítése a Godot node-rendszerében, a jelenetek felépítésében és az RPG-kre jellemző gyakori mechanikákban, mielőtt ezeket önálló projektekben alkalmaznám.

## Technológiai stack

- **Motor:** Godot
- **Nyelv:** GDScript

## Feldolgozott témák (folyamatban)

- [ ] Karaktermozgás és animáció
- [ ] Tile-alapú világ / térkép tervezés
- [ ] Harcrendszer
- [ ] NPC interakció és dialógusrendszer
- [ ] Inventory és item rendszer
- [ ] Mentés/betöltés funkció
- [ ] Jelenetváltások a különböző területek között

> Ez a lista a kurzus előrehaladtával frissül.

## Projekt struktúra

```
learn-rpg/
├── assets/          # Sprite-ok, tileset-ek, hangfájlok
├── scenes/          # Godot jelenet fájlok (.tscn)
├── scripts/         # GDScript fájlok (.gd)
├── autoload/        # Globális/singleton szkriptek (game state, event bus, stb.)
└── project.godot    # Godot projekt fájl
```

## A projekt futtatása

1. Töltsd le a [Godot](https://godotengine.org/download) motort
2. Klónozd a repót:
   ```bash
   git clone <repo-url>
   ```
3. Nyisd meg a Godot-ot, kattints az **Import**-ra, és válaszd ki a `project.godot` fájlt
4. Nyomd meg az **F5**-öt (vagy a Play gombot) a futtatáshoz

## A projekt célja

Ez a repó elsősorban **tanulási projektként** létezik, egy strukturált Udemy kurzust követve, hogy gyakorlati, kézzelfogható tapasztalatot szerezzek Godot-ban, mielőtt önálló, eredeti játékprojekteken dolgoznék.

## Licenc

Személyes/oktatási célú projekt — jelenleg nincs újrafelhasználásra licencelve.
