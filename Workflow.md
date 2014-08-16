
# Semantic Versioning

This section describes my modifications to [Tom Preston-Werner's <cite>Sematnic Versioning</cite>](http://semver.org/).

In any software (and/or Web) development environment involving staged releases, it's best to use Semantic Versioning. This is a versioning model in which every version number has a meaningful indication to users and developers. Without getting into too much detail, I will summarize below.

- The version number of an application (or website, henceforth referred to as "an app") is written as a concatenation of three integers, usually following a minuscule *v* (for "version"), as so: v<var>X</var>.<var>Y</var>.<var>Z</var>, where <var>X</var> is the major version, <var>Y</var> is the minor version, and <var>Z</var> is the patch.
- Every time a Major Version is released, <var>X</var> is incremented. The same is true for Minor Versions and <var>Y</var>, and for Patches and <var>Z</var>.
- The place value of the integer does not carry over. For example in Base 10, the next Patch for *v1.4.9* would be *v1.4.10*, not *v1.5.0*.
- **Major Versions** incorporate new features that change the application or API in a non-backward-compatible way. This means that the implementation of Major features would require a change in previous functionality. In the world of front-end web development (FEWD), since there isn't really an API, I would consider the following as "Major" revisions:
  - Any semantic changes to content (the meaning of the content changes) to a lot of documents or large portion of the site.
  - Any revamps of any systems, such as CSS architecture, grid layouts, etc., *that would necessitate a change in HTML or content*. This last part is important. If a system revamped but was handled automatically (e.g. the classnames stayed the same; only their definitions changed), this would not be a Major revision.
  - Any *major* changes to look-and-feel. Though this would be considered an "unsemantic" revision, a major change to a site's appearance constitutes a new Major version number. The reasoning behind this is mostly psychological and helps users in some way probably.
- **Minor Versions** incorporate new features that change the app in a backward-compatible way. This means that the implementation of Minor features would not require any change in previous functionality.
  - Anything added to the site that does not require changing a previously-defined aspect of the site.
  - These are where most "bells and whistles" would be categorized.
- **Patches** incorporate bug fixes only. These are fixes to errors, either compile-time (syntactic), run-time, or semantic, and must be backward-compatible. Do not release any new features in a Patch.
  - Typo corrections
  - Improvements to code: efficiency/performance
  - Changes in formatting code (indents, newlines, etc.)

# Branching Model

This section describes my modifications to [Vincent Driessen's <cite>Successful Git Branching Model</cite>](http://nvie.com/posts/a-successful-git-branching-model/).

There are five types of branches: `master`, `develop`, feature branches, hotfix branches, and release branches.

The `master` branch is where the most up-to-date *released* version of the app lives. Users have read access to `master` and should be able to download any version, including old versions. Every commit on `master` corresponds to a release. Each release has a unique version number. The most recent commit on `master` corresponds to the most recent released version. Every time a new commit is made on `master` and a new version is released, `master` merges into `develop` to keep it up to date with the most recent changes.

The `develop` branch represents the most up-to-date *unreleased* version of the app lives. All the copmleted fixes and features are committed to `develop`. There should be no works in progress: only the finished product of the fix/feature is committed. `develop` lives in parallel to `master`. At some point in time, the code on `develop` will eventually make its way onto `master` via a release branch.

The feature branches begin with the prefix `feat` and usually contain an issue number (if there is an issue on GitHub) and then some short descriptor following a hyphen. Example: `feat#17-footnotes`. The feature branches are branched off of `develop`. Work is then done on the feature branch. When the work is complete and all bugs in the feature have been fixed, the feature branch is merged back into `develop` and is then deleted.

The hotfix branches begin with prefix `fix` and usually contain an issue number (if there is an issue on GitHub) and then some short descriptor following a hyphen. Example: `fix#13-sprites`. The hotfix branches are analogous to feature branches for `develop`, except that hotfix branches correspond to a branch called `hotfix`, which is branched off of `master`. All child hotfix branches, e.g. `fix#13-sprites`, branch off of `hotfix`. When work is complete for that particular fix, its branch is merged back into `hotfix`, and is then deleted. Thus the branch `hotfix` actually contains multiple fixes. At some point in time, `hotfix` is merged into `master`, creating a new Patch Version release. And of course, every new release on `master` is merged into `develop`.

Lastly, the release branches begin with `rel` and end with a version number following a hyphen. Example: `rel-v3.2.1`. The release branches are a bit of a mix between feature and hotfix. At some stage in development when a release (say v3.2.1) has been determined, a release branch `rel-v3.2.1` branches off of `develop`. From this point on, no further feature branches are to be merged into `rel-v3.2.1` and no new features are to be added. Only small fixes for v3.2.1 are to be made on this branch. This way, `develop` can continue progressing while the features for v3.2.1 are "locked." At some point in time, v3.2.1 is deemed ready to be released, and `rel-v3.2.1` is merged into `master`. And of course, every new release on `master` is merged into `develop`.

# Example Workflow

Required Labels for GitHub issues. These are mutually-exclusive (an issue must have exactly one of these).

- `feature-hotfix`: A request to fix a bug (not really a feature).
- `feature-minor` : A request to add a minor feature.
- `feature-major` : A request to add a major feature.

Optional Labels. Mutually-exclusive labels are grouped in brackets.

[`priority-high` | `priority-medium` | `priority-low` | `priority-wontfix`] || [`layer-HTML` | `layer-CSS` | `layer-JS`] || `question` || `duplicate`

## Single Feature Example

Let's say you're working on a project and you're at some point in time at which the project is 100% stable: there are no bugs, and no new features to be added. You have two branches, `master` and `develop`, which live parallel alongside each other.

Then either a developer or user requests a new feature, say a new color scheme, and submits a new GitHub Issue. Because a new color scheme is a new feature that wouldn't require any changing of previous functionality, it will be given the label `feature-minor`. A developer creates a new branch called `feat#3-colorscheme` off `develop`. Developers do work on the branch, and when they decide it is complete, merge it back into `develop`.

## Single Bug Example

Same situation as before, stable project.

Then a developer or user notices a bug in the current version (latest release on `master`). This could be a syntactic error, run-time error, or semantic error. They submit a new GitHub Issue, say *#5: background image missing*. Then a developer creates the branch `hotfix` off `master` and a new branch `fix#5-bgimg` off of `hotfix`. Developers do work on this branch, and when it is fixed, merge `fix#5-bgimg` back into `hotfix`. If no other bugs are reported, `hotfix` can be merged into `master`, creating the next Patch release. Then `master` is merged into `develop`.

## Release Example (draft)

Milestones are goals for releases and are named after upcoming version numbers. Issues can be assigned to at most one milestone. Milestones are not final; that is, just because a particular issue is assigned to a milestone doesn't mean that issue absolutely must be released with that version number. It is possible to move issues around to different milestones.

Same situation as before, stable project. Say the project's latest release is v3.2.1.

A bunch of features have been requested, bugs have been reported, and issues have been submitted. The bug issues are assigned milestone for Patch v3.2.2, minor features for milestone v3.3.0, and major features for v4.0.0.

Good developers will address the bugs first, then the minor issues, then the major issues. This is the typical priority order. Of course, work can be done on all three at the same time but it's best to finalize the bugfixes first. When an issue is resolved (bug is fixed or feature is complete), the issue is closed.
