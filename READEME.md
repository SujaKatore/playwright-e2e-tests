# Instructions and Notes

## In this session...76
1. Install playwright
   - `npm init playwright@latest`
2. Check if installed correctly
   - `npx playwright --help`

## Key callouts
- [Q1] Will I get these commands in the course?
  - [Ans] Yes, will attach the commands in `Resources` section
- [Q] What if the commands shown in the file changed?
  - [Ans] ALWAYS check and refer for `resources`

  # Instructions and Notes

## In this session...77
1.Run the test->'npx playwright test --headed'
2.Show the report->'npx playwright Show-report'
**Windows**
-For running webkit in windows,add these in 'use' Object
```ts
use:{
   IgnoreHTTPSErrors:True,
},
```

  # Instructions and Notes

## In this session...79
Let's create the following folder structure:

```sh
PLAYWRIGHT-E2E-TESTS/
│
├── .github/                  # CI Config folder
├── .vscode/                  # Editor-specific settings
│   └── mcp.json              # MCP server config for VS Code
├── config/                   # Environment-specific config files
├── data/                     # Static data and constants
│   └── constants.json        # Common constants used in tests
├── debug/                    # Optional: Debug-related outputs/logs folder
├── logs/                     # Application/test logs folder
├── node_modules/             # Auto-generated dependencies
├── playwright-report/        # Playwright HTML test report output
├── resources/                # Misc test resources (e.g. images, files) folder
├── tests/                    # All organized test files
│   ├── api/                  # API test specs folder
│   ├── demo/                 # Demo-related test specs folder
│   ├── devices/              # Device related scenarios folder
│   ├── e2e/                  # End-to-end test specs folder
│   ├── functional/           # Functional test cases folder
│   ├── helpers/              # Utility functions for tests folder
│   └── page-objects/         # Page Object Model files folder
├── tests-examples/           # Auto-generated sample test scenarios
├── .env.example              # Template for environment files
├── .env                      # Template for environment files
├── .gitignore                # Git ignored files and folders
├── package-lock.json         # Dependency lock file
└── package.json              # Project metadata and scripts

 # Instructions and Notes

## In this session...80....LHS_>Extension->serach below codes and Install

**Recommented VS code Extensions**

-vscode-jsons
-prettier-code formatter
-path Intellisense
-npm Intellisence
-DotENV
-JavaScript(ES6) code snippets
-gitignore Generator

# Instructions and Notes

## In this session...84

**Setup Git Repo**

1. Git commands
   - `git init`
   - `git status`
   - `git add .`
   - `git commit -m "<commit-message>"`

2. git ignore the following files
   - /debug
   - logs/
   - .env
   - allure-results
   - tests-examples/
   - example.*
   - *.log

   # Instructions and Notes

## In this session...87

**Writing First Tests**

1. Target web app: `https://katalon-demo-cura.herokuapp.com/`
2. Steps
   1. Go to the home page
   2. Assert if the title is correct
   3. Assert header text
3. Done! 🎉