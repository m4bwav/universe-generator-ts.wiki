Everything below is exported from `universe-generator`, in both the ES module and the CommonJS build (the verification run listed the same 40 names in each). Every member is in 1.0.0, the first release. The generated records (`Galaxy`, `StarSystem`, `Planet`, `Moon` and the rest) have the fields of the C# records in camelCase, and enums are string unions with the C# member names (`'Barred'`, `'K'`); the [C# API reference](https://github.com/m4bwav/UniverseGenerator/wiki/API-Reference#generated-records) describes each field.

## Generators

`seed` is a string of up to 200 characters, a number or a bigint (`42`, `42n` and `'42'` are the same seed). `options` is a `Partial<GeneratorOptions>`; `hooks` is a [GeneratorHooks](#hooks-and-custom-fields) object.

| Function | Returns | C# |
|---|---|---|
| `generateUniverse(seed, options?, hooks?)` | `Universe`: nodes, filaments, voids, landmarks, merger; `universe.cluster(i)` | `Universe.Generate` |
| `generateCluster(seed, options?, hooks?)` | `GalaxyCluster`: members, gates, wormholes, sky landmark; `cluster.galaxy(i)` | `GalaxyCluster.Generate` |
| `generateGalaxy(seed, options?, hooks?)` | `Galaxy`: `map`, lanes, regions, factions, points of interest, hazards, monuments, beacons, `warnings`; `galaxy.system(i)` | `Galaxy.Generate` |
| `generateSystem(seed, options?, hooks?)` | `StarSystem`: star and companions, planets, moons, belts, stations, landmarks | `StarSystem.Generate` |
| `generatePlanet(seed, options?, hooks?)` | `Planet` | `Planet.Generate` |
| `generateStarNames(seed, count = 1, starClass?, options?)` | `StarName[]`; `count` is 1 to 1000 (`maxStarNames`) | `StarName.Generate` |
| `generateStarName(seed, starClass?, options?)` | one `StarName` | |
| `generateAt(address, options?, hooks?)` | whatever the address or link names (`AddressedObject`) | `Universe.At` |
| `linkTo(address, options)` | the address with the options after a `?` | `Universe.Link` |

`galaxy.system(i)`, `cluster.galaxy(i)` and `universe.cluster(i)` build the child on first use and throw a `RangeError` for an index out of range. `void.system(i)` with `void.systemCount` does the same for a cosmic void.

## Options

| Field | Default | Accepted |
|---|---|---|
| `systems` | 60 | 1 to 2000 (`maxSystems`) |
| `shape` | `'Auto'` | `'Auto'`, `'Spiral'`, `'Barred'`, `'Elliptical'`, `'Ring'`, `'Irregular'`, `'Colliding'`, `'Starburst'`, `'Clustered'` |
| `arms` | `undefined` (the generator picks) | 2 to 4 |
| `extraLanes` | 25 | 0 to 100 |
| `dangerShift` | 0 | -5 to 5 |
| `weirdness` | 5 | 0 to 100 |
| `maxPlanetsPerSystem` | 12 | 0 to 20 |
| `starMix` | `'Game'` | `'Game'`, `'Plausible'` |
| `names` | `'Catalogue'` | `'Catalogue'`, `'Invented'` |
| `clusterKind` | `'Auto'` | `'Auto'`, `'Group'`, `'Cluster'` |
| `epoch` | `'Auto'` | `'Auto'`, `'Young'`, `'Mature'`, `'Old'` |
| `require` | 0 | `Guarantee` flags joined with `\|` |
| `tables` | `undefined` | the id of registered `GeneratorTables` |

`Guarantee` holds the C# enum's numbers: `None` 0, `GardenWorld` 1, `OceanWorld` 2, `PrecursorSite` 4, `BlueStar` 8, `Giant` 16, `WhiteDwarf` 32, `NeutronStar` 64, `BlackHole` 128, `SunLikeStar` 256.

| Function | Does |
|---|---|
| `resolveOptions(partial?)` | fills in the defaults and validates |
| `validateOptions(options)` | throws the `RangeError` a generator would throw |
| `checkOptions(options)` | lists valid settings that change nothing or read badly, as `GeneratorWarning`s; takes a whole `GeneratorOptions` |
| `optionsToCode(options)` | writes the options that differ from the defaults as a short query string |
| `optionsFromCode(code)` | reads that string back into whole options |

### Presets

`Preset` is a frozen object of whole option sets, the same as the C# `Preset` class:

```js
import {Preset} from 'universe-generator';

for (const [name, options] of Object.entries(Preset)) {
  console.log(name, options.systems, options.shape, options.starMix, options.weirdness);
}
```

prints:

```text
default 60 Auto Game 5
spaceOpera 60 Auto Game 10
plausible 60 Auto Plausible 1
pocket 20 Auto Game 5
roguelike 30 Auto Game 15
cozy 40 Auto Game 3
epic 300 Auto Game 5
```

### Option codes

```js
import {optionsToCode, optionsFromCode, Preset} from 'universe-generator';

const code = optionsToCode({...Preset.default, systems: 120, shape: 'Barred', weirdness: 10});
console.log(code);
console.log(optionsFromCode(code).systems);
```

prints:

```text
systems=120&shape=barred&weirdness=10
120
```

## Addresses

Every generated object has an `address` (an `Address`; `toString()` gives text such as `v1-my-seed/galaxy/system/31/planet/1`). `Address.tryParse(text)` returns `{address}` or `{error}` and never throws.

```js
import {Address, generateAt, linkTo} from 'universe-generator';

console.log(Address.tryParse('v1-my-seed/galaxy/system/31/planet/1').address?.toString());
console.log(Address.tryParse('my-seed/galaxy').error);
const link = linkTo('v1-my-seed/galaxy/system/31', {systems: 120});
console.log(link);
console.log(generateAt(link).name);
```

prints:

```text
v1-my-seed/galaxy/system/31/planet/1
An address starts with v, the generator version and a dash, as in v1-my-seed/galaxy; got "my-seed".
v1-my-seed/galaxy/system/31?systems=120
LHS 1589
```

`generatorVersion` is 1, the `v1` in every address. `rootSeed(version, seed, root)` gives the 64-bit seed of a root object as a bigint.

## JSON export

`toJson(type, value, {indented, children})` writes the same JSON as the C# `ToJson()`. `type` is the record's export name: one of `'universe'`, `'galaxyCluster'`, `'cosmicVoid'`, `'galaxy'`, `'starSystem'`, `'planet'`, `'moon'`, `'belt'`, `'station'` (`exportSchema` holds their fields). `children: true` writes every child too, which for a galaxy means building all its systems. See [Recipes](Recipes#export-to-a-file).

## Hooks and custom fields

`GeneratorHooks` is a plain object of optional functions `{onPlanet, onSystem, onGalaxy, onCluster, onUniverse}`. Each takes the object just made and returns the object to keep; returning `null` or `undefined` throws a `TypeError`. Every generated record has an optional `custom` field, and `withCustom(custom, name, value)` returns a copy with one string field added, which `toJson` exports. See [Same seed, same universe](Same-Seed-Same-Universe#hooks-never-move-a-draw) and [Recipes](Recipes#your-own-fields).

## Tables

`GeneratorTables.fromJson(json)` reads editable weight tables (`tablesSchema` is their JSON Schema, `tableIds` the table names), and `GeneratorTables.register(tables)` makes them usable as `options.tables`. Register them in every program that reads a galaxy made with them.

## Units and distances

```js
import {Units, Distances} from 'universe-generator';

console.log(Units.length(1, 'AstronomicalUnits', 'Kilometres'));
console.log(Units.temperature(288, 'Kelvin', 'Celsius'));
console.log(Object.keys(Distances));
```

prints:

```text
149597870.7
14.850000000000023
[
  'galaxyUnitLightYears',
  'clusterUnitLightYears',
  'universeUnitLightYears',
  'lightYears',
  'laneDays',
  'travelDays'
]
```

`Units.length`, `Units.mass`, `Units.time` and `Units.temperature` replace the C# `Units.Convert` overloads; an unknown unit is a `RangeError`. The conversions are plain doubles, so expect float noise such as the `14.850000000000023` above. `Units.map` and `Distances` turn map coordinates into light years and travel days per level (`MapLevel`).

## Lower-level exports

`Pcg32`, `Seeds`, `DMath`, `JsonWriter`, `drawInventedName`, `generateGalaxyExtras`, `frontierTheme`, `starClasses`, `humanSpecies` and `maxTablesIdLength` are the building blocks the generators use, exported as the C# package exports them.
