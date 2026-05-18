---
"@effect/cli": minor
---

Add `Options.withHidden` to hide a command-line option from the `--help` output.

Hidden options are still parsed normally; they are simply omitted from the help
description list, usage synopsis, and the wizard. This is useful for
experimental flags, internal toggles, or escape hatches that should be
available on the command line without being advertised as part of the public
CLI surface.

```ts
import * as Options from "@effect/cli/Options"

export const experimentalFoo = Options.boolean("experimental-foo").pipe(
  Options.withHidden
)
```
