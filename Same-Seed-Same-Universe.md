The seed promise: a seed, the options and the generator version (the `v1` in every address) give the same output here as in the C# and Unity UniverseGenerator 1.0.0, on every runtime and platform. A change that would alter any seed's output must add a generator version and keep the old one.

The evidence: the repository's tests compare both builds of the package with all 18 golden files of the C# package, in CI on Node 20, 22, 24 and 26 on Linux and Node 24 on Windows and macOS. This page's examples are the C# wiki's [Same seed, same galaxy](https://github.com/m4bwav/UniverseGenerator/wiki/Same-Seed-Same-Galaxy) examples in TypeScript, and they print the same values.

## Twice, and a part alone

```js
import {generateGalaxy, generateAt, toJson} from 'universe-generator';

const first = toJson('galaxy', generateGalaxy('my-seed'), {children: true});
const second = toJson('galaxy', generateGalaxy('my-seed'), {children: true});
console.log(first === second);

const inPlace = generateGalaxy('my-seed').system(31);
const alone = generateAt(inPlace.address.toString());
console.log(toJson('starSystem', inPlace) === toJson('starSystem', alone));
```

prints:

```text
true
true
```

## A fingerprint to compare with C#

`toJson(..., {children: true})` writes every field of the galaxy and of all its systems. Its hash is a fingerprint of the whole galaxy:

```js
import {createHash} from 'node:crypto';
import {generateGalaxy, toJson} from 'universe-generator';

const json = toJson('galaxy', generateGalaxy('my-seed'), {children: true});
const hash = createHash('sha256').update(json, 'utf8').digest('hex').toUpperCase();
console.log(`${json.length} characters, SHA-256 ${hash.slice(0, 16)}...`);
```

prints, on Node 24 and Node 20 alike:

```text
909995 characters, SHA-256 D486B72BA56ACAEF...
```

The C# wiki prints `909995 characters, SHA-256 D486B72BA56ACAEF...` for the same galaxy on .NET 10 and .NET Framework 4.8. Run it on your own machine: the same line means you have the same galaxy.

## Seeds that look alike

Seeds are exact text. Case and spaces make a different seed, and a space is escaped as `%20` in the address. A number or bigint seed is its decimal text, so `42`, `42n` and `'42'` are one seed.

```js
import {generateGalaxy} from 'universe-generator';

for (const seed of ['my-seed', 'My-Seed', 'my-seed ', 'hello world', 42, 42n, '42']) {
  const galaxy = generateGalaxy(seed);
  console.log(JSON.stringify(String(seed)), typeof seed, galaxy.address.toString(), galaxy.name, galaxy.map[0].name);
}
```

prints:

```text
"my-seed" string v1-my-seed/galaxy Wyvern Galaxy HD 147927
"My-Seed" string v1-My-Seed/galaxy Pallas Galaxy 5 Trianguli
"my-seed " string v1-my-seed%20/galaxy Quill Galaxy HD 129976
"hello world" string v1-hello%20world/galaxy Wyvern Galaxy Southern Crab
"42" number v1-42/galaxy Halcyon Galaxy TOI-3175
"42" bigint v1-42/galaxy Halcyon Galaxy TOI-3175
"42" string v1-42/galaxy Halcyon Galaxy TOI-3175
```

Galaxy names come from a fixed list, so two seeds can share one ("my-seed" and "hello world" both make a Wyvern Galaxy) and still be different galaxies. Trim or normalise typed seeds yourself if "My-Seed" and "my-seed " should be one world.

## Options are part of the answer

`dangerShift`, `extraLanes` and `arms` change values after every draw, so `dangerShift` moves danger and nothing else. `systems` makes a different galaxy: its first system keeps the name but not the danger.

```js
import {generateGalaxy} from 'universe-generator';

const plain = generateGalaxy('my-seed');
const shifted = generateGalaxy('my-seed', {dangerShift: 2});
const bigger = generateGalaxy('my-seed', {systems: 61});
console.log(plain.map[0].name, shifted.map[0].name, bigger.map[0].name);
console.log('danger', plain.map[0].danger, shifted.map[0].danger, bigger.map[0].danger);
console.log(plain.map.every((a, i) => a.name === shifted.map[i].name && a.x === shifted.map[i].x));
```

prints:

```text
HD 147927 HD 147927 HD 147927
danger 9 10 7
true
```

Danger stays within 1 to 10, so 9 shifted by 2 shows as 10.

## Hooks never move a draw

Hooks run after an object is made, so they can rename or tag it without changing anything else:

```js
import {generateGalaxy} from 'universe-generator';

const hooks = {onSystem: s => ({...s, name: 'New ' + s.name})};
const plain = generateGalaxy('my-seed').system(0);
const hooked = generateGalaxy('my-seed', undefined, hooks).system(0);
console.log(plain.name, '/', hooked.name);
console.log(JSON.stringify(plain.star) === JSON.stringify(hooked.star) && plain.planets.length === hooked.planets.length);
```

prints:

```text
HD 147927 / New HD 147927
true
```

Pass the same hooks to `generateAt` and it runs them again on what it regenerates.

## What breaks the promise

- A different seed text, different options, or different tables registered under the same id.
- A hook that gives different results for the same object (one that reads the clock or `Math.random`): its own fields only.
- A future generator version: a `v2-` address is refused by this package ([errors](Errors-and-Edge-Cases)).

## How it is kept

The port follows the C# [determinism rules](https://github.com/m4bwav/UniverseGenerator/blob/master/kb/rules/determinism.md): PCG32 draws with SplitMix64 and FNV-1a seeding, done in `bigint`-exact 64-bit arithmetic; one stream per purpose; integer decisions; and maths from `+ - * /` and square root only, with `exp`, `log`, `pow`, `sin`, `cos` and `atan2` rebuilt from those (`DMath`) instead of `Math`, whose results engines are free to approximate. The golden files under `test/golden/v1/` are copied from the C# tag and a CI script checks they were never edited.
