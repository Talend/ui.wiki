# How to lerna

First please take the time to read the doc of [lerna](https://lernajs.io)

## How to install

```shell
yarn
```

## How to execute an npm run command in a package

```shell
lerna run --scope=components COMMAND
```

or using yarn

```shell
lerna exec --scope=components yarn run COMMAND
```
