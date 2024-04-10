## Running Tests

***Make sure you have `firebase emulator` setup before running tests***

As part of our project, we have already setup a few scripts:
- `npm run test`: run all tests in the project 
  - this command will keep your test script running and watching for changes so once you update your code, tests are automatically re-run

- `npm run coverage`: runs all tests get a coverage report for all the code in the project
  - this command runs tests once and exits; it will also generate a report used by your CI to assess code coverage


# Tools

## Firebase Emulator

Since our back-end uses `firebase` heavily, we use the [firebase emulator](https://firebase.google.com/docs/emulator-suite/connect_and_prototype) to test our code locally (i.e. without connecting to our firebase database) and in our CI's which have no network access. 

#### Installation Steps

##### Step 1: Install CLI
**macOS / Linux**:
- Run the following command in your terminal `curl -sL firebase.tools | bash`

**Windows / macOS / Linux**:
- Run the following command in your terminal `npm install -g firebase-tools`

*either commmand will work for macOS / linux, however the first one does not depend on node.js which is preferable*

##### Step 2: Setup emulator
Run the following: `firebase setup:emulators:firestore`

And you should be good to go!

## React Testing Library

[`react-testing-library`]() provides utility functions for testing react components. Notably, it provides functions for rendering a React component, find a specific within a Component (for example finding a button within a form) and interacting with them. We will use `react-testing-library` to interact with our components and use `Vitest` (see below) to write the usual tests

For guides, see the exisisting component tests as well as this [useful guide](https://www.robinwieruch.de/react-testing-library/) on using the library. The link above to the library provides more complete documentation on what utility functions are provided

[Example Tests](https://testing-library.com/docs/react-testing-library/example-intro)

## Vitest

For our projects, we will be using [vitest](https://vitest.dev/guide/) as our test runner. For those, familiar with `Jest`, `Vitest` provides a similar interface. Head over to the guide to see how to write tests. 

`Vitest` doesn't have too much to learn and feel free to look at any of the exisiting tests to see how to write them. But some notable things to note are:
- `describe` is a function that describes a test suite; `it` describes a single test within that suite.`assert` or `expect` can be used to test for different things within a test. 
`beforeAll` and `afterAll`: these functions will be run once before and after your test suite respectively. Alternatively, `before` and `after` will be run before and after every single test! setup work needed for your tests that is repetetive for various tests should go in these functions

And that's mostly it! See the guide if you want other utility functions for writing a test!

## Adding Tests

To add a new test, simply create a new file in the `test` directory with the prefix `*test.ts`. `Vitest` should automatically detect your test and run it. See the docs linked above or refer to existing tests in the repo to see how to write a test.

### Adding tests that need to talk firebase

If you want to test a piece of code that requires firebase, you can do so using the firebase emulator. An example already exists in the `data_loader.firebase.test.ts` file. But tl:dr

- Create a emulated database
```
import { getFirestore, connectFirestoreEmulator } from "firebase/firestore";

const db = getFirestore();
connectFirestoreEmulator(db, '127.0.0.1', 8080);
```

then use `db` for your tests!

You should likely put the above code in a `beforeAll` function in your tests, so the database is correctly setup at the beginning of your test; see the example test mentioned above and refer to Vitest docs menu

Further reference: https://firebase.google.com/docs/emulator-suite/connect_and_prototype
