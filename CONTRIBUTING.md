# Contributing to GoAlert

We welcome feature requests, bug reports and contributions for code and documentation.

## Reporting Issues

Reporting bugs can be done in the GitHub [issue tracker](https://github.com/target/goalert/issues). Please search for existing issues first to help prevent duplicates.

Please include the version (`goalert version`) with new bug reports.

## Code Contribution

GoAlert is already used in production environments, so any new changes/features/functionality must, where possible:

- Not alter existing behavior without an explicit config change
- Co-exist with older versions without disruption
- Must have a safe way to disable/roll-back

It should always be safe to roll out a new version of GoAlert into an existing environment/deployment without downtime.

As an example, things like DB changes/migrations should preserve behavior across revisions.

## Pull Requests

Patches are welcome, but we ask that any significant change start as an [issue](https://github.com/target/goalert/issues/new) in the tracker, preferably before work is started.

More information is available for [complex features](./docs/complex-features.md).

Be sure to run `make check` and `make test` before opening a PR to catch common errors.

### UI Change Guidelines

- Put unit tests for complex logic alongside the code and run them with Bun. For example: [util.tsx](./web/src/app/rotations/util.tsx) and [util.test.ts](./web/src/app/rotations/util.test.ts).
- New functionality should have a [Playwright](https://playwright.dev/docs/writing-tests) integration test covering the happy path at a minimum. See [service.spec.ts](./test/integration/service.spec.ts) for examples and the [development setup guide](./docs/development-setup.md#playwright-tests) for how to run the tests.
- React components should follow React idioms, use common prop names, and define their prop types in TypeScript.

### Backend Change Guidelines

- Use unit tests as a tool to validate complex logic. For [example](./schedule/rule/rule_test.go).
- New functionality should have a behavioral smoke test at a minimum. For [example](./test/smoke/simplenotification_test.go). Documentation on our smoke test framework can be found [here](./test/smoke/README.md).
- Go code should [follow best practices](https://golang.org/doc/effective_go.html), exported functions/methods should be commented, etc..

## Testing

GoAlert utilizes 3 main types of testing as tools for different purposes:

- Unit tests are used for complicated logic and exhaustive edge-case testing and benchmarking. They live with the code being tested:
  - For backend code, a `_test.go` version of a file will contain relevant unit tests. More info [here](https://pkg.go.dev/testing)
  - For UI code, look for files such as `util.test.ts`. See the [Bun test runner documentation](https://bun.com/docs/test).
- Smoke tests (in `test/smoke`) are used to ensure main functionality and things like behavioral compatibility with future versions & DB migrations. These focus on hard guarantees like deliverability and preserving intent as the application and datastore evolves and changes over time.
- Playwright integration tests in [`test/integration`](./test/integration) verify that happy-path flows and important error scenarios work end to end. They focus on UX and high-level functionality.
