# Pull request process

## TD;LR

1. [Create a pull request](https://github.com/Talend/ui/wiki/Pull-Request-process#1-create-your-pull-request), fill the template, do and check as many checkbox as required
2. [CI](https://github.com/Talend/ui/wiki/Pull-Request-process#2-ci) : compile, test, lint (pushed to PR), theme screenshots (pushed to PR), publish static site containing Storybooks and code coverage
3. [Reviews](https://github.com/Talend/ui/wiki/Pull-Request-process#3-reviews) by at least 2 other contributors
4. [Merge](https://github.com/Talend/ui/wiki/Pull-Request-process#4-merge) to master and remove branch

## 1. Create your pull request

Create a pull request from your branch to master.

![PR template](./images/PR-template.png)

| Paragraph | Description |
|---|---|
| **Title** | it must follow PR commit [guideline](https://github.com/talend/tools/blob/master/tools-root-github/CONTRIBUTING.md). |
| **Problem description** | Explain the issue or the feature it tries to solve. Include image/gif if possible. |
| **Solution description** | Explain the solution. Include image/gif if possible. |
| **Requirements** | Fit as much as possible the requirements. A PR may be rejected if it doesn't follow the guideline or not well tested/documented. |
| **Breaking changes** | Explain as precisely as possible the breaking changes your PR introduced. |

## 2. CI

The CI is run on each PR, using travisCI. It performs some cool operations : 

### Compilation and test run

You should run those by yourself on your machine to ensure that this trivial step passes.

From the root of the project
```
yarn && yarn test
```

### Prettier

To limit the es linter errors, we run prettier on the changed files.
Those changes will be pushed on PR the branch with the message `test(ci): prettier`.

### Linter

The sasslint and eslint linters results will be pushed in your PR (`/packages/<package-name>/output/`). The PR diff will then highlight the lint errors you introduced or fixed. New errors must be fixed, and may cause reviewers to block the merge.

To ensure that this step passes without any new errors you should either configure your IDE to help you during developement (using the .eslintrc in the project), or run the lint on your machine.

From the package you want to lint (ex: /package/components/)
```
yarn run lint:es
yarn run lint:style
```

### Screenshots

To ensure non visual regression, screenshots are taken on the theme (/package/theme/) showroom. They are pushed in your PR, so the github diff will show the differences. A visual regression can cause a reviewer to block your PR.

![Image compare](./images/image-compare.png)

You can serve this showroom on your machine. From /package/theme
```
yarn start
```

### PR static website

A static website is published on `<PR_id>.talend.surge.sh`. The link is pushed as a comment in your PR. It allows reviewers to see the result and play with it before looking at the code or starting all those locally.

It contents : 
* Components/Containers/Forms storybooks and Theme showroom
* Code coverage of each package

![Home](./images/static-site.png)
![Storybook](./images/storybook.png)
![Code coverage](./images/code-coverage.png)


## 3. Reviews

2 approvals are required, if possible at least 1 from someone not from your team.

To perform a review, use github review feature.

## 4. Merge

The merge will be performed when all those steps are done.  
On merge, don't forget to remove the branch (the button that appears after merge)