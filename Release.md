# Who can do a release:

You must have the access right on NPM and be github administrator

* jmfrancois
* jsomsanith
* frassiner
* sromain

# Warning
Before you start, this tutorial is not compatible with Windows. Make sure to execute it on another OS.

# How to

## Ensure the repo's state is correct

```
> git pull origin master
> yarn
> yarn test:cov
```

## Update component-objects version

1. Edit the component-objects pom
2. Bump the version to the targeted release version
3. Commit the change. It will be pushed by the lerna release and taken into account by the jenkins job.

## Publish to npm

```
npm run publish
```

Running this with `npm` and not `yarn` is important, this will ensure your configured npm user will be used for the publish.

Lerna will 
* modify the package.json files' versions
* commit the version change
* tag the git repo
* publish on npm
* push the commits

## Get latest translations

You need a locales.zip file from documentation team and upload it to the GitHub release as `locales.zip`
If you don't have it you can take the previous one.

## Publish showcase to surge

```
yarn run publish-storybook
```

This will
* execute all the steps in the script .travis/after_success_static.sh to create the full storybook static website
* publish the storybook on surge. For this step, some extra information will be requested.
![Surge command](./images/release-surge.png)
Keep the generated name for the release page.

Then update the release page (https://github.com/Talend/ui/releases) :
* update the release name with the Surge generated name
* add the link to the surge url
* add the changelog from last release to this release : `yarn run changelog`
* add the breaking changes in the release note, don't forget to change the breaking change log to add the version

## Publish nexus artifacts

It is important to trigger that just after the npm packages release.

1. Go to https://ci-common.datapwn.com/
2. https://ci-common.datapwn.com/job/talend-ui_talend_ui_component_objects_master/ : Launch the job, that will build and publish the component-objects from master.
3. https://ci-common.datapwn.com/job/talend-ui_talend_ui_icons_master/ : Launch the job, that will build and publish the icons from master.

## Update maintenance branch

Maintenance branch can have had some fixes, that doesn't appear on master. The idea is that, after each release of Talend/ui master, maintenance branch must reflect exactly master content.

```
> git co master
> git pull
> git co -b 'maintenance-buffer'
> git merge -s ours maintenance
> git co maintenance
> git merge maintenance-buffer
> git push origin maintenance
```