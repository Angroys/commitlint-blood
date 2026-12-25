# commitlint-blood

Checks commit messages against the [Conventional Commits](https://www.conventionalcommits.org) rules. It is a small rewrite of [commitlint](https://github.com/conventional-changelog/commitlint) in Blood, with the same messages and exit codes, and it needs neither Node nor `node_modules`.

**JavaScript and TypeScript configuration files are not supported.** Write the configuration as JSON or YAML. If the first configuration found is a `.js` or `.ts` file, the tool stops with an error instead of skipping it.

Blood is pre-alpha, so expect rough edges.

> **Not a full copy yet.** This first version does part of what commitlint does. The goal is an exact copy, and the missing parts
> are listed below.

## Build

Needs Blood 0.0.23 on Apple silicon, the Xcode Command Line Tools and `git`.

```sh
blood test
blood load .
blood build cml.main -o commitlint-blood
```

## Use

```sh
echo "feat: add search" | ./commitlint-blood --default-config
./commitlint-blood --from origin/main --to HEAD    # a range of commits
./commitlint-blood --last                          # the newest commit
./commitlint-blood --edit "$1"                     # in a commit-msg hook
```

Without `--default-config`, put this in `.commitlintrc.json`:

```json
{ "extends": ["@commitlint/config-conventional"], "rules": { "header-max-length": [2, "always", 72] } }
```

Exit codes: 0 fine, 1 problems or an error, 9 no rules or bad `--from`/`--to`. With `--strict`: 2 warnings, 3 errors.

## What works

- All 39 rules, the default ignores, and parsing with the `conventionalcommits` and `angular` presets.
- `@commitlint/config-conventional` and `@commitlint/config-angular` are built in. Other JSON files can be extended.
- Configuration in `package.json`, `package.yaml`, `.commitlintrc` and `.commitlintrc.json`, `.yaml` or `.yml`.
- Standard input and every option of the original except `--options`.

## What is missing or different

- No JavaScript or TypeScript configuration, plugins, custom `ignores`, other formatters or presets written in JavaScript.
- No `--options`, no `$import` in configuration files, no lookup of globally installed packages.
- The built-in configurations are always the ones of commitlint 21.3.0, even when another version is installed.
- Errors are one message, without a Node stack trace. Syntax errors in JSON and YAML have less detail.
- `--print-config` always prints JSON and leaves out `path` and `prompt`.
- `--env` with an empty variable reads `.git/COMMIT_EDITMSG`. The original checks the whole history.
- YAML dates stay as written.

## Measured against commitlint 21.3.0

Apple silicon, Node 26, median of 10 runs. The machine was busy, so the times are approximate.

| | commitlint | commitlint-blood |
|---|---|---|
| `--version` | 200 ms | 4 ms |
| One message from standard input | 330 ms | 5 ms |
| 2,000 commits with `--from` | 520 ms | 86 ms |
| Peak memory, one message | 76 MB | 2.8 MB |
| Peak memory, 2,000 commits | 209 MB | 6.9 MB |
| Size | 28 MB of `node_modules`, plus Node | 1.5 MB |

Reports for tens of thousands of random messages, under five configurations, were the same in both. Of 474 command-line cases, 453 matched exactly; the other 21 are error wording, a Node warning, and the differences listed above.

## Credit and licence

MIT, like the original. The rules, messages and patterns come from commitlint by Mario Nebl and its contributors, and from conventional-commits-parser, es-toolkit and lodash. See [LICENSE](LICENSE). This project is not affiliated with commitlint.
