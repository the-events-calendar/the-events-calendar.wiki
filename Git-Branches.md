### Master Branch
The `master` branch contains the public, currently released version of the plugin. At the end of a release cycle, the corresponding `release/xxx` branch is merged into the master branch. The `master` branch should generally not be committed to, except by the developer in charge of releasing the plugin. 

_**NOTE:** if you need to test something against the currently released version of the plugin, a simple way to switch to that version is by checking out the master branch. Just be sure to switch back to your working branch before you make any commits!_

### Release Branches
While working on a release, most code should be developed in the corresponding release branch. This should be considered the primary working branch during every release cycle. We always set the current working release branch as the default branch in GitHub. (Typically this is the highest numerical `release/xxx` branch)

#### Why `release/xxx` branches?

Balancing our development, QA, and release processes is important and we wanted to move to a branching structure that had minimal impact across Modern Tribe's team. We often have at least 3 release branches that are going through some sort of change.  Here's an example:

* `release/118` - a released version (we'll commit bug fixes, security fixes, etc)
* `release/119` - next release (this has finished principal development and is undergoing QA)
* `release/120` - upcoming release (this is a release away and is the _active_ development branch)

When `release/119` is released, those branch numbers will shift and we'll add a new `release/121` branch when that development cycle has begun (setting the GitHub default branch to `release/121` accordingly).

### Other Branches
_**NOTE:** The following instructions are for internal use only, if you're sending a pull request, it'll already be in its own branch._  

If you find yourself assigned to a ticket you anticipate may need extreme QA effort, break other areas of the plugin, or has the potential (for any reason) not to be finished in a single release cycle, please create a branch off of develop, and do your work in there. 

The naming convention for new branches should be as such - `[feature-or-fix]/[ticket number]-[brief-description]`. For example:

`feature/24343-activation-page`  
or  
`fix/28363-list-view-eod-cutoff`