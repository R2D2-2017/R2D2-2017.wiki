**NB: This page is a work in progress**

We base our git workflow on the following model:
http://nvie.com/posts/a-successful-git-branching-model/

- DTAP-ish\* branches:
  - `development` as DT (including feature branches)
  - `release-X` as A
  - `master` as P
- All engineers work in the same repo, no forking
- Feature / topic branches are prefixed with `feat-MODULEID-`
  - `MODULEID` is the module id from the trello card you are working on
- In branch names:
  - No uppercase letters
  - No underscores
  - No slashes
  - Hyphens (`-`) as word separators
  - Branches are named after features / modifications, not after their
    authors (i.e.: `feat-st5-buffered-io` good, `feat-piet` bad)
- Commit messages must follow this standard: `[backlogid]: commitmessage`
  - `backlogid` is the backlog id from the trello card you are working on
- Engineers have push rights to feature branches
- Only the leads have push rights to `development`
- No rebasing on already-pushed commits!
  - Preferably no rebasing at all, not even locally, to prevent mistakes
- No `push -f` in general. Mistakes are reverted with `git revert`
  - Exception for leads if and when "serious" issues arise
- No `git add -a` `git add .` `git add *` or similar only add files you really edited and want pushed
- All merges to `master` are tagged with a version number (e.g.: `0.1`, `0.1.1`)
- Follow [semantic versioning](http://semver.org/) for tag names

\* [DTAP](https://en.wikipedia.org/wiki/Development,_testing,_acceptance_and_production): Development, Testing, Acceptance, Production

# Workflow for adding a feature (Engineers)

*TODO*: Describe unit tests

1. `git checkout development`
2. `git pull`
3. `git checkout -b feat-BRANCHNAME`
4. Code code code, write tests, write docs
5. `git add FILES; git commit; git push`
6. Go to 4 until done
7. `git fetch`
8. `git merge origin/development`
9. Run *tests*\*
10. Go to 4 until quality is satisfactory\*
11. Create a pull request on Github, describe feature in PR body
12. Assign a lead and a engineer that didn't work on the project to review the PR
13. Wait for a lead to merge your feature (only leads may push the green merge button, don't do it yourself)
14. `git branch -d feat-BRANCHNAME; git push origin :feat-BRANCHNAME`

\* TBD

# Workflow for merging a PR (Lead)

1. `git fetch`
2. `git checkout origin/feat-BRANCHNAME`
3. Ensure that `origin/feat-BRANCHNAME` is up to date with `development`
4. Analyze\* added code: `git diff origin/development..` and tests\*

\* QA workflow TBD

**When code quality is up to spec**

1. `git checkout development`
2. `git pull`
3. `git merge --no-ff origin/feat-BRANCHNAME`

**When any of the quality assurance checks fail**

1. Leave a comment on the PR describing the changes that are required for merge
