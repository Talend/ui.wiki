# Talend UI Workflow

This document describe the life cycle of the UI respository.

We use branch to contribute, here is how:

## Master

We accept PR to fix things on `master` which is the current stable branch.
Release are done on demand on `master`.

## Feature

We accept PR to add feature on feature branch `1_2_0`.
Releases are done on demand but in pre-release mode (1.2.0-2)
It will be merged on master since it has been validated by QA in multiple projects.

Time window for a feature branch is a week.

## Breaking change

You can add deprecation warning but you must keep compatibility with the previous API.
Breaking change will be possible the month after the release of the corresponding feature branch.

## Fix on previous release

If you need a fix on previous stable release, you can create the branch `1_0_x` so we will release it on demand.

Thoses branches are all protected, so you can't commit directly on it.
* When you create a feature PR, you target the feature branch.
* When you create a bugfix PR, you target master. Once merged, you have to create a cherry-pick PR on feature branch.