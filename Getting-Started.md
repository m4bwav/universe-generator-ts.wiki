## Install

```sh
npm install universe-generator
```

Deno and JSR, once 1.0.0 is published there: `deno add jsr:@m4bwav/universe-generator`. pnpm, yarn and Bun install it from npm like any package. The repository's CI runs the packed tarball under Bun and Deno; this wiki's runs used Node only, so those two are not tested here.

## Each level

Every generator takes a seed and, optionally, options and hooks. A seed is any text up to 200 characters, a number or a bigint.

```js
import {generateUniverse, generateCluster, generateGalaxy, generateSystem, generatePlanet, generateStarNames} from 'universe-generator';

const universe = generateUniverse('my-seed');
console.log('universe:', universe.name);
const cluster = generateCluster('my-seed');
console.log('cluster:', cluster.name, cluster.map.length, 'galaxies');
const galaxy = generateGalaxy('my-seed');
console.log('galaxy:', galaxy.name, galaxy.shape, galaxy.map.length, 'systems');
const system = generateSystem('my-seed');
console.log('system:', system.name, system.planets.length, 'planets');
const planet = generatePlanet('my-seed');
console.log('planet:', planet.summary);
console.log('names:', generateStarNames('my-seed', 3).map(n => n.name).join(', '));
```

prints:

```text
universe: the Pale Reach
cluster: Halcyon Group 9 galaxies
galaxy: Wyvern Galaxy Ring 60 systems
system: TOI-1313 3 planets
planet: 1.3 g, nitrogen air at 0.6 bar, -37 °C; hazard 2
names: HD 45528, HD 19029, Kepler-1971
```

Each level made on its own has its own address (`v1-my-seed/system` here), so `generateSystem('my-seed')` is not the same system as `generateGalaxy('my-seed').system(0)`.

## Large lists open on request

A galaxy's `map` (names, positions, danger) is built at once; each system's star, planets and moons are built the first time you call `galaxy.system(i)`. Clusters (`cluster.galaxy(i)`) and universes (`universe.cluster(i)`) work the same way.

```js
import {generateGalaxy} from 'universe-generator';

const galaxy = generateGalaxy('my-seed', {systems: 2000});
const entry = galaxy.map[1999];
console.log(entry.name, entry.x, entry.y, entry.danger);
console.log(galaxy.system(1999).planets.length);
```

prints:

```text
LHS 1122 -150.775 466.72 6
9
```

## TypeScript

The types ship in the package. The generators take a `Partial<GeneratorOptions>`, so any field you leave out takes the default; `checkOptions` is the exception and wants a whole one, which spreading a preset gives you.

```ts
import {generateGalaxy, Preset, type GeneratorOptions, type StarSystem} from 'universe-generator';

const options: GeneratorOptions = {...Preset.spaceOpera, systems: 120, shape: 'Barred'};
const galaxy = generateGalaxy('my-seed', options);
const system: StarSystem = galaxy.system(31);
console.log(galaxy.name, galaxy.map.length);
console.log(system.name, system.planets[1].descriptor);
```

compiled with TypeScript 6.0.3 (`--strict --module nodenext`), prints:

```text
Wyvern Galaxy 120
LHS 1589 a ringed ice giant far from a red dwarf
```

The C# README prints the same planet description for this seed and these options.

## CommonJS

```js
const {generateSystem} = require('universe-generator');

const system = generateSystem('my-seed');
console.log(system.address.toString(), system.name, system.star.class);
```

prints:

```text
v1-my-seed/system TOI-1313 M
```

## In the browser

The ES module build is one file with no imports, so a page can load it directly. The [demo](https://m4bwav.github.io/universe-generator-ts/) does exactly that with a copy named `universe-generator.mjs`. A CDN that serves npm packages will work once 1.0.0 is published; not tested here.

Next: [API reference](API-Reference), or [Recipes](Recipes) for whole tasks.
