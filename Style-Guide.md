***This style guide is a work in progress**

## Style Guide
For most of this project, we will be using [Google's TypeScript](https://google.github.io/styleguide/tsguide.html) to guide how we write TypeScript code. We will have a code formatter as well as a linter setup to enforce as many rules as possible automatically. However, please read the style guide and try adhere by its rules since not everything can be automated.

Naming conventions or deviations from the style guide (if any) will be available in this wiki document

## Linter
To enforce Google's style guide, we will be using their linter + formatter config for `eslint` and `prettier` available here [gts](https://github.com/google/gts). Running `npm run fix` should fix any autofixable linting and formatting issues in your code. Alterantively, setup `prettier` and `eslint` client in your editor (packages exist for both in `VSCode`). CI will be setup to run linter and formatter as part of any pull request soon.