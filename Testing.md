## Tools

For our projects, we will be using [vitest](https://vitest.dev/guide/) as our test runner. For those, familiar with `Jest`, `Vitest` provides a similar interface. Head over to the guide to see how to write tests. As part of our project, we have already setup a few scripts:
- `npm run test`: run all tests in the project
- `npm run coverage`: get a coverage report for all the code in the project

To test our react components, we will use the [React Testing Library](https://testing-library.com/docs/). See the guide on how to test React components! Running tests and getting coverage is identical for both React code and regular TypeScript code

## Adding Tests

To add a new test, simply create a new file in the `test` directory with the prefix `*test.ts`. `Vitest` should automatically detect your test and run it. See the docs linked above or refer to existing tests in the repo to see how to write a test. 