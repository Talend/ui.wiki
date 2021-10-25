# Status

In progress

# Context

Applications, libraries, and toolings have Veracode scans to detect dependencies security issues.  
We need a way to fix them. But that's usually not easy to fix them, as nested dependencies can have multiple nested levels before hitting the vulnerable one.

You have basically 4 cases:
1. direct dependency with a semver compatible fix version
2. direct dependency not compatible with a fix version
3. nested dependency with a semver compatible fix version
4. nested dependency not compatible with a fix version

The first 3 have a pretty straightforward way too fix it

> 1. direct dependency with a semver compatible fix version. 

Just update the package.json with the fix version.

> 2. direct dependency not compatible with a fix version. 

Need to update a major version in package.json and adapt the code to be compatible.

> 3. nested dependency with a semver compatible fix version.

Update the yarn.lock.

But for the last one, there is no easy way to handle that.  
Usually we try to get rid of the the vulnerable version, or to get rid of the dependency by upgrading one of its ancestors. This method can end up with no solution, but in all cases, it is time consuming.


# What do we need ?

We need a tool that
* supports a compatible upgrade of a direct dependency
* supports a compatible upgrade of a nested dependency
* automate the manual method to try to get rid of a vulnerable nested dependency with incompatible semver version


# Decision

## Dependabot

Dependabot is integrated within github. It is activated in the frontend repos, and provides
- security alerts
- PRs for automatic upgrades

It usually doesn’t have any custom configuration, defaults are used.  
Configuration is possible, adding a yaml file in `.github` repository. The options covers things like which packages to update or the cron config.

**Can we use it ?**

It is still unclear from the documentation, to see what are all the use cases it can support.

But we have this in the documentation
```
The Dependabot security updates feature is available for repositories where you have enabled the dependency graph and Dependabot alerts. You will see a Dependabot alert for every vulnerable dependency identified in your full dependency graph. However, security updates are triggered only for dependencies that are specified in a manifest or lock file. Dependabot is unable to update an indirect or transitive dependency that is not explicitly defined
````

> However, security updates are triggered only for dependencies that are specified in a manifest or lock file

That’s the case of every dependencies and nested dependencies, whatever the level of dependency. We have a yarn.lock file containing them all

> Dependabot is unable to update an indirect or transitive dependency that is not explicitly defined

Whatever this means, that is not clear because we have some PR to upgrade vulnerable sub dependencies, but not all of them.
But this seems to indicate some sort of limitation.

In practice: let's take ui-tools



## Renovate

**Can we use it ?**

