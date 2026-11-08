universe-generator refuses bad input before it generates anything, with the C# package's message. Where C# throws `ArgumentException`, this package throws `RangeError`; text it cannot read (an option code, an address) is a `SyntaxError`. Once generation starts it never throws: settings that are valid but read badly are warnings, returned as values.

## What is refused

```js
import {generateGalaxy, generateStarNames, generateAt, optionsFromCode, GeneratorTables} from 'universe-generator';

function attempt(what, action) {
  try {
    action();
    console.log(`${what}: no error`);
  } catch (error) {
    console.log(`${what}: ${error.name}: ${error.message}`);
  }
}

attempt('systems 0', () => generateGalaxy('my-seed', {systems: 0}));
attempt('systems 2001', () => generateGalaxy('my-seed', {systems: 2001}));
attempt('weirdness 101', () => generateGalaxy('my-seed', {weirdness: 101}));
attempt('arms 5', () => generateGalaxy('my-seed', {arms: 5}));
attempt('dangerShift 6', () => generateGalaxy('my-seed', {dangerShift: 6}));
attempt('a 201-character seed', () => generateGalaxy('a'.repeat(201)));
attempt('an empty seed', () => generateGalaxy(''));
attempt('no seed', () => generateGalaxy(undefined));
attempt('system(60) of 60', () => generateGalaxy('my-seed').system(60));
attempt('an unknown level', () => generateAt('v1-my-seed/galaxy/nebula/0'));
attempt('system 60 of 60', () => generateAt('v1-my-seed/galaxy/system/60'));
attempt('generator version 2', () => generateAt('v2-my-seed/galaxy'));
attempt('a link and options', () => generateAt('v1-my-seed/galaxy?systems=120', {systems: 120}));
attempt('an unknown option code', () => optionsFromCode('systems=120&colour=red'));
attempt('unregistered tables', () => generateGalaxy('my-seed', {tables: 'nobody-registered-this'}));
attempt('star names 0', () => generateStarNames('my-seed', 0));
attempt('star names 1001', () => generateStarNames('my-seed', 1001));
attempt('tables from broken JSON', () => GeneratorTables.fromJson('{'));
```

prints on Node 24:

<!-- outputs: node>=24 -->
```text
systems 0: RangeError: Systems must be 1 to 2000; you asked for 0.
systems 2001: RangeError: Systems must be 1 to 2000; you asked for 2001.
weirdness 101: RangeError: Weirdness must be 0 to 100; you asked for 101.
arms 5: RangeError: Arms must be 2 to 4; you asked for 5.
dangerShift 6: RangeError: DangerShift must be -5 to 5; you asked for 6.
a 201-character seed: RangeError: A seed must be at most 200 characters; yours has 201.
an empty seed: no error
no seed: TypeError: A seed is required (a string, number or bigint); got undefined.
system(60) of 60: RangeError: This galaxy has 60 systems, numbered 0 to 59; you asked for 60.
an unknown level: RangeError: Below v1-my-seed/galaxy comes a system; the address has "nebula".
system 60 of 60: RangeError: v1-my-seed/galaxy has 60 systems (numbered 0 to 59); the address asks for system 60. Were the same options passed as when it was generated?
generator version 2: RangeError: This package generates version 1; the address asks for version 2.
a link and options: RangeError: This link carries its options after the ?; pass a link or options, not both.
an unknown option code: SyntaxError: "colour" is not a setting; the settings are systems, shape, starmix, weirdness, planets, cluster, epoch, arms, lanes, danger, names, require, tables.
unregistered tables: RangeError: No tables are registered as "nobody-registered-this"; call GeneratorTables.register first.
star names 0: RangeError: Count must be 1 to 1000; you asked for 0.
star names 1001: RangeError: Count must be 1 to 1000; you asked for 1001.
tables from broken JSON: SyntaxError: Expected property name or '}' in JSON at position 1 (line 1 column 2)
```

The messages are the C# ones, without .NET's `(Parameter 'Systems')` suffix. Two lines differ from C# in kind:

- **No seed.** C# says `A seed is any text, such as "my-seed" or "42"; it cannot be null.` Here a missing seed fails inside the seed hashing with the engine's `TypeError`. TypeScript callers are stopped by the types; plain JavaScript callers who pass user input should check for `undefined` themselves.
- **Broken tables JSON** is read with `JSON.parse`, so the message is the engine's. Node 20 prints the same line without `(line 1 column 2)`.

### What to take from it

- **Catch `RangeError` and `SyntaxError`** around anything that takes user input: options, seeds, addresses, links and option codes.
- **An empty seed is a seed.** Only seeds over 200 characters (`maxSeedLength`) are refused.
- **An address that worked can fail with other options.** An address does not carry options, a link does ([Recipes](Recipes#save-and-restore-a-run)).
- **A link carries its own options**, so `generateAt(link, options)` is refused rather than guessing which to use.
- **Tables must be registered first** in every program that reads a galaxy made with them.

## Warnings, never errors

`checkOptions(options)` lists settings that are valid but change nothing or read badly, and `galaxy.warnings` says what generation had to change. Each is `{code, message}`:

```js
import {checkOptions, generateGalaxy, Guarantee, Preset} from 'universe-generator';

for (const w of checkOptions({...Preset.default, shape: 'Ring', arms: 3})) {
  console.log(`${w.code}: ${w.message}`);
}

for (const w of checkOptions({...Preset.default, shape: 'Spiral', systems: 12})) {
  console.log(`${w.code}: ${w.message}`);
}

for (const w of generateGalaxy('my-seed', {maxPlanetsPerSystem: 0, require: Guarantee.GardenWorld}).warnings) {
  console.log(`${w.code}: ${w.message}`);
}
```

prints:

```text
ArmsIgnored: Arms = 3 changes nothing: a ring galaxy has no arms.
ShapeTooSmall: A spiral galaxy of 12 systems: arms read on a map only from 80 systems.
GuaranteeUnmet: Require GardenWorld is not met: no system has a temperate rocky planet to hold it.
```

Since 1.1.0, `checkOptions` takes partial options like the generators: `checkOptions({shape: 'Ring', arms: 3})` returns one `ArmsIgnored` warning. In 1.0.0 it wanted whole options and threw `RangeError: Weirdness must be 0 to 100; you asked for undefined.`

The warning codes are `SystemsTrimmed`, `ArmsIgnored`, `ShapeTooSmall`, `NameNumbered` and `GuaranteeUnmet`.

## Edge cases

- **`systems` from 1 to 2000.** Systems are built when first read, so a large galaxy costs little until you open it.
- **`maxPlanetsPerSystem: 0`** is accepted; a guarantee that needs a planet then warns, as above.
- **`arms` is `undefined` by default**, which lets the generator choose; on shapes without arms it is ignored with a warning.
- **`generateStarNames(seed, count)`** takes 1 to 1000.
- **Option codes** are lowercase `name=value` pairs joined by `&`; an unknown name is refused with the list of known ones.
