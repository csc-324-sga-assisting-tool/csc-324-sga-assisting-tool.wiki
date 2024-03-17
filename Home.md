Welcome to wiki for the GBudget Tool!

[Live Demo] (https://csc-324-sga-assisting-tool.github.io/csc-324-sga-assisting-tool/)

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