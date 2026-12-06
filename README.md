# Setup ZZ

Install [ZZ](https://github.com/zz-pkg/zz), an npm-compatible package manager, on a GitHub Actions runner.

```yaml
steps:
  - uses: actions/checkout@v4
  - uses: zz-pkg/action-setup@v1
    with:
      version: v0.1.0
  - run: zz install --frozen-lockfile
```

The example requires a committed ZZ lockfile. The optional `version` input defaults to `latest` and also accepts an exact ZZ release tag such as `v0.1.0`.

- [Usage and supported runners](docs/usage.md)
- [Contributing](CONTRIBUTING.md)
- [Code of conduct](CODE_OF_CONDUCT.md)
- [Security policy](SECURITY.md)
- [GitHub repository setup guide](https://github.com/zz-pkg/zz/blob/main/docs/github-setup.md)
- [MIT license](LICENSE)
