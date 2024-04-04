Welcome to wiki for the GBudget Tool!

[Live Demo](https://csc-324-sga-assisting-tool.github.io/csc-324-sga-assisting-tool/)

GBudget is a tool being built for CSC 324 - Software Development at Grinnell College. It is designed to simplify the budget creation, submission and approval process for Registered Student Organizations (RSOs) at Grinnell College.

The Wiki Contains all long form documents for the project.

See the sidebar for various pages related to development.

# Getting Started

## Setting up your Dev Environment

### Install `node.js`
- I recommend using [nvm (MacOS or Linux)](https://github.com/nvm-sh/nvm) / [nvm for windows](https://github.com/coreybutler/nvm-windows) to manage your `node` installation.
- Deployments will use version 21 of node

Installing `node` using `nvm`:
- Install `nvm`; see above links
- `nvm install 21`
- `nvm use 21`

### VSCode Extensions
- I recommend the following VSCode Extensions
  - `ESLint`: Getting linting directly in your code
  - `Prettier`: Auto-format your code (I recommend setting it as the default formatter and enabling 'Format on Save' (both of these can be done in the settings for VSCode
  - `Vitest`: Extension for our test runner
  - `GitLens`: Nice Git visuals and trees 

***none of the extensions are necessary or required and all of their functionality is available in our project commands**

## Working on the Project

Run `git clone git@github.com:csc-324-sga-assisting-tool/csc-324-sga-assisting-tool.git` to clone the repository to your directory of choice

After cloning, `cd` to the directory you cloned the repo to or open the directory in `VSCode` then in the terminal run `npm install` to download all the packages needed to work on our project

### Project Scripts
The following scripts could come in handy for local development. They are defined in `package.json`
- `npm run test`: run our test suite
- `npm run fix`: lint your code and fix every automatically fixable code or formatting issue
- `npm run dev`: build the code and host it locally so you can see your changes
  - *Note*: Navigating to http://localhost:3000 will **NOT** work. Instead you need to go to [http://localhost:3000/csc-324-sga-assisting-tool](http://localhost:3000/csc-324-sga-assisting-tool) to see your local build. This is a side effect of deploying our app to GitHub pages which hosts our website at that path


## Publishing your Changes

***DO NOT WORK DIRECTLY ON THE MAIN BRANCH***

### Create  your own branch

Before you start your work, take the following steps to ensure you won't have trouble merging your changes:
- `git switch main`: switch to the main branch
- `git pull`: fetch any recent code from our repo
- `git switch -c my_branch_name`: create a new branch called `my_branch_name`. I suggest naming your branch based on what you are working on, however, the choice is yours

The above steps ensure you are working on the most recent code and your work is less likely to class with others. Once you've made your changes,

- `git add ./path/to/file.ts` : add the files you finished working on. You can multiple files by specifying many file names or by running this command more than once
- `git commit -m "YOUR_MESSAGE_HERE": add your commit to your branch! Your commit message should briefly summarize your messages. Try not to make them too long.
- `git push`: push your changes to the repo! if this is the first time pushing your branch (i.e. all your commits have been local then you might have to run `git push -u origin my_branch_name` instead for the first push).

### Merging your changes

Once you push your changes, your code is still gonna remain your own branch. To push it to `main`, the branch that is 'the true' branch for project and the branch that the demo works from, then you need to [create a pull request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request)

Whenever you a create a pull request (PR), it will trigger a build of your code. Once the following conditions are met:
- Your code builds successfully
- All tests pass
- No linter errors
- Increased code coverage (i.e. more lines have of code are covered by tests than they were before your PR)
- Another team member has approved your changes

you will be ready to merge your code to main and the changes will be live 🎊

### Using the development-team branch

Merging to  merge requires all tests to pass and will rebuild the live demo. In cases when your changes are not ready to be merged into main yet, however, you wanna work on the changes other team members made, the development-team branch offers a stop gap solution. Merge in `development-team` to your current branch then merge back your changes whenever you want to share your changes!

Alternatively, feel free to create feature branches and work on those instead!