## Save and restore a run

Save the seed and the options code, or a link to the object, never the generated objects. Everything regenerates from text:

```js
import {generateGalaxy, generateAt, linkTo, optionsToCode, optionsFromCode, Preset} from 'universe-generator';

const options = {...Preset.roguelike, systems: 80};
const galaxy = generateGalaxy('run-17', options);
const save = JSON.stringify({seed: 'run-17', options: optionsToCode(options), at: linkTo(galaxy.system(5).address.toString(), options)});
console.log(save);

const loaded = JSON.parse(save);
const again = generateGalaxy(loaded.seed, optionsFromCode(loaded.options));
console.log(again.system(5).name === galaxy.system(5).name, generateAt(loaded.at).name);
```

prints:

```text
{"seed":"run-17","options":"systems=80&weirdness=15&lanes=10&danger=2","at":"v1-run-17/galaxy/system/5?systems=80&weirdness=15&lanes=10&danger=2"}
true Alnilam
```

The options code holds only what differs from the defaults, so the roguelike preset becomes four settings. A link works in the C# package too: `Universe.At` there reads the same text. What the player changed in play is your game's data; save it beside the seed.

## Find a seed

Seeds are cheap to try. This looks for a 30-system galaxy with at least three systems holding an ideal planet:

```js
import {generateGalaxy} from 'universe-generator';

for (let n = 0; n < 1000; n++) {
  const galaxy = generateGalaxy(`hunt-${n}`, {systems: 30});
  const gardens = galaxy.map.filter((entry, i) => galaxy.system(i).planets.some(p => p.habitability === 'Ideal'));
  if (gardens.length >= 3) {
    console.log(`hunt-${n}`, gardens.map(entry => entry.name).join(', '));
    break;
  }
}
```

prints:

```text
hunt-0 HD 219555, Ross 458, 27 Orionis
```

The first seed tried already qualified. To promise a feature in every galaxy instead of searching, use `require` with `Guarantee` flags ([API reference](API-Reference#options)).

## Export to a file

```js
import {writeFileSync} from 'node:fs';
import {generateSystem, toJson} from 'universe-generator';

const json = toJson('starSystem', generateSystem('my-seed'), {indented: true});
writeFileSync('system.json', json);
console.log(json.split('\n').slice(0, 6).join('\n'));
```

prints:

```text
{
  "schema": "universe-generator/1",
  "type": "starSystem",
  "address": "v1-my-seed/system",
  "name": "TOI-1313",
  "star": {
```

The JSON is the C# package's `ToJson()` output, field for field, so files written by either can be read by the other's tools. `{children: true}` on a galaxy also writes every system, which builds them all.

## Your own fields

A hook can add fields of your own with `withCustom`, and `toJson` writes them under `custom`:

```js
import {generateGalaxy, toJson, withCustom} from 'universe-generator';

const owners = ['Ana', 'Bo', 'Cy'];
const hooks = {
  onSystem: system => ({...system, custom: withCustom(system.custom, 'owner', owners[system.planets.length % owners.length])}),
};
const system = generateGalaxy('my-seed', undefined, hooks).system(4);
console.log(system.custom);
console.log(JSON.parse(toJson('starSystem', system)).custom);
```

prints:

```text
{ owner: 'Cy' }
{ owner: 'Cy' }
```

Base the field on the object, as here, and it stays the same every time the object is regenerated. Hooks can also rename objects ([Same seed, same universe](Same-Seed-Same-Universe#hooks-never-move-a-draw)).

More recipes, such as drawing the map as SVG and travel times, are in the [C# wiki](https://github.com/m4bwav/UniverseGenerator/wiki/Recipes); the calls map over as the [table on Versions and upgrading](Versions-and-Upgrading#from-the-c-package) shows. The [demo's source](https://github.com/m4bwav/universe-generator-ts/tree/master/demo) draws a galaxy on a Canvas 2D map.
