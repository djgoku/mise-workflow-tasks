# mise-workflow-tasks

Shared [mise](https://mise.jdx.dev) tasks that generate GitHub Actions workflows from
[Pkl](https://pkl-lang.org).

| Task | What it does |
| --- | --- |
| `generate-workflows` | Renders the workflow YAML from `.github/index.pkl` |
| `check-workflows` | Fails if the committed YAML differs from what the Pkl sources generate |

## Use the tasks in a repo

Add the include to the repo's `mise.toml`, and pin it to a commit:

```toml
[settings]
experimental = true # mise requires this for git includes

[task_config]
includes = [
  "mise-tasks", # the list replaces mise's default task directories, so name yours
  "git::https://github.com/djgoku/mise-workflow-tasks.git//tasks?ref=<commit>",
]
```

The repo needs these files:

- `.github/PklProject` pins the `com.github.actions` and `pkl.github.dependabotManagedActions`
  packages. After you change it, run `pkl project resolve .github/`.
- `.github/index.pkl` amends `DependabotManagedActions.pkl` and maps each output file to its source.
- `.github/workflows/*.pkl` holds the workflow sources.

[vzbeam](https://github.com/djgoku/vzbeam) has a working example.
