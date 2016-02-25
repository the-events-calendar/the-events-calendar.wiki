### Master Branch
The `master` branch contains the public, currently released version of the plugin. At the end of a release cycle, the corresponding `develop` branch is merged into the master branch. The `master` branch should generally not be committed to, except by the developer in charge of releasing the plugin. 

_**NOTE:** if you need to test something against the currently released version of the plugin, a simple way to switch to that version is by checking out the master branch. Just be sure to switch back to your working branch before you make any commits!_

### Develop Branch
The `develop` branch is the current working branch for the next major release. All public Pull Requests should be submitted to that branch. If the PR fixes a bug, it may find its way into a Maintenance Release branch.

### Maintenance Release Branches
While working on a maintenance release, most code should be developed in the corresponding release branch (`release/x.y.z`). This should be considered the primary working branch during every maintenance release cycle.

### Other Branches
_**NOTE:** The following instructions are for internal use only, if you're sending a pull request, it'll already be in its own branch._  

If you find yourself assigned to a ticket you anticipate may need extreme QA effort, break other areas of the plugin, or has the potential (for any reason) not to be finished in a single release cycle, please create a branch off of develop, and do your work in there. 

The naming convention for new branches should be as such - `[feature-or-fix]/[ticket number]-[brief-description]`. For example:

`feature/24343-activation-page`  
or  
`fix/28363-list-view-eod-cutoff`