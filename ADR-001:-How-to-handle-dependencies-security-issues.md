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

# State of the art at Talend

## Dependabot

Dependabot is integrated within github. It is activated in the frontend repos, and provide
- security alerts
- PRs for automatic upgrades

**Can we use it ?**

## Renovate

**Can we use it ?**


# Solution

