# WarThunder-Map-Database

Open, community-maintained database mapping War Thunder minimap perceptual hashes (`average_hash`) to map names. Free to use for any tool, overlay, Discord Rich Presence, or telemetry project.

## Format (`maps.json`)

```json
{
  "version": 1,
  "maps": {
    "0707937f153ccc5d": "Kursk"
  }
}
```

- Keys are 16-character lowercase hex 64-bit `average_hash` values matching `PIL` / `imagehash.average_hash` (Rec.601 luma + `Lanczos3` `8x8` resize) computed from War Thunder's local `http://127.0.0.1:8111/map.img`.
- Recommended matching threshold: Hamming distance `<= 3` (`(h1 ^ h2).count_ones() <= 3`).

## Coverage Status

- **Seeded hashes:** 102 entries (93 unique map names)
- **Covered from unique map list:** 90 / 194

## Missing Maps

### Ground (7)
- [ ] Surroundings of Volokolamsk
- [ ] Arctic. Pier
- [ ] Arctic. Polar Base
- [ ] Poland (winter)
- [ ] Ardennes (winter)
- [x] North Holland
- [ ] Attica
- [ ] Darwin Hill

### Air (73)
- [ ] Mozdok. Winter 1943
- [ ] Latish Convoy
- [ ] The Last Battle of Khalkhyn Gol
- [ ] Essen
- [ ] Port Moresby
- [ ] Attack on Wake Island
- [ ] Consolidation of positions on Sicily
- [ ] Counteroffensive
- [ ] Yoo Passage
- [ ] Henan Province
- [ ] Bastogne
- [ ] Battle for Bastogne
- [ ] Near East
- [ ] Lake Ladoga
- [ ] Ladoga
- [ ] Counterstrike under Smolensk
- [ ] Smolensk. 1941
- [ ] Smolensk. 1943
- [ ] Cochinchina
- [ ] Central Tunisia
- [ ] Battle of Tunisia
- [ ] Norway
- [ ] Landing to Malta
- [ ] Battle at Malta
- [ ] Midway
- [ ] Moscow 1941
- [ ] Moscow. 42nd kilometer
- [ ] Moscow. Naro-Fominsk
- [ ] Moscow. Serpukhov
- [ ] Berlin. Summer 1945
- [ ] Zhengzhou
- [ ] China Civil War 1946
- [ ] Road to Grozny
- [ ] Defending Stalingrad
- [ ] Winter Stalingrad
- [ ] Saipan
- [ ] Battle for Spain
- [ ] Boulogne-sur-Mer
- [ ] Bulge
- [ ] El Alamein
- [ ] Hürtgen
- [ ] Hürtgen. Second Battle
- [ ] France 1944
- [ ] Operation Iskra
- [ ] Operation "Uranus"
- [ ] Denmark
- [ ] Kamchatka. East
- [ ] Mysterious Valley
- [ ] Mysterious Valley. Spaceport
- [ ] Falkland Islands
- [ ] Krymsk. Summer 1945
- [ ] Preparation for landing on Hokkaido
- [ ] Oahu
- [ ] Military Exercise on Oahu
- [ ] Canyon, Africa
- [ ] Rice Terraces
- [ ] Ireland
- [ ] Mountain Ridge, China
- [ ] African Island, Crater
- [ ] Pacific Hidden Base
- [ ] Fjords
- [ ] Top of the World
- [ ] Grave Robbers' Cliffs
- [ ] Guam
- [ ] Deserted Coast
- [ ] Iron Range
- [ ] Green Ridge
- [ ] Coast of France
- [ ] Greece
- [ ] Guiana Highlands
- [ ] Aleutian Islands
- [ ] Mountain Valleys
- [ ] Volcano Valley

### Naval (28)
- [ ] African Gulf
- [ ] Fiji
- [ ] Green mountains gulf
- [ ] Black Sea Port
- [ ] Fuego islands
- [ ] Palau islands
- [ ] Aleutian Islands
- [ ] South Kvarken
- [ ] Arabian sea
- [ ] Ireland Bay
- [ ] North sea
- [ ] Norway
- [ ] Mediterranean port
- [ ] Volcanic Island
- [ ] Japanese port
- [ ] South Africa
- [ ] New Zealand Cape
- [ ] Drowned City
- [ ] Vyborg Bay
- [ ] Golden Bay
- [ ] Franz Josef Land
- [ ] Bering Sea
- [ ] North port
- [ ] Andaman sea
- [ ] Coral Islands
- [ ] La Manche
- [ ] Midway
- [ ] Denmark
