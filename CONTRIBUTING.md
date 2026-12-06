# Contributing to Setup ZZ

Use the repository's issue forms for bugs and feature requests. Follow the [code of conduct](CODE_OF_CONDUCT.md) and report vulnerabilities through the [security policy](SECURITY.md).

1. Fork and clone the repository, then create a branch.
2. Update `action.yml` and the [usage docs](docs/usage.md) together if inputs or supported platforms change.
3. In a GitHub Actions workflow, check out your branch with `actions/checkout` and run the local action with `uses: ./`. Set `version` to a published ZZ tag and run `zz --version` in a later step. Test the default input and any affected platform before submitting an installer change.
4. Open a pull request and include the workflow runs or checks you used to verify it.
