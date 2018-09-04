# Talend UI Workflow

This document describes the release life cycle.

## Problem

We release Talend/ui very often. Sometimes every day, on demand.  
Projects PRs rely on a version, and to get a bugfix, they have to get all the new features commits with possible breaking changes (since we are not following semver until 1.0).  

We still want to encourage the regular update, so we now have a pace of 1 release/week, with a maintenance window for the last release.  
We use branches to contribute, here is how.

## Master

Master branch is in an unstable state.  
It's a protected branch, you must create a PR to merge into it.

Pre-releases are done on demand and once a week (monday), a release is done.

## Maintenance

Once the master branch is released, it is merged into maintenance branch. But during the `master` unstable week, the `maintenance` branch stay stable.  
Every bugfixes must be merged into `master`, then cherry-picked on `maintenance` branch once merged.

Bugfix releases are done on demand.

## Major / Breaking change aka `next`

We want to plan breaking changes.
So we will do major release on sep / dec / feb / may.
Once a major release is done, the previous major is kept as it is. Maintenance will be done on demand.

You can follow the backlog on jira: https://jira.talendforge.org/secure/RapidBoard.jspa?projectKey=TUI&rapidView=345&view=planning

On master you can add deprecation warning but you must keep compatibility with the previous API in the current major release.

The `next` branch will be use to commit the major and breaking changes commits.