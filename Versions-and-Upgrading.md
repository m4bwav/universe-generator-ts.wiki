## Releases

| Version | Date | Notes |
|---|---|---|
| 1.1.0 | 2026-11-08 | `checkOptions` takes partial options; a missing seed throws `TypeError: A seed is required (a string, number or bigint)`. No output changes. |
| 1.0.0 | 2026-11-08 | The whole public API of the C# UniverseGenerator 1.0.0, bit-exact with its 18 golden files. |

Releases are published to npm as `universe-generator` and to JSR as `@m4bwav/universe-generator` by the repository's release workflow, from GitHub Actions with no stored token (npm trusted publishing and JSR's OIDC publishing), and checked after release by `verify-published.yml`.

Generator version 1 (`v1-` addresses) is the C# package's version 1, so every seed and address from UniverseGenerator 1.x means the same thing here.

## From the C# package

The API is the C# one with JavaScript names:

| C# | TypeScript |
|---|---|
| `Galaxy.Generate(seed, options)` | `generateGalaxy(seed, options)` |
| `Preset.SpaceOpera with { Systems = 120 }` | `{...Preset.spaceOpera, systems: 120}` |
| `galaxy.Systems[i]`, `galaxy.System(i)` | `galaxy.system(i)` |
| `Universe.At(address, options)` | `generateAt(address, options)` |
| `Universe.Link(address, options)` | `linkTo(address, options)` |
| `Address.TryParse(text, out a, out error)` | `Address.tryParse(text)` returns `{address}` or `{error}` |
| `options.ToCode()`, `GeneratorOptions.FromCode(code)`, `options.Check()` | `optionsToCode`, `optionsFromCode`, `checkOptions` |
| `obj.ToJson()` | `toJson('galaxy', obj)` |
| `Units.Convert(value, from, to)` | `Units.length`, `Units.mass`, `Units.time`, `Units.temperature` |
| `Species.Human` | `humanSpecies` |
| `new GeneratorHooks { OnSystem = ... }` | `{onSystem: ...}` |
| `ArgumentException` | `RangeError`, or `SyntaxError` for unreadable text, with the same message |
| enums | string unions with the C# member names (`'Barred'`, `'K'`) |
| `Guarantee` flags | `Guarantee` numbers, joined with `\|` |

Change a record with a spread (`{...system, name}`) where C# uses `with`. The messages match C# apart from .NET's `(Parameter ...)` suffix and a missing seed ([Errors and edge cases](Errors-and-Edge-Cases)).
