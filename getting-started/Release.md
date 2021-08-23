# Who can do a release:

**Anyone** can do a release by using the following procedure.

# How to

You just have to approve and merge the PR with the title `chore: prepare release` [like this one](https://github.com/Talend/ui/pull/3400).

Because we use [Changeset](https://github.com/atlassian/changesets), the release process is done by a github action [here](https://github.com/Talend/ui/blob/master/.github/workflows/changeset.yml). Every PR came with "**changeset**" which can be seen as release intent. The CI will create and maintain the release PR base the output from theses **changeset** files.

When ever you want you can review and merge this PR to trigger the release.

To know more you can have a look at the following [presentation](https://talend.box.com/s/ybpl03wqiikk38cjmgi4ib9iocapzjjx).

# Have an issue ?

Please contact one of the following frontend admin:

- jmfrancois
- jsomsanith
- sromain
- sgangnant
- vbocquet
- gjouannic
- frassinier

