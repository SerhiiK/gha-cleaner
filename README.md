# 🚀 GitHub Action Cleaner

Clean disk space on GitHub runners by removing unused tools, SDKs, browsers, and runtimes.

## Usage

```yaml
steps:
  - uses: SerhiiK/gha-cleaner@v1.0
    with:
      remove-browsers: "true"
      remove-languages: "true"
      remove-tools: "true"
```

## Inputs

| Input | Default | Description |
| --- | --- | --- |
| `remove-all` | `"false"` | Remove all supported languages, SDKs, tools, and browsers. |
| `remove-android-sdk` | `"true"` | Remove Android SDK at `/usr/local/lib/android/sdk`. |
| `remove-browsers` | `"false"` | Remove Chromium, Edge, and Firefox. |
| `remove-languages` | `"false"` | Remove JVM, .NET, Swift, GHCup, Rust, Julia. |
| `remove-tools` | `"false"` | Remove Azure CLI, Google SDKs, pipx, hosted toolcache, Microsoft tools. |
| `remove-powershell` | `"true"` | Remove PowerShell. |

## Remove all vs granular inputs

- Use `remove-all` when you want maximum free space and your workflow does not rely on any preinstalled tooling.
- Use granular inputs when you need to keep specific runtimes or SDKs available for later steps.

## Examples

See the `examples` folder for ready-to-use workflows.

## Safety notes

- This action permanently removes preinstalled software from the runner.
- Use the granular inputs if your workflow needs specific runtimes or SDKs.
- `remove-all` is the most aggressive option; it can break builds that rely on removed tools.

## Troubleshooting

- "No space left on device" still appears: add more removals or delete build artifacts and caches.
- Build fails after cleanup: re-enable required runtimes by disabling the relevant inputs.
- Disk space looks unchanged: ensure the job runs on `ubuntu-22.04` or `ubuntu-24.04` and the step executed.
