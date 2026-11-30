# mirafive/.github

Shared by every MIRA FIVE SDK repository:

- `profile/README.md`: the organisation's page.
- `CONTRIBUTING.md`, `SECURITY.md`, issue templates: the defaults for every repository.
- `.github/workflows/`: the reusable CI and release workflows each SDK repository calls
  (`js-sdk.yml`, `js-sdk-release.yml`, `php-sdk.yml`, `php-sdk-release.yml`). The JavaScript SDKs
  now live in one repository, [mirafive/sdk-js](https://github.com/mirafive/sdk-js), with its own
  CI and release workflows: `js-sdk.yml` and `js-sdk-release.yml` are superseded and stay only
  until the old JavaScript repositories that still call them are archived.
  `php-sdk-release.yml` tags a version only after `composer check` passes on that commit (and,
  with `contract: true`, the contract check against `@mirafive/protocol`).
- `scripts/verify-package.ts`: checks a built JavaScript SDK the way an app meets it.

SDK repositories pin these workflows by commit; Dependabot proposes updates.
