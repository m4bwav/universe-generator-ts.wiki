universe-generator makes universes, galaxy clusters, galaxies, star systems, planets and moons from a seed, for games and fiction, in TypeScript. It is a port of the C# and Unity [UniverseGenerator](https://github.com/m4bwav/UniverseGenerator): the same seed and options give the same output in both, bit for bit, so a C# server and a browser client can share a world by its seed alone. It is not an astronomy simulation: the physics only keeps the descriptions consistent.

```sh
npm install universe-generator
```

```js
import {generateGalaxy} from 'universe-generator';

const galaxy = generateGalaxy('my-seed');
for (let i = 0; i < 3; i++) {
  const system = galaxy.system(i);
  console.log(`${system.name}: ${system.star.class} star, ${system.planets.length} planets, danger ${system.danger}`);
}
```

prints:

```text
HD 147927: K star, 6 planets, danger 9
HD 165595: M star, 1 planets, danger 6
HD 28101: K star, 6 planets, danger 6
```

These are the lines the C# wiki prints for the same seed. The package has no dependencies, ships ES module and CommonJS builds with types, and needs Node 20 or later; Bun, Deno and browsers also run it.

**Not on npm or JSR yet.** Every example in this wiki was run against the package tarball built from master (`npm pack`), which is what 1.0.0 will publish, on Node 24 and Node 20. The examples are run again against the registry when 1.0.0 is out.

## Pages

- [Getting started](Getting-Started): install it, generate each level, TypeScript and CommonJS. Start here.
- [API reference](API-Reference): every export, the options and presets, and the C# names they map to.
- [Same seed, same universe](Same-Seed-Same-Universe): what the seed promise covers, a fingerprint to compare with C#, and what breaks it.
- [Errors and edge cases](Errors-and-Edge-Cases): every refusal with its exact message, and the warnings that never throw.
- [Recipes](Recipes): save and restore a run, find a seed, export JSON, your own fields.
- [Versions and upgrading](Versions-and-Upgrading): releases, and moving code over from the C# package.
- [FAQ](FAQ): short answers, with links to the detail.
- [Development](Development): build, test, the golden files and how a release is made.

## Elsewhere

- [README](https://github.com/m4bwav/universe-generator-ts#readme) and [CHANGELOG](https://github.com/m4bwav/universe-generator-ts/blob/master/CHANGELOG.md)
- [The galaxy demo](https://m4bwav.github.io/universe-generator-ts/): type a seed, pan the map, click a star.
- [The C# wiki](https://github.com/m4bwav/UniverseGenerator/wiki): the fields of every generated record and the plausibility rules, which are the same here in camelCase.
- [Issues](https://github.com/m4bwav/universe-generator-ts/issues)
