The repository has no issues yet; these are the questions the README, the code and the verification runs raise.

## Does it give the same universe as the C# package?

Yes, for the same seed, options, tables and hooks. The tests compare both builds with the C# package's 18 golden files, and a full galaxy's JSON gives the same SHA-256 fingerprint in both. See [Same seed, same universe](Same-Seed-Same-Universe#a-fingerprint-to-compare-with-c).

## Can a C# server and a browser client share a world?

Yes: send the seed and the options code, or a link from `linkTo`, and each side regenerates the same objects. See [Recipes](Recipes#save-and-restore-a-run).

## Where do I install it from?

npm (`npm install universe-generator`) or JSR (`deno add jsr:@m4bwav/universe-generator`), both at 1.1.0 (first released 2026-11-08). To try it without installing, use the [demo](https://m4bwav.github.io/universe-generator-ts/).

## Are 42, 42n and "42" the same seed?

Yes; a number or bigint seed is its decimal text. "My-Seed" and "my-seed" are not: seeds are exact text. See [Same seed, same universe](Same-Seed-Same-Universe#seeds-that-look-alike).

## How big can a galaxy be, and is it slow?

From 1 to 2000 systems. The map is built at once, and each system the first time you read it. This wiki did not time it.

## Does it run in the browser, Deno and Bun?

The library uses no Node or browser APIs, and its ES module build is a single file. The demo runs it in the browser, and the repository's CI runs the packed tarball under Bun and Deno. This wiki's runs used Node 24 and Node 20 only.

## Does it throw?

Only on bad input, before anything is generated. Generation itself never throws; problems it works around are warnings. See [Errors and edge cases](Errors-and-Edge-Cases).

## Does it have dependencies?

None at runtime.

## Where are the fields of each record described?

In the [C# API reference](https://github.com/m4bwav/UniverseGenerator/wiki/API-Reference#generated-records): the fields are the same, in camelCase. The C# [plausibility rules](https://github.com/m4bwav/UniverseGenerator/wiki/Plausibility-Rules) apply unchanged.
