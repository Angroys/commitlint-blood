# commitlint-blood: a commitlint alternative in Blood for checking Conventional Commits messages

commitlint-blood is an independent rewrite of [commitlint](https://github.com/conventional-changelog/commitlint) in [Blood](https://github.com/anomalyco/blood) that checks commit messages against the [Conventional Commits](https://www.conventionalcommits.org) rules with the same messages and exit codes. It is for developers who lint commits in git hooks or scripts and want fast startup without installing Node or `node_modules`. JavaScript and TypeScript configuration files are not supported: configurations must be written as JSON or YAML, and if the first configuration found is a `.js` or `.ts` file, the tool stops with an error instead of skipping it. Blood is pre-alpha and this first version is not a full copy of commitlint yet, so expect rough edges.

**JavaScript and TypeScript configuration files are not supported.** Write the configuration as JSON or YAML. If the first configuration found is a `.js` or `.ts` file, the tool stops with an error instead of skipping it.

> **Not a full copy yet.** This first version does part of what commitlint does. The goal is an exact copy, and the missing parts
> are listed below.

Part of [Mac on Blood](https://github.com/Angroys/mac-on-blood), a collection of open source tools and Python libraries rebuilt in Blood.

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

## Questions

### Can commitlint-blood replace commitlint in git hooks and repositories?

It implements all 39 rules, built-in commitlint 21.3.0 conventional and angular configs, JSON and YAML configuration files, and matched 453 of 474 tested CLI cases. However, Blood is pre-alpha and this is a partial first version: it does not support JavaScript or TypeScript configs, plugins, custom ignores, JavaScript presets, custom formatters, --options, $import, or global package lookups. Building it currently requires Blood 0.0.23, git, and the Xcode Command Line Tools on Apple silicon.

### How fast is commitlint-blood compared to Node commitlint?

In measurements by this project against commitlint 21.3.0 on Apple silicon with Node 26, checking one commit message from standard input took 5 ms and 2.8 MB peak memory versus 330 ms and 76 MB for commitlint. Checking 2,000 commits with --from took 86 ms and 6.9 MB versus 520 ms and 209 MB. The binary is 1.5 MB compared to 28 MB of node_modules plus Node.

### What configuration files does commitlint-blood accept compared to commitlint?

It reads configuration from package.json, package.yaml, .commitlintrc, and .commitlintrc.json, .yaml, or .yml, and ships with @commitlint/config-conventional and @commitlint/config-angular from commitlint 21.3.0 built in. You can also use --default-config or extend other local JSON files. If the first configuration file found is a .js or .ts file, commitlint-blood stops with an error instead of skipping it.
