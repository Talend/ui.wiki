# Who can do a release:

You must have the access right on NPM and be github administrator

* jmfrancois
* jsomsanith

# Warning
Before you start, this tutorial is not compatible with Windows. Make sure to execute it on another OS.

# How to

## Ensure the repo's state is correct

* git pull origin master
* lerna clean
* yarn
* yarn test

## Publish to npm

```
lerna publish --force-publish=*
```

Lerna will 
* modify the package.json files' versions
* commit the version change
* tag the git repo
* publish on npm
* push the commits

## Publish showcase to surge

* you must execute all the steps in the script .travis/after_success_static.sh
* execute surge to publish .static folder

So this can be done that way (in the root of the repository)

```shell
export TRAVIS_BRANCH='master'
export TRAVIS_BUILD_DIR=`pwd`
./.travis/after_success_static.sh
cd .static
surge
```

We keep the proposed by surge and then we put it on the tag on github:

https://github.com/Talend/ui/releases
