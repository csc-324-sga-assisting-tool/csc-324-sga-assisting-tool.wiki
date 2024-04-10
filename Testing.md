## Running Tests

***Make sure you have `firebase emulator` setup before running tests***

As part of our project, we have already setup a few scripts:
- `npm run test`: run all tests in the project 
  - this command will keep your test script running and watching for changes so once you update your code, tests are automatically re-run

- `npm run coverage`: runs all tests get a coverage report for all the code in the project
  - this command runs tests once and exits; it will also generate a report used by your CI to assess code coverage


## Tools

### Firebase Emulator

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


### Other tools: Vitest and React Testing Library

For our projects, we will be using [vitest](https://vitest.dev/guide/) as our test runner. For those, familiar with `Jest`, `Vitest` provides a similar interface. Head over to the guide to see how to write tests. 

To test our react components, we will use the [React Testing Library](https://testing-library.com/docs/). See the guide on how to test React components! Running tests and getting coverage is identical for both React code and regular TypeScript code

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
