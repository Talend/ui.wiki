# How to lerna

First please take the time to read the doc of [lerna](https://lernajs.io)

## How to install

```shell
lerna bootstrap
```

## How to execute an npm run command in a package

```shell
lerna run --scope=components COMMAND
```

or using yarn

```shell
lerna exec --scope=components yarn run COMMAND
```

# Note on each packages (because of the link)

## containers

First we need to remove every node_modules except the containers one or you will have this issue:

> Uncaught Error: Invariant Violation: addComponentAsRefTo(...): Only a ReactOwner can have refs.

```shell
lerna exec --ignore=react-talend-containers -- rm -rf node_modules
lerna exec --scope=react-talend-containers -- yarn start
```
