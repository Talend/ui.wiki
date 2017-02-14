# Who can do a release:

You must have the access right on NPM and be github administrator

* jmfrancois
* jsomsanith

# How to

## unsure install is well

* git pull origin master
* lerna clean
* yarn
* yarn test

## publish to npm

```
lerna publish --force-publish=*
```

## publish to surge

* you must execute all the steps in the script .travis/after_success_static.sh
* execute surge to publish .static folder

So this can be done that way (in the root of the respository)

```shell
export TRAVIS_BRANCH='master'
export TRAVIS_BUILD_DIR=`pwd`
./.travis/after_success_static.sh
cd .static
surge
```

We keep the proposed by surge and then we put it on the tag on github:

https://github.com/Talend/ui/releases
