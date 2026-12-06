# Using Setup ZZ

Use `zz-pkg/action-setup@v1` to select the action's major version. Set `with.version` to select the ZZ binary release independently. Pin that input to a published tag for repeatable CI installs. Omit it to use the latest stable GitHub Release.

The action downloads an archive for the runner and adds the extracted ZZ binary to the job's PATH. Run `zz --version` in a later step to verify the installation.

| Runner platform | Architectures |
| --- | --- |
| Linux with glibc or musl | x64, ARM64 |
| macOS | x64, ARM64 |
| Windows | x64, ARM64 |

Unix runners need Bash, curl, and tar. Windows runners need PowerShell. All runners need network access to the ZZ GitHub Release assets.

If installation fails, check whether the requested ZZ release includes an archive for your runner's operating system, architecture, and Linux libc where applicable. When filing a bug, include the failing workflow step and the action and ZZ versions.

For a new project, run `zz install` and commit the generated lockfile before using `zz install --frozen-lockfile` in CI.
