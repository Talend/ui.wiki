# Who can do a release:

**Anyone** can do a release by using the following procedure.

# How to

The release process is done by a github action. The workflow is available [here](https://github.com/Talend/ui/blob/master/.github/workflows/release.yml). It has 3 steps

Build
- install dependencies
- run tests 

Publish
- publish lerna packages with the current version in each package.json, if they are not already published

Tag and demo
- create a release tag with the changelog
- create the demo and publish it to `<version>.talend.surge.sh` (ex: `5_11_0.talend.surge.sh`)

## Prepare a new release

1. Checkout master and bump version. Example here is with a minor version
```
> git pull origin master
> yarn bump-version minor
```

2. Push a new branch
```
> git checkout -b `<username>/chore/release_<version>` (ex: `jsomsanith/chore/release_5_12_0`)
> git add .
> git commit -m 'chore: release <versions>' (ex: `chore: release v5.12.0`)
> git push origin <branch_name>
```

3. Create a Pull Request

## Trigger the new release

1. To run the github action, just merge the release PR.

2. Check the changelog in the release tag. If the commit message is not well formatted, it can end up in the wrong part.

## i18n

After release, go to [Jenkins Doc > i18n-product](https://jenkins-doc.datapwn.com/job/i18n-product/job/master/)

1. Click on `build with parameters`
2. Fill `projects`: `tui`, `action`: `push the messages to the Translation team`, branch: `master`
3. Click on `Build`
4. Follow slack #localization-ui channel to see the translation progress
5. When it's ready, run the jenkins job again with `action`: `Retrieve translated messages` to publish it

# Have an issue ?

Please contact one of the following frontend admin:

- jmfrancois
- jsomsanith
- sromain
- sgangnant
- vbocquet
- gjouannic
- frassinier

